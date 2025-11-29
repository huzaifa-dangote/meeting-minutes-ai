# Meeting Minutes AI

An AI-powered application that automatically generates structured meeting minutes from audio recordings. The tool transcribes meeting audio using Whisper and then uses various large language models to create well-formatted minutes with summaries, discussion points, takeaways, and action items.

## Features

- **Audio Transcription**: Uses OpenAI's Whisper model (via Hugging Face) to transcribe meeting audio
- **Multiple LLM Support**: Compare outputs from different AI models:
  - Microsoft Phi-4-mini-instruct (local/open-source)
  - OpenAI GPT-4o-mini
  - OpenAI GPT-5.1
  - Anthropic Claude Opus 4.5
  - Google Gemini 3 Pro
- **Structured Output**: Generates meeting minutes in markdown format with:
  - Summary (attendees, location, date)
  - Discussion points
  - Takeaways
  - Action items with owners
- **GPU Acceleration**: Automatically detects and uses Apple Silicon (MPS), CUDA, or CPU
- **Streaming Responses**: Real-time streaming output for better user experience

## Prerequisites

- Python 3.12+
- macOS (for MPS support) or Linux/Windows with CUDA (for GPU acceleration)
- `ffmpeg` installed (required for audio processing)
  ```bash
  brew install ffmpeg  # macOS
  ```

## Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd meeting-minutes-ai
   ```

2. **Create a virtual environment**
   ```bash
   python -m venv .venv
   source .venv/bin/activate  # On macOS/Linux
   # or
   .venv\Scripts\activate  # On Windows
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```
   
   Or install manually:
   ```bash
   pip install openai transformers torch accelerate huggingface-hub python-dotenv requests ipython ipywidgets
   ```

4. **Install ffmpeg** (if not already installed)
   ```bash
   brew install ffmpeg  # macOS
   # or use your system's package manager
   ```

## Setup

1. **Create a `.env` file** in the project root with your API keys:
   ```env
   OPENAI_API_KEY=sk-proj-...
   ANTHROPIC_API_KEY=sk-ant-...
   GOOGLE_API_KEY=...
   HF_TOKEN=hf_...
   ```

2. **Get API Keys**:
   - **OpenAI**: Sign up at [platform.openai.com](https://platform.openai.com)
   - **Anthropic**: Sign up at [console.anthropic.com](https://console.anthropic.com)
   - **Google**: Get API key from [Google AI Studio](https://makersuite.google.com/app/apikey)
   - **Hugging Face**: Get token from [huggingface.co/settings/tokens](https://huggingface.co/settings/tokens)

## Usage

1. **Place your audio file** in the project root (e.g., `denver_extract.mp3`)

2. **Open the Jupyter notebook**
   ```bash
   jupyter notebook app.ipynb
   ```

3. **Run the cells in order**:
   - Cell 1: Imports
   - Cell 2: Load API keys from `.env`
   - Cell 3: Set constants (model names, audio filename)
   - Cell 4: Authenticate with services
   - Cell 5: Detect available device (MPS/CUDA/CPU)
   - Cell 6: Transcribe audio using Whisper
   - Cell 7: Prepare prompts for meeting minutes generation
   - Cell 8-9: Generate minutes using Phi-4 (local model)
   - Cell 10-13: Generate minutes using various cloud-based models (GPT, Claude, Gemini)

4. **View results**: Each model's output will be displayed in markdown format in the notebook

## Project Structure

```
meeting-minutes-ai/
├── app.ipynb              # Main Jupyter notebook
├── README.md              # This file
├── .env                   # API keys (not in git)
├── .venv/                 # Virtual environment
└── denver_extract.mp3     # Example audio file
```

## Models Used

### Speech-to-Text
- **Whisper Medium English** (`openai/whisper-medium.en`): Transcribes audio to text

### Text Generation
- **Phi-4-mini-instruct**: Microsoft's open-source model (runs locally)
- **GPT-4o-mini**: OpenAI's efficient model
- **GPT-5.1**: OpenAI's latest model
- **Claude Opus 4.5**: Anthropic's advanced model
- **Gemini 3 Pro**: Google's preview model

## Notes

- The first run will download model weights (Whisper ~1.5GB, Phi-4 ~8GB), which may take time
- GPU acceleration (MPS/CUDA) significantly speeds up inference
- For best results, use cloud-based models (GPT, Claude, Gemini) as they tend to produce more reliable meeting minutes
- The local Phi-4 model may occasionally generate unrelated content; adjust `temperature` and `max_new_tokens` if needed

## Troubleshooting

### `ffmpeg was not found`
Install ffmpeg using your system's package manager:
```bash
brew install ffmpeg  # macOS
```

### `accelerate` not found
Install accelerate in your virtual environment:
```bash
pip install accelerate
```

### Model outputs license text or code
This can happen with local models. Try:
- Reducing `max_new_tokens`
- Lowering `temperature` (e.g., 0.3)
- Using cloud-based models instead

### Network/DNS errors
Ensure you have internet connectivity and can reach:
- `huggingface.co` (for model downloads)
- API endpoints for OpenAI, Anthropic, and Google

## License

This project is open source. Please check the licenses of the models you use:
- Whisper: MIT License
- Phi-4: MIT License
- OpenAI models: See OpenAI's terms of service
- Anthropic models: See Anthropic's terms of service
- Google models: See Google's terms of service
