<script lang="ts">
  import { onMount } from "svelte";
  import { useThrelte } from "@threlte/core";
  import * as THREE from "three";
  import { PointerLockControls } from "three/addons/controls/PointerLockControls.js";
  import { get } from "svelte/store";

  let controls: PointerLockControls;

  function enableControls() {
    controls.lock();
  }

  onMount(() => {
    const { camera, renderer } = useThrelte();

    controls = new PointerLockControls(get(camera), renderer.domElement);
  });
</script>

<svelte:document on:click={enableControls} />
