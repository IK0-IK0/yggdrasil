<script lang="ts">
  import { Canvas } from "@threlte/core";
  import Scene from "$lib/assets/Scene.svelte";
  import UI from "$lib/assets/UI.svelte";
  import Player from "$lib/assets/Player.svelte";
  import { Debug, World } from "@threlte/rapier";
</script>

<UI />

<div class="canvas-wrapper">
  <Canvas>
    <World>
      <!-- <Debug /> -->   
      <Player />
      <Scene />
    </World>
  </Canvas>
</div>

<style>
  :global(html, body) {
    margin: 0;
    padding: 0;
    height: 100%;
    background-color: #121212;
    overflow: hidden;
  }

  .canvas-wrapper {
    width: 100vw;
    height: 100vh;
    margin: 0;
  }
</style>
