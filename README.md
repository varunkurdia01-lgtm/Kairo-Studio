# Kairo Studio 2.3.1

[**Download Kairo Studio for Windows x64**](https://github.com/varunkurdia01-lgtm/Kairo-Studio/raw/refs/heads/main/Kairo-Studio-2.3-Windows-x64.zip)

Local AI upscaling for video and images. Includes Color Studio, comparison tools, RIFE interpolation and batch exports. This update fixes the Torch import failure at step 34. The ZIP filename stays the same for existing links.

## Install
1. Extract the ZIP. Open **KairoSetup-2.3.1.exe**. This is an unsigned build. Check the archive checksum below before running it.
2. Check the GPU shown, leave **Create a desktop shortcut** selected and click **Install**. Wait for **Open Kairo**. No terminal, system Python or separate compiler is needed.
3. Start with **Anime Video Fast 4×**, **Fast** scaling, **Auto** tiles and **Original FPS**. Select TensorRT once to build a local engine. Check the model path below Size when using Native AI.

Windows 10/11 x64, a compatible NVIDIA CUDA GPU with a current driver and about 16 GB free space are recommended. The installer selects the NVIDIA GPU with the most VRAM reported by nvidia-smi. Auto tiles adapt to available memory. Intel-only and AMD-only laptops are unsupported. This build was developed on an RTX 3060 Laptop GPU with 6 GB VRAM.

The first run downloads roughly 5 GB from the original component hosts. Windows curl runs in the background. Setup verifies SHA-256 hashes and installs locally under `%LOCALAPPDATA%\Programs\KairoStudio`. Reopen the installer to resume. See setup.log in that folder for details. If runtime DLLs are missing, check the [Microsoft Visual C++ x64 runtime](https://aka.ms/vs/17/release/vc_redist.x64.exe). Keep your exports and settings when removing the application.

**Already on 2.3 and stopped at step 34?** Close the old error prompt and reopen KairoStudio.exe from the same extracted folder once to resume with the installed Torch libraries. The new installer uses a separate folder. A new installation may download dependencies again.

## Source and credits

The ZIP includes the application, installer and build sources under **Source**. For a developer rebuild, use Python 3.12 x64 on Windows with .NET Framework 4.x C# compiler and run `python build.py` in Source. The script verifies the embedded Python archive, builds the EXE and produces a fresh shareable ZIP. Keep private settings, caches, engine plans, logs and user media out of releases.

See Guide.txt, models/LICENSE.txt and downloads.json in Source for component credits, license notices and exact package URLs. Each dependency has its own terms. The installer retrieves PyTorch, NVIDIA TensorRT, Qt for Python, FFmpeg, Real-ESRGAN, Real-CUGAN, RIFE and other dependencies from PyPI, PyTorch, NVIDIA, GitHub and Hugging Face. Media processing stays local.


ZIP SHA-256 `c79c2481ad0af81d9f75f08c3040f54a6d8409a961a3b43820b9d1fd625b9da5`
