<script setup>
  import Toolbar from './Toolbar.vue';

  import { 
    ref, 
    reactive, 
    watch, 
    computed,
    onMounted,
    onUnmounted,
    nextTick 
  } from 'vue';

  import { 
    tools,
    selectedTool, 
    runFunc, 
    renderTrigger, 
    color, 
    canvasWidth, 
    canvasHeight, 
    windowBlock,
    canvasResizeTrigger, 
    runErrorMessage,
    runExport,
    hexToRgba,
    rgbaToHex,
    ratio
  } from './store.js';

  import { 
    layers,
    currentLayer,
    resetLayers, 
    addLayer, 
    getLayers,
    removeLayer
  } from './layer.js';

  const canvas = ref(null);
  let ctx;
  
  const previewCanvas = ref(null);
  let previewCtx;

  const canvasForExport = document.createElement("canvas");
  const exportCtx = canvasForExport.getContext("2d");

  let prevPix;
  let pendingPrevPix;

  const canvasPos = reactive({
    x: 400,
    y: 200
  });

  let offset = [0, 0];

  const selection = reactive({
    x: 0, 
    y: 0, 
    w: -1, 
    h: -1, 
    oldX: 0, 
    oldY: 0, 
    data: [],
    inMove: false
  });
  const saveSelection = {
    x: 0,
    y: 0,
    w: -1,
    h: -1,
    data: []
  };
  const inSelect = ref(false);

  const canvasScale = ref(1);

  const originalScale = 512;
  const minCanvasScale = 0.2;
  const maxCanvasScale = 2;

  let action = null;
  let last = null;
  let pos = { x: 0, y: 0 };
  let lastPos = { x: -1, y: -1 };

  let current_color = "#000";
  let color2 = "#0000";

  const transperent = ["#0000", "#00000000"];
  
  onMounted(() => {
    ctx = canvas.value.getContext('2d');
    previewCtx = previewCanvas.value.getContext('2d');
    prepareСanvas(false);

    const canvasRect = canvas.value.getBoundingClientRect();
    canvasPos.x = Math.round((window.innerWidth - canvasRect.width) / 2);
    canvasPos.y = Math.round((window.innerHeight - canvasRect.height) / 2);

    window.addEventListener("pointerup", mouseUp);
  })

  onUnmounted(() => {
    window.removeEventListener("pointerup", mouseUp);
  })

  function setPixel(x, y, color, prev=false) {
    if (x < 0 || y < 0 || x >= canvasWidth.value || y >= canvasHeight.value) return;
    if ( selection.w != -1 && selection.h != -1 && (
      x < selection.x || 
      y < selection.y || 
      x > selection.x+selection.w || 
      y > selection.y+selection.h
    )) return;
    if (layers.value.length !== 0) {
      const index = y * canvasWidth.value + x;

      if (prev) {
        pendingPrevPix[index] = 1;

      } else if (layers.value[currentLayer.value].pixels[index] != color) {
        layers.value[currentLayer.value].pixels[index] = color;

        softRender(x, y);
      }
    } else {
      runErrorMessage.value = "Layer";
    }
  }

  function prepareСanvas() {
    resetLayers();
    prevPix = new Uint8Array(canvasWidth.value * canvasHeight.value);
    pendingPrevPix = new Uint8Array(canvasWidth.value * canvasHeight.value);
    render();
  }

  function historyUpdate() {
    if (layers.value.length !== 0) {
      layers.value[currentLayer.value].history.push(
        layers.value[currentLayer.value].pixels
          .map((value, index) => 
            value !== layers.value[currentLayer.value].pixelsBackup[index] 
              ? [index, layers.value[currentLayer.value].pixelsBackup[index], value] 
              : -1)
          .filter(index => index !== -1)
      );
      if (layers.value[currentLayer.value].history.at(-1) != 0) {
        layers.value[currentLayer.value].undoHistory = [];
      }
      layers.value[currentLayer.value].updateBackup();
    }
  }

  function wheelScroll(event) {
    if (event.deltaY < 0) {
      canvasScale.value = Math.min(canvasScale.value + 0.1, maxCanvasScale);
    } else if (event.deltaY > 0) {
      canvasScale.value = Math.max(canvasScale.value - 0.1, minCanvasScale);
    }
  }

  function mouseDown(event) {
    last = getPos(event);
    if (event.button === 0) {
      switch (selectedTool.value) {
        case 0: // Pen
          current_color = color.hex;
          action = "draw";
          setPixel(last.x, last.y, current_color);
          break;
        case 1: // Eraser
          current_color = "#0000";
          action = "draw";
          setPixel(last.x, last.y, current_color);
          break;
        case 3: // Select
          if (inSelect.value) {
            if (!selection.inMove) {
              cutSelection();
              placeSelection(true);
              selection.inMove = true;
            }
            selection.oldX = selection.x;
            selection.oldY = selection.y;
            action = "moveSelection";
          } else {
            action = "select";
          }
          break;
        case 4: // Line
          action = "line";
          break;
        case 5: // Rectangle
          action = "square";
          break;
        case 6: // Ellipse
          action = "ellipse";
          break;
        case 2: // Eyedropper
          if (
            last.x < 0 || 
            last.y < 0 || 
            last.x >= canvasWidth.value || 
            last.y >= canvasHeight.value
          ) return;
          const eyedropper = getPixelColor(
            last.x, 
            last.y, 
            tools[selectedTool.value].flags["Layer Only"]
          ).at(-1) || color.hex;
          if (!transperent.includes(eyedropper)) color.hex = eyedropper;
          break;
        case 7: // Drag
          action = "drag";
          offset = [
            event.clientX - canvasPos.x,
            event.clientY - canvasPos.y
          ];
          break;
      }
    } else if (event.button === 1) {
      action = "drag";
      offset = [
        event.clientX - canvasPos.x,
        event.clientY - canvasPos.y
      ];
    } else if (event.button === 2 && selectedTool.value === 0) {
      action = "draw";
      current_color = color2;
      setPixel(last.x, last.y, current_color);
    }
  }

  function mouseMove(event) {
    pos = getPos(event);

    if (!action) return;

    if (pos.x != lastPos.x || pos.y != lastPos.y) {
      switch (action) {
        case "draw":
          drawLine(last.x, last.y, pos.x, pos.y, current_color);
          last = pos;
          break;
        case "line":
          drawLine(last.x, last.y, pos.x, pos.y, "#0000", true);
          break;
        case "square":
          drawSquare(last.x, last.y, pos.x, pos.y, "#0000", true);
          break;
        case "ellipse":
          drawEllipse(last.x, last.y, pos.x, pos.y, "#0000", true);
          break;
        case "select":
          setSelection(last.x, last.y, pos.x, pos.y);
          break;
        case "moveSelection":
          moveSelection(last.x, last.y, pos.x, pos.y);
          break;
      }
      lastPos = pos;
    }
    if (action == "drag") {
      canvasPos.x = event.clientX - offset[0];
      canvasPos.y = event.clientY - offset[1];
    }
  }

  function mouseUp(event) {
    const pos = getPos(event);

    if (action == "line") {
      drawLine(last.x, last.y, pos.x, pos.y, color.hex);
      clearPrev();
    } else if (action == "square") {
      drawSquare(last.x, last.y, pos.x, pos.y, color.hex);
      clearPrev();
    } else if (action == "ellipse") {
      drawEllipse(last.x, last.y, pos.x, pos.y, color.hex);
      clearPrev();
    }

    if (action != "moveSelection") historyUpdate();

    action = null;
  }

  function getPos(event) {
    const rect = canvas.value.getBoundingClientRect();

    return { 
      x: Math.floor((event.clientX - rect.left) * (canvasWidth.value / rect.width)),
      y: Math.floor((event.clientY - rect.top) * (canvasHeight.value / rect.height))
    };
  }

  function getPixels(startX, startY, maxX, maxY, data) {
    for (let y = startY; y <= maxY; y++) {
      for (let x = startX; x <= maxX; x++) {
        data(x, y);
      }
    }
  }

  function opacity(hex) {
    const hexa = hex.substring(7, 9);

    if (hexa == "FF" || hexa == 0) return true;
    else return false;
  }

  function blendColors(blendArray) {
    let result = hexToRgba(blendArray[0]);
    result.a /= 255;

    for (let i = 1; i < blendArray.length; i++) {
      const curColor = hexToRgba(blendArray[i]);
      curColor.a /= 255;

      const alpha = curColor.a + result.a * (1 - curColor.a);

      if (alpha === 0) return "#0000"; 

      const rgb = {
        r: Math.round((curColor.r * curColor.a + result.r * result.a * (1 - curColor.a)) / alpha),
        g: Math.round((curColor.g * curColor.a + result.g * result.a * (1 - curColor.a)) / alpha),
        b: Math.round((curColor.b * curColor.a + result.b * result.a * (1 - curColor.a)) / alpha),
        a: alpha
      };

      result = rgb;
    }
    result.a *= 255;
    const output = rgbaToHex(result);
    return opacity(output) ? [output] : ["#0000", output];
  }

  function getPixelColor(x, y, limit=false) {
    const pixelsArray = [];

    for (const l of layers.value) {
      if (l.visible) {
        const pixelColor = l.pixels[y * canvasWidth.value + x];

        if (!transperent.includes(pixelColor)) {
          pixelsArray.unshift(pixelColor);

          if (opacity(pixelColor) || limit) return pixelsArray;
        }
      }
    }
    if (pixelsArray.length == 1) {
      return ["#0000", ...pixelsArray];
    } else if (pixelsArray.length >= 2) {
      return blendColors(pixelsArray);
    } else {
      return ["#0000"];
    }
  }

  function render() {
    getPixels(0, 0, canvasWidth.value-1, canvasHeight.value-1, (x, y) => {
      softRender(x, y);
    });
  }

  function softRender(x, y) {
    const pixel = getPixelColor(x, y);

    for (const p of pixel) {
      if (p == "#0000") {
        if ((x + y) % 2 === 1) {
          ctx.fillStyle = "#e6e6e6";
          ctx.fillRect(x, y, 1, 1);
        } else {
          ctx.fillStyle = "#fff";
          ctx.fillRect(x, y, 1, 1);
        }
      } else {
        ctx.fillStyle = p;
        ctx.fillRect(x, y, 1, 1);
      }
    }
  }

  function previewRender(selectTool=false) {
    for (let i = 0; i < pendingPrevPix.length; i++) {
      if (pendingPrevPix[i] != prevPix[i]) {
        const x = i % canvasWidth.value;
        const y = Math.floor(i / canvasWidth.value);

        if (pendingPrevPix[i] == 1) {
          previewCtx.fillStyle = selectTool ? "#00F8" : color.hex;
          previewCtx.fillRect(x, y, 1, 1);
        } else {
          previewCtx.clearRect(x, y, 1, 1);
        }
      }
    }

    prevPix = new Uint8Array(pendingPrevPix);
    pendingPrevPix.fill(0);
  }

  function clearPrev() {
    previewCtx.clearRect(0, 0, canvasWidth.value, canvasHeight.value);
    prevPix.fill(0);
    pendingPrevPix.fill(0);
  }

  function finalRender(target, scale) {
    target[0].width = canvasWidth.value * scale;
    target[0].height = canvasHeight.value * scale;

    getPixels(0, 0, canvasWidth.value-1, canvasHeight.value-1, (x, y) => {
      const pixel = getPixelColor(x, y);

      for (const p of pixel) {
        target[1].fillStyle = p;
        target[1].fillRect(x*scale, y*scale, scale, scale);
      }
    });
  }

  function setSelection(x0, y0, x1, y1, data=[], limit=true, inMove=false) {
    const x = Math.min(x0, x1);
    const y = Math.min(y0, y1);
    const maxX = Math.max(x0, x1);
    const maxY = Math.max(y0, y1);

    if (limit && (x < 0 || y < 0 || maxX >= canvasWidth.value || maxY >= canvasHeight.value)) return;
    if (selection.inMove) {
      clearPrev();
      placeSelection();
    }

    const w = Math.abs(x0 - x1);
    const h = Math.abs(y0 - y1);

    Object.assign(selection, { x, y, w, h, data, inMove });
  }

  function selectAll() {
    setSelection(0, 0, canvasWidth.value-1, canvasHeight.value-1);
  }

  function moveSelection(x0, y0, x1, y1) {
    const dx = x1 - x0;
    const dy = y1 - y0;

    Object.assign(selection, { x: selection.oldX+dx, y: selection.oldY+dy });

    placeSelection(true);
  }

  function cutSelection() {
    selection.data = [];

    if (selection.w == -1) {
      layers.value[currentLayer.value].softReset();
      render();
      historyUpdate();
    }
    if (selection.inMove) {
      deselect();
    } else {
      getPixels(selection.x, selection.y, selection.x+selection.w, selection.y+selection.h, (x, y) => {
        selection.data.push( 
          layers.value[currentLayer.value].pixels[y * canvasWidth.value + x] || 
          "#0000" 
        );
        setPixel(x, y, "#0000");
      });
    }
  }

  function placeSelection(prev=false) {
    let i = 0;

    if (selection.w == -1) return;

    getPixels(selection.x, selection.y, selection.x+selection.w, selection.y+selection.h, (x, y) => {
      if (selection.data[i] && !transperent.includes(selection.data[i])) setPixel(x, y, selection.data[i], prev);
      i++;
    });
    if (!prev) historyUpdate();
    else previewRender(true);
  }

  function pasteSelection() {
    if (selection.inMove) {
      clearPrev();
      placeSelection();
    }

    setSelection(
      pos.x, pos.y, 
      pos.x+saveSelection.w, pos.y+saveSelection.h, 
      saveSelection.data, false, true
    );
    placeSelection(true);
  }

  function copySelection() {
    if (selection.w == -1) {
      Object.assign(saveSelection, {
        x: 0,
        y: 0,
        w: canvasWidth.value-1,
        h: canvasHeight.value-1,
        data: [...layers.value[currentLayer.value].pixels]
      });
    } else {
      Object.assign(saveSelection, {
        x: selection.x,
        y: selection.y,
        w: selection.w,
        h: selection.h
      });

      if (selection.inMove) {
        saveSelection.data = selection.data;
      } else {
        saveSelection.data = [];
        getPixels(selection.x, selection.y, selection.x+selection.w, selection.y+selection.h, (x, y) => {
          saveSelection.data.push( 
            layers.value[currentLayer.value].pixels[y * canvasWidth.value + x] || 
            "#0000" 
          );
        });
      }
    }
  }

  function deselect() {
    if (selection.inMove) {
      clearPrev();
      placeSelection();
    }

    Object.assign(selection, { x: 0, y: 0, w: -1, h: -1, data: [] });
  }

  function selectionRotate90() {
    if (selection.w == -1) selectAll();
    if (!selection.inMove) {
      cutSelection();
      selection.inMove = true;
    }

    const newSelectin = {
      w: selection.h,
      h: selection.w,
      data: []
    };

    getPixels(0, 0, selection.w, selection.h, (x, y) => {
      const oldIndex = y * (selection.w+1) + x;
      const newIndex = x * (selection.h+1) + (selection.h - y);

      newSelectin.data[newIndex] = selection.data[oldIndex];
    });

    Object.assign(selection, newSelectin);
    placeSelection(true);
  }

  function flipSelectionV() {
    if (selection.w == -1) selectAll();
    if (!selection.inMove) {
      cutSelection();
      selection.inMove = true;
    }

    for (let i = 0; i < selection.data.length; i += selection.w+1) {
      selection.data.splice(i, selection.w+1, ...selection.data.slice(i, selection.w+i+1).reverse());
    }

    placeSelection(true);
  }

  function flipSelectionH() {
    if (selection.w == -1) selectAll();
    if (!selection.inMove) {
      cutSelection();
      selection.inMove = true;
    }

    for (let x = 0; x <= selection.w; x++) {
      for (let y = 0; y < Math.floor((selection.h+1) / 2); y++) {
        let a = y * (selection.w+1) + x;
        let b = (selection.h - y) * (selection.w+1) + x;

        [selection.data[a], selection.data[b]] = [selection.data[b], selection.data[a]];
      }
    }

    placeSelection(true);
  }

  function drawLine(x0, y0, x1, y1, color, prev=false) {
    const perfect = tools[selectedTool.value].flags["Perpendicular"];

    const dx = Math.abs(x1 - x0), dy = Math.abs(y1 - y0);

    if (perfect) {
      const startX = Math.min(x0, x0 + dx * ((x1 - x0) >= 0 ? 1 : -1));
      const startY = Math.min(y0, y0 + dy * ((y1 - y0) >= 0 ? 1 : -1));

      if (dx >= dy) {
        for (let x = startX; x <= startX+dx; x++) {
          setPixel(x, y0, color, prev);
        }
      } else {
        for (let y = startY; y <= startY+dy; y++) {
          setPixel(x0, y, color, prev);
        }
      }
    } else {
      let sx = x0 < x1 ? 1 : -1;
      let sy = y0 < y1 ? 1 : -1;
      let err = dx - dy;
      
      while (true) {
        setPixel(x0, y0, color, prev);
        if (x0 === x1 && y0 === y1) break;
        let e2 = 2 * err;
        if (e2 > -dy) { err -= dy; x0 += sx; }
        if (e2 < dx) { err += dx; y0 += sy; }
      }
    }
    if (prev) previewRender();
  }

  function drawEllipse(x0, y0, x1, y1, color, prev=false) {
    const fill = tools[selectedTool.value].flags["Fill"];

    let startX = Math.min(x0, x1);
    let startY = Math.min(y0, y1);
    let endX = Math.max(x0, x1);
    let endY = Math.max(y0, y1);

    const width = endX - startX + 1;
    const height = endY - startY + 1;

    if (width == 1 || height == 1) {
      drawLine(startX, startY, endX, endY, color, prev);
      return;
    }

    if (fill) {
      const cx = (startX + endX) / 2;
      const cy = (startY + endY) / 2;
      const rx = width / 2;
      const ry = height / 2;

      for (let y = startY; y <= endY; y++) {
        const ny = (y - cy) / ry;
        const inside = 1 - ny * ny;

        if (inside < 0) continue;

        const dx = rx * Math.sqrt(inside);
        const left = Math.ceil(cx - dx);
        const right = Math.floor(cx + dx);

        for (let x = left; x <= right; x++) {
          setPixel(x, y, color, prev);
        }
      }
    } else {
      let a = endX - startX;
      let b = endY - startY;
      let b1 = b & 1;

      let dx = 4 * (1 - a) * b * b;
      let dy = 4 * (b1 + 1) * a * a;
      let err = dx + dy + b1 * a * a;
      let e2;

      startY += Math.floor((b + 1) / 2);
      endY = startY - b1;

      a *= 8 * a;
      b1 = 8 * b * b;

      do {
        setPixel(endX, startY, color, prev);
        setPixel(startX, startY, color, prev);
        setPixel(startX, endY, color, prev);
        setPixel(endX, endY, color, prev);

        e2 = 2 * err;

        if (e2 <= dy) {
          startY++;
          endY--;
          err += (dy += a);
        }

        if (e2 >= dx || 2 * err > dy) {
          startX++;
          endX--;
          err += (dx += b1);
        }
      } while (startX <= endX);

      while (startY - endY < b) {
        setPixel(startX - 1, startY, color, prev);
        setPixel(endX + 1, startY++, color, prev);
        setPixel(startX - 1, endY, color, prev);
        setPixel(endX + 1, endY--, color, prev);
      }
    }
    if (prev) previewRender();
  }

  function drawSquare(x0, y0, x1, y1, color, prev=false) {
    const fill = tools[selectedTool.value].flags["Fill"];
    const square = tools[selectedTool.value].flags["Square"];

    let startX;
    let startY;
    let endX;
    let endY;

    if (square) {
      const side = Math.max(Math.abs(x1 - x0), Math.abs(y1 - y0));
    
      startX = Math.min(x0, x0 + side * ((x1 - x0) >= 0 ? 1 : -1));
      startY = Math.min(y0, y0 + side * ((y1 - y0) >= 0 ? 1 : -1));
      endX = startX + side;
      endY = startY + side;
    } else {
      startX = Math.min(x0, x1);
      startY = Math.min(y0, y1);
      endX = Math.max(x0, x1);
      endY = Math.max(y0, y1);
    }
    getPixels(startX, startY, endX, endY, (x, y) => {
      if (fill) setPixel(x, y, color, prev);
      else if (x == startX || x == endX || y == startY || y == endY) setPixel(x, y, color, prev);
    });
    if (prev) previewRender();
  }

  async function saveJson() {
    const data = {
      type: "Pixel",
      version: 1,
      width: canvasWidth.value,
      height: canvasHeight.value,
      content: getLayers()
    }

    const json = JSON.stringify(data, null, 2);

    const handle = await window.showSaveFilePicker({
      suggestedName: `text.json`,
      types: [{
        description: "JSON file",
        accept: {
          "application/json": [".json"]
        }
      }]
    })

    const write = await handle.createWritable();

    await write.write(json);
    await write.close();
  }

  async function openJson() {
    const [filePicker] = await window.showOpenFilePicker({
      types: [{
        description: 'JSON file',
        accept: {
          'application/json': ['.json']
        }
      }]
    })

    const file = await filePicker.getFile();
    const data = JSON.parse(await file.text());

    if (data.type == "Pixel" && data.version == 1) {
      resetLayers(true);

      canvasWidth.value = data.width;
      canvasHeight.value = data.height;

      await nextTick();

      for (const [key, value] of Object.entries(data.content)) {
        addLayer(key, value, -1);
      }
      render();
    } else {
      runErrorMessage.value = "Open";
    }
  }

  async function openFile(asLayer=false) {
    const [filePicker] = await window.showOpenFilePicker({
      types: [{
        description: 'Image',
        accept: {
          'image/png': ['.png']
        }
      }]
    })
    const openfile = await filePicker.getFile();

    const img = new Image();

    img.onload = async () => {
      if (img.width < 257 && img.height < 257) {
        if (!asLayer) {
          resetLayers();

          canvasWidth.value = img.width;
          canvasHeight.value = img.height;
        } else if (canvasWidth.value == img.width && canvasHeight.value == img.height) {
          addLayer("Import");
          currentLayer.value = 0;
        } else {
          runErrorMessage.value = "Size";
          return;
        }

        await nextTick();

        const canvasImg = document.createElement("canvas");
        const ctxImg = canvasImg.getContext("2d");
        canvasImg.width = img.width;
        canvasImg.height = img.height;
        ctxImg.drawImage(img, 0, 0);
        const rgba = ctxImg.getImageData(
          0, 0,
          img.width,
          img.height
        ).data;

        let j = 0

        for (let i = 0; i < rgba.length; i += 4) {
          layers.value[currentLayer.value].pixels[j] = (
            "#" +
            rgba[i].toString(16).padStart(2, "0") +
            rgba[i + 1].toString(16).padStart(2, "0") +
            rgba[i + 2].toString(16).padStart(2, "0") +
            (rgba[i + 3].toString(16).padStart(2, "0") == "ff" ? "" : rgba[i + 3].toString(16).padStart(2, "0"))
          );
          j += 1;
        }
        historyUpdate();
      } else {
        runErrorMessage.value = "Import";
      }
      URL.revokeObjectURL(urlImg);
      render();
    };

    const urlImg = URL.createObjectURL(openfile);
    img.src = urlImg;
  }

  const pixelSize = computed(() => {
    return {  
      width: originalScale / canvasHeight.value,
      height: originalScale / canvasHeight.value
    } 
  })

  watch(selectedTool, (value) => {
    if (selection.inMove && value != 3) {
      clearPrev();
      placeSelection();
      deselect();
    }
  });

  watch(runExport, (value) => {
    finalRender(
      !value.target[0] || !value.target[1] ? [canvasForExport, exportCtx] : value.target, 
      value.scale
    );
    
    if (value.download) {
      const link = document.createElement('a');
      link.download = (
        value.filename.trim() || "Untitled"
      ) + `.${value.format}`.replace("image/", "");
      link.href = canvasForExport.toDataURL(value.format);
      link.click();
    }
  });

  watch(canvasResizeTrigger, async () => {
    await nextTick();
    deselect();
    prepareСanvas();
  });

  watch(renderTrigger, (value) => {
    render();
  });

  watch(runFunc, (value) => {
    switch (value) {
      case "New":
        windowBlock.value = "New";
        break;
      case "Save":
        saveJson();
        break;
      case "Open":
        openJson();
        break;
      case "Import":
        openFile();
        break;
      case "Import as Layer":
        openFile(true);
        break;
      case "Export":
        windowBlock.value = "Export";
        break;
      case "Reset":
        resetLayers();
        render();
        break;
      case "Duplicate":
        addLayer(
          layers.value[currentLayer.value].title + " copy",
          layers.value[currentLayer.value].pixels,
          currentLayer.value
        );
        render();
        break;
      case "Add":
        addLayer();
        break;
      case "Delete":
        removeLayer(currentLayer.value);
        break;
      case "Clear":
        layers.value[currentLayer.value].softReset();
        render();
        historyUpdate();
        break;
      case "Undo":
        if (selection.w != -1 && selection.inMove) {
          clearPrev();
          deselect();
        }
        layers.value[currentLayer.value].undo();
        render();
        break;
      case "Redo":
        layers.value[currentLayer.value].redo()
        render();
        break;
      case "Deselect":
        deselect();
        historyUpdate();
        break;
      case "Apply Transform":
        if (selection.w != -1 && selection.inMove) {
          clearPrev();
          placeSelection();
          deselect();
        }
        break;
      case "Select All":
        selectAll();
        break;
      case "Cut":
        copySelection();
        cutSelection();
        historyUpdate();
        break;
      case "Copy":
        copySelection();
        break;
      case "Paste":
        if (saveSelection.data.length != 0) {
          selectedTool.value = 3;
          pasteSelection();
        }
        break;
      case "Rotate 90°":
        selectedTool.value = 3;
        selectionRotate90();
        break;
      case "Flip Vertical":
        selectedTool.value = 3;
        flipSelectionV();
        break;
      case "Flip Horizontal":
        selectedTool.value = 3;
        flipSelectionH();
        break; 
      case "Zoom Out":
        canvasScale.value = Math.max(canvasScale.value - 0.2, minCanvasScale);
        break;
      case "Zoom In":
        canvasScale.value = Math.min(canvasScale.value + 0.2, maxCanvasScale);
        break;
    }
    runFunc.value = null;
  });
