<script lang="ts">
  import { T } from "@threlte/core";
  import { AutoColliders, RigidBody } from "@threlte/rapier";
  import { useTask } from "@threlte/core";
  import type { PerspectiveCamera } from "three";
  import { Vector3 } from "three";
  import Controls from "./Controls.svelte";

  const walkSpd = 2;
  const jumpForce = 0.3;

  let pos = $state<[number, number, number]>([5, 10, 10]);
  let rigidBodyRef: any;
  // svelte-ignore non_reactive_update
  let cameraRef: PerspectiveCamera | undefined;
  let keysPressed = $state<Set<string>>(new Set());

  function handleKeyDown(e: KeyboardEvent) {
    keysPressed.add(e.key.toLowerCase());
    console.log(e.key.toLocaleLowerCase());
  }

  function handleKeyUp(e: KeyboardEvent) {
    keysPressed.delete(e.key.toLowerCase());
  }

  useTask(() => {
    if (rigidBodyRef && cameraRef) {
      const bodyPos = rigidBodyRef.translation();
      pos = [bodyPos.x, bodyPos.y, bodyPos.z];

      const cameraDirection = new Vector3();
      cameraRef.getWorldDirection(cameraDirection);

      const flatForward = new Vector3(cameraDirection.x, 0, cameraDirection.z);
      flatForward.normalize();

      const worldUp = new Vector3(0, 1, 0);
      const flatRight = new Vector3();
      flatRight.crossVectors(worldUp, flatForward).normalize();

      let vel = new Vector3(0, 0, 0);

      if (keysPressed.has("w")) {
        vel.addScaledVector(flatForward, walkSpd);
      }
      if (keysPressed.has("s")) {
        vel.addScaledVector(flatForward, -walkSpd);
      }

      if (keysPressed.has("a")) {
        vel.addScaledVector(flatRight, walkSpd);
      }
      if (keysPressed.has("d")) {
        vel.addScaledVector(flatRight, -walkSpd);
      }

      const currentVel = rigidBodyRef.linvel();
      vel.y = currentVel.y;

      rigidBodyRef.setLinvel(vel, true);

      if (keysPressed.has(" ")) {
        rigidBodyRef.applyImpulse({ x: 0, y: jumpForce, z: 0 }, true);
      }
    }
  });
</script>

<Controls />

<svelte:window on:keydown={handleKeyDown} on:keyup={handleKeyUp} />

<T.Group position={pos}>
  <RigidBody
    enabledRotations={[false, false, false]}
    linearDamping={0.3}
    oncreate={(ref) => {
      rigidBodyRef = ref;
    }}
  >
    <AutoColliders shape="capsule">
      <T.PerspectiveCamera
        bind:ref={cameraRef}
        makeDefault
        near={0.1}
        oncreate={(ref) => {
          ref.lookAt(0, 1, 0);
        }}
      />
      <T.Mesh castShadow position-y={1}>
        <T.CapsuleGeometry args={[0.25, 1.0, 4, 8]} />
        <T.MeshStandardMaterial color="orange" />
      </T.Mesh>
    </AutoColliders>
  </RigidBody>
</T.Group>
