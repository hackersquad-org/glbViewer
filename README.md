# 3D Asset Viewer (`glbViewer`)

A lightweight, offline-capable Three.js 3D game asset viewer built with Vite.

## Supported Formats

- **glTF / GLB** (`.glb`, `.gltf`) — includes local **Draco** and **Meshopt** decompression + animations
- **Wavefront OBJ** (`.obj`) — with optional `.mtl` and textures (drop or select together)
- **PLY** (`.ply`) — meshes and point clouds with vertex colors
- **FBX** (`.fbx`) — with animations
- **STL** (`.stl`)
- **Collada** (`.dae`)
- **3DS** (`.3ds`)

## Features

- Drag & drop single files, multiple files (e.g. `.gltf` + `.bin` + textures or `.obj` + `.mtl`), or entire folders
- Studio IBL lighting (`RoomEnvironment`), ACES Filmic tone mapping, soft ground shadows, and backdrop presets
- Auto-centering, auto-scaling, and camera presets (`Front`, `Back`, `Left`, `Right`, `Top`, `Iso`)
- Asset inspector (mesh, vertex, triangle, material counts, and original dimensions)
- Wireframe, flat shading, grid, axes, bounding box, auto-rotate, animation playback, and PNG screenshot export
- Optional URL query loading: `?url=/path/to/model.glb`

## Run Locally

```bash
cd glbViewer
npm install
npm run dev
```

Then open `http://localhost:5173`.

## Production Build

```bash
npm run build
npm run preview
```
