# Kairo Studio 2.3

Local AI upscaling for video and images on Windows. Choose Fast, Ultra or Native AI, preview a frame, adjust colors and export a batch. Video tools include audio controls, RIFE interpolation, trim and resume.

**[Download Kairo Studio 2.3 for Windows x64](https://github.com/varunkurdia01-lgtm/Kairo-Studio/raw/refs/heads/main/Kairo-Studio-2.3-Windows-x64.zip)**

Use the direct download above. If you use GitHub’s **Code → Download ZIP**, extract the inner Windows ZIP as well.

## Getting started

1. Extract the entire ZIP to a short, writable folder. Keep the files together.
2. Open **KairoStudio.exe** and confirm the first-run download. The package includes Python. You do not need to build the app, install Python separately or run as administrator.
3. Keep the setup window open. If interrupted, launch the EXE again in the same folder. After setup, image and video processing runs locally.
4. Start with **Anime Video Fast 4×**, **Fast** scaling and **Original FPS**. Use **Compare frame** before a long export. Choose TensorRT once to build a cache for your own GPU.

## Requirements

- Windows 10 or 11 x64, Windows curl and a compatible NVIDIA CUDA GPU with an up-to-date driver. Tested on an RTX 3060 Laptop GPU with 6 GB VRAM. Other hardware may behave differently.
- Internet for first setup, about 5 GB of downloads and 16 GB free space plus room for exports.
- If DLLs are missing, check the [Microsoft Visual C++ x64 runtime](https://aka.ms/vs/17/release/vc_redist.x64.exe). For setup failures, see `setup-error.txt` in the extracted folder.

## Verification

This is an unsigned Windows build. Check the ZIP using PowerShell before running it.

```powershell
Get-FileHash .\Kairo-Studio-2.3-Windows-x64.zip -Algorithm SHA256
```

Expected SHA-256 `6d8a2b4e57eb07b5f2b6ee0de209f0e8cd73a1d5169dd5f68a1b34416d6bcc7d`

Setup verifies dependency downloads against the SHA-256 values in `downloads.json`. It retrieves third-party libraries and models from PyPI, PyTorch, NVIDIA, GitHub and Hugging Face. See **START HERE.txt** and **Guide.txt** for credits and component terms. Only load trusted models. Settings and recent file paths are saved in your extracted folder, so share the original download link.

The extracted build was tested locally with a PNG and a short 60 fps MP4 with audio. The setup test reused local PyTorch and TensorRT libraries. A fresh download of those two large packages on another PC has not been tested.