</script>

<template>
  <div 
    id="board" 
    @wheel="wheelScroll" 
    @pointerdown="mouseDown" 
    @pointermove="mouseMove" 
    @contextmenu.prevent
  >
    <Toolbar />
    <div 
      id="box"
      :style="{
        transform: `translate(${canvasPos.x}px, ${canvasPos.y}px) scale(${canvasScale})`,
        width: ratio.width * originalScale + 'px',
        height: ratio.height * originalScale + 'px'
      }"
    >
      <svg>
        <rect
          @mouseenter="inSelect = true"
          @mouseleave="inSelect = false"
          :x="selection.x*pixelSize.width"
          :y="selection.y*pixelSize.height"
          :width="(selection.w+1)*pixelSize.width"
          :height="(selection.h+1)*pixelSize.height"
          :class="{ move: selectedTool == 3 }"
          fill="transparent"
          stroke="blue"
          stroke-width="2"
          stroke-dasharray="16"
        />
      </svg>
      <canvas 
        ref="previewCanvas"
        id="preview" 
        :width="canvasWidth" 
        :height="canvasHeight" 
      ></canvas>
      <canvas 
        ref="canvas" 
        id="canvas" 
        :width="canvasWidth" 
        :height="canvasHeight" 
      ></canvas>
  </div>
  </div>
</template>

<style scoped>
  canvas {
    image-rendering: pixelated;
    position: absolute;
    width: 100%;
    height: 100%;
  }
  svg {
    position: absolute;
    z-index: 2;
    width: 100%;
    height: 100%;
  }
  .move:hover {
    cursor: move;
  }
  #preview {
    z-index: 1;
    pointer-events: none;
  }
  #board {
    position: relative;
    overflow: clip;
    min-height: 0;
    min-width: 0;
  }
  #box {
    position: absolute;
    touch-action: none;
  }
  @media (max-width: 768px) {
    #board {
      flex: 0 0 100%;
      scroll-snap-align: start;
      scroll-snap-stop: always;
    }
  }
</style>
