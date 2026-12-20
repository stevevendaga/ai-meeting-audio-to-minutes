# AI meeting minutes with Whisper and Llama

Compare Whisper and hosted transcription, then use a quantized Llama model to draft action items from the Whisper transcript.

[Read the notebook](main.ipynb)

## Try it

Record a short meeting with one named owner and a deadline. Check the draft against the recording before sharing it.

## Setup

Copy `.env.example` to `.env` and fill in OPENAI_API_KEY, HF_TOKEN. Keep this file local.

Install FFmpeg, use a CUDA GPU with bitsandbytes support and request access to Llama 3.2 3B Instruct. Supply a consented English recording as `meeting.mp3`. The comparison cell uploads it to OpenAI.

Use an activated Python 3.11 virtual environment in the repository root. Run the cells in order.

```sh
python -m pip install -r requirements.txt
python -m jupyterlab main.ipynb
```

OpenAI requests may incur charges. Use non-sensitive inputs and check model access before running.
