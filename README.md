# ComfyUI Frontend Integration (`shamthorat/shamthorat`)

This repository includes the official ComfyUI web frontend ([Comfy-Org/ComfyUI_frontend](https://github.com/Comfy-Org/ComfyUI_frontend), v1.63.0) inside [`comfyui-frontend/`](./comfyui-frontend).

## Quick Start

1. Install dependencies (requires Node.js 22+ and `pnpm`):
   ```bash
   cd comfyui-frontend
   pnpm install
   ```

2. Run the frontend dev server against a local ComfyUI backend (default `http://127.0.0.1:8188`):
   ```bash
   pnpm dev
   ```

3. Build production assets:
   ```bash
   pnpm build:dist
   ```
