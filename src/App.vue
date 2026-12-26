<script setup>
  import Menubar from './components/Menubar.vue';
  import Sidebar from './components/Sidebar.vue';
  import Board from './components/Board.vue';
  import Window from './components/Window.vue';
  import Message from './components/Message.vue';
</script>

<template>
  <Window />
  <Message />
  <Menubar />
  <div id="block">
    <Board />
    <Sidebar />
  </div>
</template>

<style scoped>
  #block {
    display: grid;
    grid-template-columns: minmax(0, 1fr) 350px;
    min-height: 0;
    flex: 1;
  }
  @media (max-width: 768px) {
    #block {
      display: flex;
      overflow-x: auto;
      overflow-y: hidden;
      scroll-snap-type: x mandatory;
      overscroll-behavior-x: contain;
    }
  }
</style>
