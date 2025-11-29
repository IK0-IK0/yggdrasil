<script lang="ts">
  import { T } from "@threlte/core";
  import { useGltf } from "@threlte/extras";
  import { AutoColliders, RigidBody } from "@threlte/rapier";
</script>

{#await useGltf("src/lib/assets/garden/scene.gltf") then gltf}
  <T.Group scale={[10, 10, 10]} position={[0, -7, 3]}>
    <AutoColliders shape="trimesh">
      <T is={gltf.scene} />
    </AutoColliders>
  </T.Group>
{/await}

<T.Group position={[0.5, 4, -1.5]}>
  <RigidBody linearDamping={0.1}>
    <AutoColliders shape="ball">
      <T.Mesh receiveShadow>
        <T.SphereGeometry args={[1]} />
        <T.MeshStandardMaterial />
      </T.Mesh>
    </AutoColliders>
  </RigidBody>
</T.Group>

<T.DirectionalLight position.y={10} position.z={10} />
<T.AmbientLight intensity={0.3} />

<T.GridHelper args={[50, 50]} position={[0, -10, 0]} />
