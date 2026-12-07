# Qwen4 35B Strata Kits for Windows

Run **Qwen4-35B-A3B** locally on Windows with Strata and an NVIDIA GPU. Choose **IQ4_XS Loop** for three-pass reasoning or **Q5_K_XL** for a higher-precision quantization in standard mode. Both kits include a startup settings launcher and can serve Strata Chat, ShaetherLm, or another OpenAI-compatible client on the same PC.

<table>
<tr>
<td valign="middle">
<p><strong><a href="https://github.com/sebast242-creator/ShaetherLm">ShaetherLm for Windows</a></strong> is a free desktop workspace for running local models, working with project files, and resuming saved sessions.</p>
<p><strong><a href="https://github.com/sebast242-creator/ShaetherLm/releases/download/1.4.1/ShaetherLm.1.4.1.exe">Download the portable EXE</a></strong> · <a href="https://github.com/sebast242-creator/ShaetherLm/releases/tag/1.4.1">Release notes and downloads</a></p>
</td>
<td align="center" valign="middle"><img src="https://raw.githubusercontent.com/sebast242-creator/ShaetherLm/main/images/moodpulse%20vision.png" width="125" alt="ShaetherLm Mood Pulse Vision portrait"></td>
</tr>
</table>

Both kits were tested on a **GeForce RTX 5070 Ti with 16 GB of VRAM, 32 GB of system RAM, and an SSD**, with a **119K context window (121,856 tokens)**.

The kits install [Strata Terminal 0.2.28 (Control 0.1.75.0)](https://github.com/Niko1221/Strata/releases/tag/v0.2.28) and use the Windows CUDA engine 0.1.74.

## Download

| Windows kit | Inference mode | Model download | Free SSD space for setup | Files |
| --- | --- | ---: | ---: | --- |
| **UD-IQ4_XS Loop** | 3 passes with reasoning enabled; 1 pass with reasoning off | ~32 GB | ~60 GB | [Download ZIP](https://github.com/sebast242-creator/ShaetherLm/releases/download/1.4.1/ShaetherLm_Strata_Qwen4_35B_IQ4_XS_Loop_Windows_Kit_v1.0.zip) · [SHA-256](https://github.com/sebast242-creator/ShaetherLm/releases/download/1.4.1/ShaetherLm_Strata_Qwen4_35B_IQ4_XS_Loop_Windows_Kit_v1.0.zip.sha256) |
| **UD-Q5_K_XL** | Standard mode | ~43.2 GB | ~80 GB | [Download ZIP](https://github.com/sebast242-creator/ShaetherLm/releases/download/1.4.1/ShaetherLm_Strata_Qwen4_35B_Q5_Windows_Kit_v1.0.zip) · [SHA-256](https://github.com/sebast242-creator/ShaetherLm/releases/download/1.4.1/ShaetherLm_Strata_Qwen4_35B_Q5_Windows_Kit_v1.0.zip.sha256) |

## Install the kit

1. On 64-bit Windows, use an NVIDIA driver compatible with CUDA 13. Extract the ZIP to a writable folder on your SSD.
2. Run **`INSTALL.cmd`**. The installer downloads Strata and the model files, verifies their SHA-256 checksums, and writes the server profile. If the transfer is interrupted, run it again in the same folder. If you already have both original GGUF shards for your chosen quantization, run the installer with `-GGUFDirectory` and the path to those files.

## Start Strata — choose one method

**A. [Start inside ShaetherLm](#a-start-inside-shaetherlm)** — use **Settings → Connection → Strata**. ShaetherLm starts and manages the server.

**OR**

**B. [Start from the kit](#b-start-from-the-kit)** — run **`START-OPTIONS.cmd`**. Then use **Strata Chat**, **ShaetherLm → Compatible API**, or another compatible client.

- **IQ4_XS Loop API** `http://127.0.0.1:8185/v1`
- **Q5_K_XL API** `http://127.0.0.1:8186/v1`

### A. Start inside ShaetherLm

**Need the app?** [Download ShaetherLm for Windows](https://github.com/sebast242-creator/ShaetherLm/releases/tag/1.4.1#download-shaetherlm-for-windows).

In **Settings → Connection → Strata**, select the installed kit folder and its profile, `qwen4-iq4-xs-loop.json` or `qwen4-q5.json`, then click **Start Strata**. Set the context and response limit in ShaetherLm’s **Model** tab.

### B. Start from the kit

Run **`START-OPTIONS.cmd`** to choose the context window, response and thinking budgets, RAM and VRAM reserves, and drafting mode before launch. The **IQ4_XS Loop** kit offers **1 pass** for standard inference or **2 or 3 passes** for Loop. **Q5_K_XL** runs in standard mode. To use the kit's original profile, run **`START.cmd`**.

**Keep requested response budget** is checked by default. When the full reply budget exceeds the space left in the context window, Strata rejects the request. Clear the checkbox to let Strata shorten the budget to fit.

Once Strata is ready, choose where to chat.

- **Strata Chat.** Open the address shown in the server console. To use the launcher's response budget, set a positive value there and leave **Max tokens** blank in the chat. The response budget includes both reasoning and the final reply. A **thinking budget of 0** leaves reasoning without a separate cap. Choose the reasoning effort in Strata Chat.
- **ShaetherLm or another OpenAI-compatible client.** In ShaetherLm, choose **Settings → Connection → Compatible API**. Use the same values below in any compatible client on the same PC.

| Kit | Local API base URL | Model ID |
| --- | --- | --- |
| IQ4_XS Loop | `http://127.0.0.1:8185/v1` | `qwen4-35b-a3b-ud-iq4_xs` |
| Q5_K_XL | `http://127.0.0.1:8186/v1` | `qwen4-35b-a3b-ud-q5_k_xl` |

## Reference runs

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
