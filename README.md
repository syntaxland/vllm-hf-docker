# vLLM Docker Setup (GPU Required)

## Overview

This project runs **vLLM** using Docker and exposes an **OpenAI-compatible API server**.

It allows serving Hugging Face models with high-performance GPU inference.

⚠️ **GPU Required**
This setup requires:

* NVIDIA GPU
* NVIDIA drivers installed
* NVIDIA Container Toolkit
* Docker installed

CPU-only systems will NOT work.

---

## Project Structure

```
vllm-hf-docker/
│
├── docker-compose.yml
├── Dockerfile
├── .env
└── README.md
```

---

## Requirements

* Ubuntu 22.04+ (recommended)
* Docker
* NVIDIA GPU with drivers
* NVIDIA Container Toolkit

Verify GPU:

```bash
nvidia-smi
```

If this command fails, GPU inference will not work.

---

## Environment Variables

Create a `.env` file:

```
HF_TOKEN=your_huggingface_token
```

This is required for downloading gated models from Hugging Face.

---

## Build & Run

```bash
docker compose up --build
```

Server will start at:

```
http://localhost:8000
```

---

## Test the API

```bash
curl http://localhost:8000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer local" \
  -d '{
    "model": "TinyLlama/TinyLlama-1.1B-Chat-v1.0",
    "messages": [{"role":"user","content":"What is special about Python?"}],
    "temperature": 0.7,
    "max_tokens": 128
  }'
```

---

## Using Python (OpenAI SDK Compatible)

```python
from openai import OpenAI

client = OpenAI(
    base_url="http://localhost:8000/v1",
    api_key="local"
)

response = client.chat.completions.create(
    model="TinyLlama/TinyLlama-1.1B-Chat-v1.0",
    messages=[{"role": "user", "content": "Explain Python in 2 sentences."}],
)

print(response.choices[0].message.content)
```

---

## Notes

* Models are cached under:

  ```
  ~/.cache/huggingface
  ```
* You can change the model inside `docker-compose.yml`.
* For production, consider reverse proxy (Nginx) and authentication.

---

## Troubleshooting

If you see CUDA or GPU errors:

* Ensure NVIDIA drivers are installed
* Ensure Docker can access GPU
* Verify with:

  ```bash
  docker run --rm --gpus all nvidia/cuda:12.4.1-base nvidia-smi
  ```

---

## License

For learning and development purposes.
