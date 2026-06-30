# GLB to USD Conversion for Isaac Sim

A complete guide for converting a Draco-compressed GLB file to USD for use in NVIDIA Isaac Sim.

## Prerequisites

- Node.js 20+ (via nvm)
- Python 3 (conda/system)
- `pygltflib` Python package
- `gltf-transform` CLI
- NVIDIA Isaac Sim

---

## Step 1 — Install Node 20 and gltf-transform

```bash
# Install nvm
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash
source ~/.bashrc

# Install Node 20
nvm install 20
nvm use 20

# Install gltf-transform
npm install -g @gltf-transform/cli
```

---

## Step 2 — Install pygltflib

```bash
pip install pygltflib
```

Verify it installed in the right Python:

```bash
python3 -c "import pygltflib; print(pygltflib.__version__)"
```

---

## Step 3 — Diagnose the GLB

Check what extensions the file uses. Draco compression (`KHR_draco_mesh_compression`) will cause empty meshes in Isaac Sim.

```bash
python3 -c "
import struct, json
with open('input.glb', 'rb') as f:
    f.read(12)
    chunk_len = struct.unpack('<I', f.read(4))[0]
    f.read(4)
    data = json.loads(f.read(chunk_len))
    print('Extensions used:', data.get('extensionsUsed', 'none'))
    print('Extensions required:', data.get('extensionsRequired', 'none'))
    print('Mesh count:', len(data.get('meshes', [])))
    print('Node count:', len(data.get('nodes', [])))
"
```

---

## Step 4 — Remove Draco Compression

Isaac Sim's Asset Converter uses ASSIMP internally which cannot decompress Draco. Strip it with gltf-transform:

```bash
gltf-transform optimize input.glb output_clean.glb --no-compress
```

Verify Draco is gone:

```bash
python3 -c "
import struct, json
with open('output_clean.glb', 'rb') as f:
    f.read(12)
    chunk_len = struct.unpack('<I', f.read(4))[0]
    f.read(4)
    data = json.loads(f.read(chunk_len))
    print('Extensions used:', data.get('extensionsUsed', 'none'))
"
```

`KHR_draco_mesh_compression` should no longer appear.

---

## Step 5 — Prepare the GLB (Python Script)

This script does three things:

- Extracts all embedded textures to disk for inspection
- Gives every texture a unique name (prevents scrambled textures in Isaac Sim)
- Strips `KHR_materials_unlit` which Isaac Sim's converter cannot handle

Save as `prepare_glb.py` and run with `python3 prepare_glb.py`:

```python
import pygltflib
import os

glb_path = "/home/eric/Downloads/output_clean.glb"
out_glb_path = "/home/eric/Downloads/output_final.glb"
tex_dir = "/home/eric/Downloads/output/textures"

os.makedirs(tex_dir, exist_ok=True)

print("Loading GLB...")
glb = pygltflib.GLTF2().load(glb_path)
blob = glb.binary_blob()

# Extract textures from buffer views
print(f"Extracting {len(glb.images)} textures...")
for i, image in enumerate(glb.images):
    if image.bufferView is not None:
        bv = glb.bufferViews[image.bufferView]
        img_data = blob[bv.byteOffset: bv.byteOffset + bv.byteLength]
        ext = "jpg" if img_data[:2] == b'\xff\xd8' else "png"
        name = image.name or f"texture_{i}"
        out_path = os.path.join(tex_dir, f"{name}_{i}.{ext}")
        with open(out_path, "wb") as f:
            f.write(img_data)
        print(f"  [{i}] {name}_{i}.{ext} ({bv.byteLength // 1024}KB)")

# Give every image a unique name to prevent texture scrambling
print("\nRenaming textures to be unique...")
for i, image in enumerate(glb.images):
    image.name = f"{image.name}_{i}"

# Strip KHR_materials_unlit so Isaac Sim reads PBR materials correctly
print("Stripping KHR_materials_unlit...")
for material in glb.materials:
    if material.extensions and "KHR_materials_unlit" in material.extensions:
        del material.extensions["KHR_materials_unlit"]
    if material.extensions == {}:
        material.extensions = None

if glb.extensionsUsed and "KHR_materials_unlit" in glb.extensionsUsed:
    glb.extensionsUsed.remove("KHR_materials_unlit")
if glb.extensionsRequired and "KHR_materials_unlit" in glb.extensionsRequired:
    glb.extensionsRequired.remove("KHR_materials_unlit")

glb.save(out_glb_path)
print(f"\nSaved: {out_glb_path}")
print("Ready for Isaac Sim conversion.")
```

