**English** | [日本語](README.ja.md)

# AI Meta — ComfyUI

Reads the prompt, model and generation settings from the workflow that ComfyUI saves in PNG files. You can see them in the right panel and the viewer, and search by them.

## What it does

- Follows the workflow from the KSampler node to find the positive and negative prompt, and reads the model (checkpoint), LoRAs, embeddings, steps, CFG scale, sampler, seed, clip skip and upscale (hires) settings
- Shows them in the right panel and the viewer, switching between a tidy view ("Structured Data") and the original text ("Source Text")
- Highlights LoRAs, embeddings and weighting syntax such as `(word:1.2)`
- Copies a single tag when you click it, a whole prompt with its copy button, or everything with the button at the top
- Lets you search with `prompt:`, `negative:` and `model:`, and includes prompts in normal full-text search
- Works for PNG files inside archives that are expanded as virtual items, too

The display and settings are the same as AI Meta — Stable Diffusion / A1111.

## Settings

Change these under Settings → Extension → AI Meta — ComfyUI. The labels are shown in Japanese. Changes apply right away, without rescanning.

| Setting | What it controls | Default |
|---|---|---|
| Collapse long prompts (長文プロンプトを折りたたみ表示) | Shortens long prompts with a "Show more" button | Off |
| Highlight escaped parentheses (エスケープされた括弧 \\( \\) を強調表示) | Shows literal parentheses in names, such as `artoria pendragon \(lancer\)`, in green | On |
| Show weights as badges (重み付け構文 ( ) をバッジ表示) | When off, hides the parentheses and numbers of `(word:1.4)` | On |
| Highlight LoRA / embeddings (LoRA/Embedding の強調表示) | When off, shows `<lora:name:0.8>` as a plain gray badge | On |
| Show LoRA / embedding weights (LoRA/Embedding の重みをバッジ表示) | When off, hides only the `:0.8` part | On |

All of these change the "Structured Data" view only. "Source Text" always shows the original.

## Good to know

- Only PNG files are read.
- It understands the standard nodes: KSampler / KSamplerAdvanced, CLIPTextEncode, CheckpointLoader(Simple), LoraLoader, CLIPSetLastLayer, LatentUpscaleBy and UpscaleModelLoader. Prompt text is read only from CLIPTextEncode nodes, so text written in other (custom) nodes is not found.
- If a workflow has several KSampler nodes, the prompt is read from one of them only.
- The model hash is not shown, because ComfyUI does not save it.
- Prompts are read when an image is imported. For images imported before this extension was installed, right-click them and choose "Rescan".

## Source

Start with `manifest.json` and `plugins/main.js`. The look of the panel is in `panel.css`.
