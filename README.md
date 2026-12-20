# AI Influencer Generator

[![GitHub stars](https://img.shields.io/github/stars/floodshark100-jpg/AI-Influencer-Generator?style=social)](https://github.com/floodshark100-jpg/AI-Influencer-Generator/stargazers)
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/floodshark100-jpg/AI-Influencer-Generator/blob/main/AI_Influencer.ipynb)

Create and customize your own virtual AI influencer using open-source image, voice and lip-sync models, plus an OpenAI API key for prompt generation.

## Related Projects

- [MuAPI](https://muapi.ai) — Unified API for image, video, and audio generation across hundreds of AI models. Explore the [image and video playground](https://muapi.ai/playground) and [access keys](https://muapi.ai/access-keys).
- [Free-AI-Social-Media-Scheduler](https://github.com/Anil-matcha/Free-AI-Social-Media-Scheduler) — Schedule your AI influencer content across all social platforms automatically
- [Open-AI-UGC](https://github.com/Anil-matcha/Open-AI-UGC) — Generate AI UGC video ads with realistic AI actors
- [Open-Generative-AI](https://github.com/Anil-matcha/Open-Generative-AI) — Free open-source studio for 200+ AI image & video models
- [ai-creator-academy](https://github.com/Anil-matcha/ai-creator-academy) — free curriculum teaching creators how to monetize AI influencer content
- [AI-Youtube-Shorts-Generator](https://github.com/SamurAIGPT/AI-Youtube-Shorts-Generator) — Generate YouTube Shorts automatically
- [AI-Faceless-Video-Generator](https://github.com/SamurAIGPT/AI-Faceless-Video-Generator) — Create talking face videos
- [Text-To-Video-AI](https://github.com/SamurAIGPT/Text-To-Video-AI) — Text to video generation

## Tutorial

Read the full guide: [AI Influencer Automation to Earn $10K/Month](https://medium.com/@anilmatcha/ai-influencer-automation-to-earn-10k-month-for-free-b8936212bcb9)

## Demo

https://github.com/user-attachments/assets/c5c27c58-7f3d-450e-a1dc-26984a0d2c05

## Features

- **AI Image Generation** - Create unique influencer personas with Stable Diffusion
- **Text-to-Speech** - Generate natural voiceovers with gTTS
- **Lip Sync Animation** - Bring images to life with SadTalker
- **Consistent Characters** - Maintain the same AI persona across content
- **Mostly Open Source** - Image, voice and video run on open-source models; only prompt generation uses the OpenAI API

## How It Works

```
Prompt → Stable Diffusion Image → gTTS Audio → SadTalker Video → AI Influencer Content
```

1. **Design Your Persona** - Use AI to generate consistent character images
2. **Create Scripts** - Write or generate content for your influencer
3. **Generate Voice** - Convert scripts to speech with text-to-speech
4. **Animate** - Use lip-sync technology to create talking videos
5. **Publish** - Post content to social media platforms

## Quick Start

### Requirements

- **An OpenAI API key.** The notebook calls the OpenAI API to turn your character description into an image prompt, and it stops with an error if no key is set. Create one at https://platform.openai.com/api-keys. API usage is billed by OpenAI, so your account needs credit.
- **An NVIDIA GPU with CUDA.** Stable Diffusion and SadTalker run on the GPU. In Colab, choose **Runtime → Change runtime type → GPU**.

### Option 1: Google Colab (Recommended)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/floodshark100-jpg/AI-Influencer-Generator/blob/main/AI_Influencer.ipynb)

1. Open the notebook in Google Colab and switch the runtime to a GPU
2. Add your OpenAI key as a Colab secret: click the 🔑 icon in the left sidebar, add a secret named `OPENAI_API_KEY`, and turn on **Notebook access**
3. Run each cell in order. The first cells install all dependencies (SadTalker, PyTorch, diffusers, gTTS, openai) and download the lip-sync models, so there is no separate install step
4. Edit the character description and script in the last cell, then download your generated video from `SadTalker/results/`

### Option 2: Run It Yourself

There is no `requirements.txt`. The notebook installs everything it needs from its own setup cells, and those cells are written for Colab: they use `apt`, `sudo` and Python 3.8, and expect an NVIDIA GPU. To run it outside Colab, use a Debian or Ubuntu machine with a CUDA GPU and Jupyter, then:

```bash
git clone https://github.com/floodshark100-jpg/AI-Influencer-Generator.git
cd AI-Influencer-Generator
export OPENAI_API_KEY="sk-..."   # your OpenAI API key
jupyter notebook AI_Influencer.ipynb
```

Outside Colab, the notebook reads the key from the `OPENAI_API_KEY` environment variable. You can also paste it into the API key cell where it says `your-openai-api-key-here`.

## Tech Stack

| Technology | Purpose |
|------------|---------|
| Stable Diffusion | AI image generation |
| gTTS | Text-to-speech |
| SadTalker | Lip-sync animation |
| OpenAI GPT | Prompt generation |

## Use Cases

- **Social Media Content** - Instagram, TikTok, YouTube
- **Brand Ambassadors** - Create virtual product representatives
- **Educational Content** - AI tutors and presenters
- **Entertainment** - Virtual characters and personas

## Tips for Success

1. **Consistency** - Use similar prompts to maintain character appearance
2. **Quality Audio** - Clear scripts produce better lip-sync results
3. **Lighting** - Generated images with good lighting animate better
4. **Resolution** - Higher resolution images produce better videos

## Contributing

Contributions are welcome! Feel free to submit a Pull Request.

If you enjoy using AI Influencer, please give us a star to show your support!

## Follow for Updates

- [Anil Chandra Naidu Matcha](https://twitter.com/matchaman11)
- [Ankur Singh](https://twitter.com/ankur_maker)

## License

MIT License - see [LICENSE](LICENSE) for details.