```bash
python3 prepare_glb.py
```

---

## Step 6 — Convert to USD in Isaac Sim

Open Isaac Sim, then go to **Window → Script Editor**. Paste and run the following:

```python
import asyncio
import omni.kit.asset_converter as converter

async def convert():
    context = converter.AssetConverterContext()
    context.ignore_materials = False
    context.ignore_animations = True
    context.single_mesh = False

    task = converter.get_instance().create_converter_task(
        "/home/eric/Downloads/output_final.glb",
        "/home/eric/Downloads/output/model_final.usd",
        None,
        context
    )
    success = await task.wait_until_finished()
    if success:
        print("Conversion successful!")
    else:
        print("Failed:", task.get_error_message())

asyncio.ensure_future(convert())
```

Progress and errors will appear in **Window → Console**.

---

## Step 7 — Fix Units and Coordinate Offset

The converted USD will have wrong units and may be far from the origin (common with photogrammetry sources). Run this in the Isaac Sim Script Editor after conversion:

```python
from pxr import Usd, UsdGeom, Gf

stage = Usd.Stage.Open("/home/eric/Downloads/output/model_final.usd")

# Fix units and up axis to Isaac Sim conventions
UsdGeom.SetStageMetersPerUnit(stage, 1.0)
UsdGeom.SetStageUpAxis(stage, UsdGeom.Tokens.z)

# Re-center to origin
# Get offset from first node and subtract from all nodes
world = stage.GetPrimAtPath("/World")
children = [p for p in world.GetChildren() if p.GetAttribute("xformOp:translate")]

if children:
    first_t = children[0].GetAttribute("xformOp:translate").Get()
    offset = Gf.Vec3d(first_t[0] * 0.01, first_t[1] * 0.01, first_t[2] * 0.01)

    for prim in children:
        t_attr = prim.GetAttribute("xformOp:translate")
        if t_attr:
            t = t_attr.Get()
            new_t = Gf.Vec3d(
                t[0] * 0.01 - offset[0],
                t[1] * 0.01 - offset[1],
                t[2] * 0.01 - offset[2],
            )
            t_attr.Set(new_t)

stage.GetRootLayer().Save()
print("Units and coordinates fixed.")
```

---

## Summary of Files

| File | Description |
|---|---|
| `input.glb` | Original Draco-compressed GLB |
| `output_clean.glb` | Draco removed by gltf-transform |
| `output_final.glb` | Unlit materials stripped, textures renamed — ready for Isaac Sim |
| `output/model_final.usd` | Final USD for use in Isaac Sim |
| `output/textures/` | Extracted texture files |

---

## Common Issues

**Empty meshes in USD** — Caused by Draco compression. Make sure Step 4 removed `KHR_draco_mesh_compression` before converting.

**Scrambled textures** — Caused by duplicate texture names. Step 5 fixes this by appending the index to each image name.

**No textures at all** — Caused by `KHR_materials_unlit`. Step 5 strips this so Isaac Sim reads the PBR base color texture correctly.

**Mismatched units warning** — Caused by `metersPerUnit = 0.01` (centimeters). Step 7 fixes this.

**Asset far from origin / physics instability** — Caused by geographic coordinate offsets from photogrammetry export. Step 7 re-centers the asset.

**Isaac Sim crash on drag and drop** — Use the Script Editor conversion method in Step 6 instead.
