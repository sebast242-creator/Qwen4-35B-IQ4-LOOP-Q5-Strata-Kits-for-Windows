# Qwen4 35B Strata Kits for Windows

Run **Qwen4-35B-A3B** locally on Windows with Strata and an NVIDIA GPU. Choose **IQ4_XS Loop** for three-pass reasoning or **Q5_K_XL** for a higher-precision quantization in standard mode. Both kits include a startup settings launcher and can serve Strata Chat, ShaetherLm, or another OpenAI-compatible client on the same PC.

## Download

| Windows kit | Inference mode | Model download | Free SSD space for setup | Files |
| --- | --- | ---: | ---: | --- |
| **UD-IQ4_XS Loop** | 3 passes with reasoning enabled; 1 pass with reasoning off | ~32 GB | ~60 GB | [Download ZIP](https://github.com/sebast242-creator/ShaetherLm/releases/download/v1.4/ShaetherLm_Strata_Qwen4_35B_IQ4_XS_Loop_Windows_Kit_v1.0.zip) · [SHA-256](https://github.com/sebast242-creator/ShaetherLm/releases/download/v1.4/ShaetherLm_Strata_Qwen4_35B_IQ4_XS_Loop_Windows_Kit_v1.0.zip.sha256) |
| **UD-Q5_K_XL** | Standard mode | ~43.2 GB | ~80 GB | [Download ZIP](https://github.com/sebast242-creator/ShaetherLm/releases/download/v1.4/ShaetherLm_Strata_Qwen4_35B_Q5_Windows_Kit_v1.0.zip) · [SHA-256](https://github.com/sebast242-creator/ShaetherLm/releases/download/v1.4/ShaetherLm_Strata_Qwen4_35B_Q5_Windows_Kit_v1.0.zip.sha256) |

## Install and connect

1. On 64-bit Windows, use an NVIDIA driver compatible with CUDA 13. Extract the ZIP to a writable folder on your SSD.
2. Run **INSTALL.cmd**. The installer downloads Strata and the model files, verifies their SHA-256 checksums, and writes the server profile. If the transfer is interrupted, run it again in the same folder. If you already have both original GGUF shards for your chosen quantization, run the installer with `-GGUFDirectory` and the path to those files.
3. Run **`START-OPTIONS.cmd`** to choose your settings before launch, or **`START.cmd`** to use the kit's original profile. When Strata reports that it is ready, open the Strata Chat address shown in the console. To connect from ShaetherLm, choose **Settings → Connection → Compatible API** and use the values below. Any other OpenAI-compatible client on the same PC can use the same values.

| Kit | Local API base URL | Model ID |
| --- | --- | --- |
| IQ4_XS Loop | `http://127.0.0.1:8185/v1` | `qwen4-35b-a3b-ud-iq4_xs` |
| Q5_K_XL | `http://127.0.0.1:8186/v1` | `qwen4-35b-a3b-ud-q5_k_xl` |

If you prefer ShaetherLm to manage the server, choose **Settings → Connection → Strata**, then select the extracted kit folder and its generated profile, `qwen4-iq4-xs-loop.json` or `qwen4-q5.json`. Use one start method per server. [ShaetherLm for Windows](https://github.com/sebast242-creator/ShaetherLm)

### Manual startup settings

**`START-OPTIONS.cmd`** lets you set the context window, default response budget, thinking budget, RAM and VRAM reserves, and drafting mode. On **IQ4_XS Loop**, choose **1 pass** for standard inference or **2 or 3 passes** for Loop. **Q5_K_XL** runs in standard mode.

**Keep requested response budget** is checked by default. If the full requested reply budget no longer fits in the context window, Strata reports the limit. Clear the checkbox to let Strata shorten the budget to the remaining space.

To use the launcher's response budget in **Strata Chat**, set a positive budget in the launcher and leave **Max tokens** blank in the chat. The response budget includes both reasoning and the final reply. A **thinking budget of 0** leaves reasoning without a separate cap. Choose the reasoning effort in Strata Chat.

## Tested configuration

**GeForce RTX 5070 Ti · 16 GB VRAM · 32 GB RAM · SSD**  
Both reference runs used a **119K context window (121,856 tokens)**.

### IQ4_XS Loop

One request processed **57,022 prompt tokens** and generated **1,387 tokens at 65.7 tok/s** with three passes.

![Strata monitor running Qwen4 35B IQ4_XS Loop](https://raw.githubusercontent.com/sebast242-creator/ShaetherLm/main/images/Qwen4-35B-A3B-IQ4_XS_Strata%20LOOPED%20.png)

### Q5_K_XL

Recent requests decoded at **56–82 tok/s**. The monitor showed **26.7 GB of total system RAM in use** in the reference snapshot.

![Strata monitor running Qwen4 35B Q5_K_XL](https://raw.githubusercontent.com/sebast242-creator/ShaetherLm/main/images/Qwen4-35B-A3B_Q5_K_XL_Strata%20.png)

These are observed generation rates. Total response time depends on prompt length, cache reuse, and hardware.

## Upstream projects

- Base model by the Qwen Team and GGUF quantizations by Unsloth. [Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) · [Unsloth GGUF models](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF)
- Strata engine, Windows runtime and Qwen4 Loop adapter. [Strata](https://github.com/Niko1221/Strata) · [Qwen4 Strata adapter](https://huggingface.co/strata-engine/Qwen4-35B-A3B-Strata)
