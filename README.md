# Whisper Stream - Windows

Real-time speech streaming using Whisper.cpp with Vulkan GPU support.

## Overview
This repository contains the Windows executable for real-time speech recognition and streaming using OpenAI's Whisper model.

## Features
- **Real-time streaming**: Live microphone transcription
- **Vulkan GPU acceleration**: 2-5x faster processing (on compatible hardware)
- **Voice Activity Detection**: Smart speech detection
- **Multiple language support**: Transcribe and translate
- **Lightweight**: Single executable with minimal dependencies

## Quick Start

1. **Download the model** (required):
   ```bash
   # Download the base English model (142MB)
   curl -L -o ggml-base.en.bin https://huggingface.co/ggerganov/whisper.cpp/resolve/main/ggml-base.en.bin
   ```

2. **Run the streaming executable**:
   ```cmd
   # Basic streaming
   whisper-stream.exe -m ggml-base.en.bin

   # Advanced streaming with voice activity detection
   whisper-stream.exe -m ggml-base.en.bin -t 8 --step 500 --length 5000 -vth 0.6

   # Live translation (translate to English)
   whisper-stream.exe -m ggml-base.en.bin --translate
   ```

## Command Options

```
whisper-stream.exe [options]

Options:
  -h,       --help          Show help
  -t N,     --threads N     Number of threads (default: 4)
            --step N        Audio step size in ms (default: 3000)
            --length N      Audio length in ms (default: 10000)
            --keep N        Audio to keep from previous step in ms (default: 200)
  -c ID,    --capture ID    Capture device ID (default: -1)
  -mt N,    --max-tokens N  Max tokens per chunk (default: 32)
  -ac N,    --audio-ctx N   Audio context size (default: 0)
  -bs N,    --beam-size N   Beam size (default: -1)
  -vth N,   --vad-thold N   Voice activity threshold (default: 0.60)
  -fth N,   --freq-thold N  High-pass frequency cutoff (default: 100.00)
  -tr,      --translate     Translate to English
  -nf,      --no-fallback   No temperature fallback
  -ps,      --print-special Print special tokens
  -kc,      --keep-context  Keep context between chunks
  -l LANG,  --language LANG Spoken language (default: en)
  -m FNAME, --model FNAME   Model path (default: models/ggml-base.en.bin)
  -f FNAME, --file FNAME    Text output file
  -tdrz,    --tinydiarize   Enable tinydiarize
  -sa,      --save-audio    Save recorded audio
  -ng,      --no-gpu        Disable GPU
  -fa,      --flash-attn    Enable flash attention
```

## Model Downloads

Download additional models from [Hugging Face](https://huggingface.co/ggerganov/whisper.cpp):

```bash
# Smaller, faster model (75MB)
curl -L -o ggml-tiny.en.bin https://huggingface.co/ggerganov/whisper.cpp/resolve/main/ggml-tiny.en.bin

# Better accuracy (466MB)
curl -L -o ggml-small.en.bin https://huggingface.co/ggerganov/whisper.cpp/resolve/main/ggml-small.en.bin

# High accuracy (1.5GB)
curl -L -o ggml-medium.en.bin https://huggingface.co/ggerganov/whisper.cpp/resolve/main/ggml-medium.en.bin
```

## Requirements

- **Windows 10/11**
- **Microphone** (for real-time streaming)
- **GPU with Vulkan support** (optional, for acceleration)
- **Model file** (download separately)

## Performance

- **CPU-only**: ~1-2x real-time (depends on hardware)
- **GPU with Vulkan**: 2-5x faster than CPU
- **Recommended model**: `ggml-base.en.bin` (balance of speed and accuracy)

## Troubleshooting

### "Model not found"
- Ensure the model file is in the same directory as the executable
- Use the `-m` flag to specify the model path

### "No audio input"
- Check Windows microphone permissions
- Ensure microphone is not muted
- Try different audio devices with `-c` flag

### "Vulkan not detected"
- The executable will fallback to CPU if Vulkan is not available
- Update GPU drivers for better Vulkan support

## Build from Source

This executable was built from [whisper.cpp](https://github.com/ggerganov/whisper.cpp) with:
- Vulkan GPU support
- SDL2 for audio capture
- Visual Studio 2022
- Windows 11

For build instructions, see the [whisper.cpp repository](https://github.com/ggerganov/whisper.cpp).

## License

This build follows the same license as whisper.cpp (MIT License).