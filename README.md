# JointOrderBerth 1.0

[配布ZIPをダウンロード](./JointOrderBerth-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


**Align one GLB skin's joint order to a known-good rig or an explicit permutation without retargeting or changing its active vertex bindings.** For asset-pipeline work when multiple export versions have different skin joint array orders, but the target's skeleton, animation and weighted deformation should remain intact.

A glTF JOINTS attribute points into the skin's ordered joints list, not directly into the global nodes array. Reordering that list alone can silently attach vertices to different bones, and leaving inverse bind matrices in the old order can break poses even if weights are untouched. This offline CLI changes the coupled records coherently, avoids mutating shared binary data, and separates a mesh used by another skin only when necessary.

## Quick start

Python 3.10+ standard library only for the converter, no network, additional packages or payment. Work on a copy; input stays unchanged. Optional verification uses NumPy, Blender and Godot.

```sh
# Dry run from reference joint names (both skin indices are zero-based)
python joint_order.py examples/reference_names/target.glb --skin 0 --reference examples/reference_names/reference.glb --reference-skin 0

# Save an aligned copy and receipt
python joint_order.py examples/reference_names/target.glb --skin 0 --reference examples/reference_names/reference.glb --reference-skin 0 --output aligned.glb --receipt plan.json

# Explicit permutation of the target skin's existing joint NODE indices
python joint_order.py examples/promote_byte/target.glb --skin 0 --order examples/promote_byte/order.json --output promoted.glb
```

--order is a JSON array of all the original target skin's joint node indices in desired order. These are global NODE indices from skin.joints, **not** JOINTS accessor indices, not bone names, and not a partial list. --reference and --reference-skin instead read the reference skin's joint node names in order, and match them by exact unique nonempty names to the target skin. Reference and target name sets must match. No reference transforms, bind matrices, geometry, weights, names, poses or animation data are copied. Matching by names or IDs is not proof of rig identity and does not perform hierarchy retargeting.

Exit 0 accepted, 2 HOLD with diagnostic. Omitting --output writes no GLB. Optional receipt is JSON. Input, output and receipt must be distinct; outputs use exclusive new-file creation, no overwriting. If a disk write fails, a partial new file could remain; do not use it. A full no-op returns the original GLB bytes exactly.

## What is changed

1. Validate the selected skin's joint list and the requested permutation. Build old-slot to new-slot mapping. For each old slot j, new skin slot p(j) points to precisely the same original target joint node.
2. For a nonzero weight lane, replace each JOINTS_0/1 index j with p(j). Weights and lane order are untouched. Unused, zero-weight lanes are set to index 0 during a real order change (the glTF recommended convention); no-op leaves them alone. All original joint values must be in range, even inactive. Validate each primitive's 4/8-lane pairing, finite nonnegative weights, total as prescribed and no duplicate active joints. If a remapped byte index no longer fits uint8, promote only that new accessor to uint16. Never truncate. Identical new data reuses its original accessor; transformed accessors are shared when the original JOINTS and WEIGHTS combination is the same. Weight data remains byte-identical.
3. Inverse bind matrices (if present) are copied as 64-byte FLOAT MAT4 records in requested joint order, without numeric conversion. If the source accessor has more rows than joints, its unused trailing rows are left in place. If omitted, identity matrices are implied and omission stays. Same matrix payload can reuse original accessor.
4. For each mesh instantiated by the selected skin, update only the necessary JOINTS references. If other nodes instantiate that same mesh with another skin or no skin, and updated joint attributes are needed, clone only its mesh JSON and redirect the selected skin's nodes to the new mesh. All other nodes/mesh uses/accessors remain untouched. A mesh solely used by the selected skin may be updated in place in the output JSON; multiple same-skin instances continue sharing it. Morph targets and all other primitive attributes/materials/mesh weights remain as-is.
5. Append changed accessor data and aligned buffer views. Existing logical BIN bytes are an exact prefix, existing accessors and bufferViews are exact JSON entries, original skin node hierarchy and animations unchanged. Source JSON is reserialized, and chunk offsets/padding/lengths may change. Report the mapping, inverse bind matrix reference, per-mesh and primitive/accessor changes, number of mesh clones, promoted accessors, active/changed/reset lane counts (counts per processed mesh primitive, not multiplied by node instances), original/appended BIN bytes and SHA-256.

The core skinning invariant is that every nonzero lane retains its original target joint node, weight and inverse bind matrix. For any joint world pose J, inverse bind matrix B, and position v, the weighted contribution w*J*B*v is unchanged. Active lane order is the same; a zero lane contributes zero. This is not a floating-point re-sampling operation. Skin ordering itself changes, so an external custom system that stores its own raw ordinal references needs explicit review.

## Supported / held

- GLB 2.0 JSON+BIN, one embedded buffer, bounded to 256 MiB; glTF input must already be structurally valid. Reference guide may be JSON-only GLB without buffers. This is not a complete glTF validator. External image URI held; embedded PNG/JPEG preserved. No separate .gltf, sparse changed JOINTS/WEIGHTS/IBM, compression or unknown extensions. Core plus narrowly scoped KHR_materials_unlit and KHR_texture_transform on their regular material/textureInfo sites are allowed. The converter does not decode or modify these material payloads.
- One selected skin per operation, 1–65,536 unique joint node indices; skeleton property retained. Uninstantiated skin, skinned node without mesh, malformed permutation/name set, wrong accessors or invalid bounds HOLD.
- JOINTS_0 (plus optional JOINTS_1), VEC4 uint8/uint16 nonnormalized. WEIGHTS_0/1 float or normalized uint8/uint16, matching counts including POSITION count, same weight component type across sets; correctly aligned dense interleaving supported. Normalized integer sums must be exactly 255 or 65535 across sets; float sums within 2e-7 × active count of 1 (validator guidance). No negative/out-of-range or all-zero weights, duplicate positive joint lanes, missing sets, third or higher set, or mixed weights component types. This intentionally does not repair weights.
- IBM FLOAT MAT4 dense nonvertex bufferView, n or more matrices, finite affine fourth row [0,0,0,1]; no sparse/strided IBM. Original min/max if present on replaced index accessors recomputed; name retained. Selected skin extras and extra payload on altered-order JOINTS/IBM accessors are held because they might encode ordinals. Other arbitrary extras retained opaque, not interpreted. Known mesh targetNames survive.
- No reordering of global nodes, skeleton retarget, animation edits, normalization, weight sorting, geometry modification, user metadata reconciliation, or removal of old meshes/accessors. External program assumptions and client limits may differ (e.g. support only 4 influences, or cap bone counts). No universal runtime/GPU rendering guarantee.

## Original synthetic examples

All panel geometry, skeletons, bind matrices and procedural translations/rotations made by this project. No third-party art or character model.

- animated_morph: joint motion and morph weight; arbitrary original joint ordering, interleaved inputs.
- implicit_ibm: skin with omitted IBM and normalized ushort weights.
- two_sets: 8 lanes with six active influences.
- shared_mesh_skins: different skins instantiate same mesh, requiring JSON clone for selected skin.
- promote_byte: 260 bones, original byte joints promote to ushort.
- shared_same_skin: both nodes share same skin; no mesh clone.
- shared_joint_different_weights: joint accessor shared between primitives with different active weight lanes; zero-lane behavior requires separate transformed accessors. IBM contains unused trailing matrices.
- noop: order unchanged, original GLB bytes.
- reference_names: different joint node indices in reference, exact matching names order.

Each folder contains target.glb, aligned.glb, receipt.json and explicit order.json (or reference.glb for name matching). Regenerate using python -B make_examples.py.

## Independent and actual app verification

```sh
# Optional independent NumPy 2.3.5
python -B tests/test_oracle.py
# Optional Blender 4.3.2
python -B tests/test_native.py
# Optional Godot 4.8
python -B tests/test_godot.py
# Check distribution and native audio-free receipts after native tests
python -B tests/test_audio_scope.py
```

- 229 synthetic GLBs, independent binary reader and NumPy matrix oracle: 7,854 active lane checks, 2,724 vertices across all processed instances (including unaffected skins), seven independent affine joint poses per vertex, 76,272 homogeneous four-component skinned coordinates exactly equal. 105 shared mesh clones, one byte-to-short promotion, 29 negative/CLI checks. Original BIN data, accessors, other primitive/skin/node data, IBM trailing rows, weights, repeated same-order byte identity and matching reference names despite differing node indices were verified.
- **Blender 4.3.2**: six input/output pairs (12 real native .blend projects), import -> save -> reopen, evaluate actual active glTF animation at frames 0,6,12,24,36,48. All vertex group names/weights, bone names, vertex/polygon counts and shape key names agree; all 864 evaluated world-space mesh XYZ coordinates exactly equal (max abs delta 0). The separately generated bone visualization Icosphere was excluded by identifying actual GLB skinned mesh node names. The pose is verified to change over the animation. Includes morphs, two sets, omission of IBMs, shared separate skins, 260 joints, and same-skin mesh reuse.
- **Godot 4.8 stable**: six input/output pairs (12 generated, saved and reopened native PackedScene projects) using actual GLTFDocument. Compare real ArrayMesh bones/weights, Skin binds and bone names. Set four distinct manual skeleton poses and compute CPU base-vertex skin deformation from actual imported resources (including skeleton global transform). All 576 XYZ components exactly equal, matching named active influences; tested 4/8-lane surfaces and shared/260-bone rigs. This is native import and CPU resource evaluation, not GPU rendering or Godot animation-playback/morph-combination verification. Blender is the native animation+shape key check.
- Audio-free scope: after reopening every one of the 12 temporary Blender projects, assert no sound datablocks, speaker datablocks/objects or sequencer strips. All 12 generated Godot scenes after reopening have no AudioStreamPlayer variants or audio animation tracks; saved native scene text has no AudioStream resource. All 19 distributed GLBs have no extension/audio or external media, only transform/weight animation channels. No .blend/.tscn project or audio/video file is in the ZIP. JSON receipts in verification/, including audio_scope.json. Tests are on synthetic assets, not a broad production-asset/device/performance study.

## Primary references / existing alternatives

- [Khronos glTF 2.0 Specification, Skins](https://registry.khronos.org/glTF/specs/2.0/glTF-2.0.html#skins): joint array/IBM order, JOINTS/WEIGHTS semantics, active-weight requirements.
- [Khronos glTF skin tutorial](https://github.com/KhronosGroup/glTF-Tutorials/blob/main/gltfTutorial/gltfTutorial_020_Skins.md): weighted joint matrices.
- [glTF Transform Skin API](https://gltf-transform.dev/modules/core/classes/Skin), [reorder](https://gltf-transform.dev/modules/functions/functions/reorder) and [dedup code](https://github.com/donmccurdy/glTF-Transform/blob/main/packages/functions/src/dedup.ts): existing low-level skin APIs, vertex reorder for compression and skin dedup. Programmable general asset transforms already exist. Vertex order optimization is distinct from an explicit skin joint slot reindex.
- [Blender glTF 4.3 manual](https://docs.blender.org/manual/en/4.3/addons/import_export/scene_gltf2.html): importing/exporting skin, bone orientation and influences.
- [Godot GLTFDocument](https://docs.godotengine.org/en/stable/classes/class_gltfdocument.html), [Skin 4.8](https://docs.godotengine.org/en/4.8/classes/class_skin.html), [Skeleton3D 4.8](https://docs.godotengine.org/en/4.8/classes/class_skeleton3d.html) and [Mesh](https://docs.godotengine.org/en/latest/classes/class_mesh.html): actual importer/resource APIs.

Joint rearrangement with index/matrix remapping is established. The practical contribution is a dependency-free bounded CLI that aligns an explicit target order or named reference, respects shared mesh users, permits safe component promotion, leaves old buffers/weights untouched, HOLDs inconsistent inputs and supplies explicit native/independent receipts. No claim that no equivalent existing workflow exists.

MIT license covers original code and synthetic assets. Third-party tools and specifications keep their respective licenses.
