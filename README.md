# Model Jutsu (MiniMax H3 Character Swap) — Google Colab

A **Run-all-safe** Google Colab notebook for running **ComfyUI-ModelJutsu** (a free, local, open-weight character swap workflow built on MiniMax H3) on a cloud GPU—useful if your computer does not have the VRAM, RAM, or disk space to run the full ~60 GB model stack locally.

This notebook was created using **Model Chief**'s YouTube video [**I Reverse Engineered Higgsfield and Made It Free**](http://www.youtube.com/watch?v=h_RLxkYgDEY), along with his custom nodes and workflow.

## Credits

### Colab Notebook & Setup
- **Maintainer:** Ismail Ouadia — Colab packaging, testing, debugging, and repository setup *(Python code & notebook drafted with Gemini)*

### Original Workflow & Tutorial
- **Creator:** Model Chief
- **Original Video:** [I Reverse Engineered Higgsfield and Made It Free](http://www.youtube.com/watch?v=h_RLxkYgDEY)
- **Workflow & Resources:** [modelchief.com/resources/comfyui-character-swap/](https://modelchief.com/resources/comfyui-character-swap/)
- **Custom Nodes:** [ModelChief/ComfyUI-ModelJutsu](https://github.com/ModelChief/ComfyUI-ModelJutsu)

All credit for the character swap workflow, custom nodes, and video tutorial goes to **Model Chief** and the respective open-weight model authors (`Comfy-Org`, `lightx2v`, `akatz-ai`).

## What the Workflow Does
- Swaps up to 4 people in a video at once (face, hair, clothes, and hand skin tone)
- Preserves the original audio and lip sync
- Keeps character identity consistent across fast cuts
- Lets you choose per person whether to keep clothes from the reference photo or from the original video
- Supports videos up to roughly 2.5 minutes long

## What This Notebook Includes (6 Cells)
1. **Setup & Custom Nodes:** Checks GPU and free disk space, installs `aria2`, `curl`, and system dependencies, and clones **ComfyUI**, **ComfyUI-Manager**, and **ComfyUI-ModelJutsu** (skips cloning if already present).
2. **Model Downloader & Verifier:** Downloads all 8 `.safetensors` files (~60 GB) straight from Hugging Face onto Colab using `aria2c` (4 connections) with an automatic `curl` fallback, skips completed files, verifies minimum file sizes, and prints an `OK` / `FAILED` summary. Includes a toggle to skip **Qwen 3.8** (~15 GB) and optional `HF_TOKEN` support (field or Colab Secrets).
3. **Background ComfyUI Server:** Launches ComfyUI detached on port `8188`, redirects output to `/content/comfy.log`, and exits as soon as the server responds so later cells are never blocked.
4. **UI Connection Options:** Defaults to **`iframe`** (embedded directly in Colab, no external account required). You can switch to **`ngrok`** (full-screen tab with a free authtoken), **`colab_window`**, or **`cloudflared`** and re-run only Cell 4 without restarting ComfyUI.
5. **Log & GPU Monitor:** Prints GPU VRAM usage, model folder listings, the last 40 lines of `/content/comfy.log`, and rendered files.
6. **Output Exporter:** Zips everything in `/content/ComfyUI/output/modeljutsu/` into `modeljutsu_outputs.zip` and downloads it to your computer.

## Recommended Runtime
- **GPU:** Google Colab **L4 (High RAM)** or **A100** (avoid T4 if loading the full stack alongside Qwen 3.8)
- **Disk:** At least ~70 GB free (~60 GB for all 8 models, or ~45 GB if skipping Qwen 3.8)

## Quick Start
1. Download the `.ipynb` file from this repository and upload it to Google Colab (**File → Upload notebook**), and grab `Model Jutsu.json` from [Model Chief's resource page](https://modelchief.com/resources/comfyui-character-swap/).
2. Set **Runtime → Change runtime type** to **L4 GPU (High RAM)** or **A100 GPU**.
3. Click **Runtime → Run all** (the first run typically takes ~8–15 minutes to download the models).
4. Once ComfyUI loads in **Cell 4**, drag and drop `Model Jutsu.json` onto the canvas.
   - *Safari note:* If the embedded `iframe` appears blank, uncheck **Prevent cross-site tracking** in **Safari → Settings → Privacy**, open Colab in Brave/Chrome, or switch `CONNECTION_METHOD` to `"ngrok"` with a free authtoken.
5. Replace the placeholder video and character image nodes with your own files (delete any unused **Load Image** nodes).
6. For a fast first test, set **`size`** to `480` and **`seconds`** to `5`, leave **`steps`** at `8`, and click **Run**.
7. Run **Cell 6** to download your rendered videos, then disconnect and delete your runtime (**Runtime → Disconnect and delete runtime**) so you stop using compute units while idle.

## Optional: Skipping Qwen 3.8
To save ~15 GB of download time and VRAM, uncheck **`DOWNLOAD_QWEN_PROMPT_WRITER`** in **Cell 2**. Inside ComfyUI, turn off **prompt maker**, clear the text box, click **Run** to generate the reference sheet and instructions, generate the detailed prompt with an external chatbot (Gemini, Claude, or ChatGPT), paste it back in, and click **Run** again.

## Models Downloaded
| Folder (`ComfyUI/models/...`) | File | Approx. Size | Purpose |
| :--- | :--- | :--- | :--- |
| `diffusion_models` | `minimax_h3_ref2va_pruned_int8_convrot.safetensors` | 21 GB | MiniMax H3 video generation model |
| `text_encoders` | `qwen3vl_32b_minimax_h3_nvfp4_awq.safetensors` | 16 GB | H3 prompt text encoder |
| `text_encoders` | `qwen3.8_27b_wxa8_gptq.safetensors` | 15 GB | Qwen 3.8 prompt writer *(optional)* |
| `vae` | `minimax_h3_video_vae_fp16.safetensors` | 5 GB | Video VAE |
| `vae` | `minimax_h3_audio_vae_fp32.safetensors` | 605 MB | Audio VAE |
| `loras` | `minimax_h3_fl2v_turbo_8step_v1.0_768p_comfyui_bf16.safetensors` | 2 GB | Turbo LoRA (8 steps) |
| `loras` | `h3_character_swap_v1.5.safetensors` | 155 MB | Character swap LoRA |
| `background_removal` | `birefnet.safetensors` | 444 MB | Reference photo background removal |
