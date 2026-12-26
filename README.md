# Qwen-Image-2.1 Precision Image Editing

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/anoopex1/Qwen-Image-2.1-Precision-Image-Editing/blob/main/Qwen_Image_2_1_Precision_Image_Editing.ipynb) ![Model](https://img.shields.io/badge/Diffusion-Qwen--Image--2.1_INT8-7952b3.svg) ![Text Encoder](https://img.shields.io/badge/Text_Encoder-Qwen3--VL_8B_INT8-blue.svg) ![Conditioning](https://img.shields.io/badge/Conditioning-Up_to_10_Reference_Images-blueviolet.svg) ![Acceleration](https://img.shields.io/badge/Acceleration-Triton_+_xFormers-brightgreen.svg)

An instruction-based multi-reference image editing pipeline built on **Qwen-Image-2.1** (INT8 ConvRot) and **ComfyUI**, designed to run on a Google Colab T4 GPU with a clean web interface and public Pinggy tunnel.

---

### Architecture & Conditioning Mechanics

Qwen-Image-2.1 is an open-weight foundation model designed for instruction-based image editing and generation. It operates on a 32-layer Single-Stream Diffusion Transformer (DiT) architecture where text prompt tokens and visual latent tokens are concatenated and processed through shared self-attention layers.

* **4-Channel Alpha VAE**: Features a four-channel variational autoencoder capable of directly generating and modifying RGBA images with native transparency, bypassing separate foreground matting steps.
* **Slot 1 (`<image1>`)**: The primary target canvas. The model anchors its spatial layout, perspective, and untargeted regions to this image.
* **Slots 2 to 10 (`<image2>` to `<image10>`)**: Auxiliary reference donors. The model extracts specified attributes (garments, backgrounds, accessories, lighting, or facial identity) and synthesizes them into `<image1>`.
* **Single-Image Processing ($N = 1$)**: When only Slot 1 is populated, instructions operate directly without index tags (e.g., background removal, style transfer, or lighting shifts).
* **Computational Acceleration**: The pipeline utilizes INT8 ConvRot matrix quantization, native hardware FP16 VAE decoding, and automatic reference token downscaling to 768px to prevent quadratic attention expansion during sampling.

---

### Usage

1. Click the **Open In Colab** badge above.
2. Go to **Runtime > Change runtime type** and select **T4 GPU**.
3. Run **Cell 1** to configure the environment, download the INT8 checkpoints, and start the ComfyUI backend engine.
4. Run **Cell 2** to launch the interactive editing interface and open the generated public HTTPS link.

---

### Notes

* **Colab Link Filename**: If your `.ipynb` notebook in the repository has a different filename than `Qwen_Image_2_1_Precision_Image_Editing.ipynb`, update the filename at the end of the **Open In Colab** badge URL accordingly.
* **API Keys**: If this repository is public, avoid hardcoding API keys in the notebook. Store sensitive keys in **Colab Secrets** and load them using `google.colab.userdata.get(...)`.
