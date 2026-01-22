---
license: apache-2.0
base_model:
- Sedona/Qwen3-1.7B-SFT
---

# Qwen3-1.7B-Wordle-RL

<!-- Provide a quick summary of what the model is/does. -->

A RL fine-tune of `Sedona/Qwen3-1.7B-Wordle-SFT`.

## How to Upload Privately to Hugging Face

### 1. Install the Hugging Face CLI

Install `huggingface-hub` using uv:

```bash
uv tool install huggingface-hub
```

This installs the `hf` command globally.

### 2. Get an Access Token

1. Go to [huggingface.co/settings/tokens](https://huggingface.co/settings/tokens)
2. Click "Create new token"
3. Select "Write" permissions (required for uploading)
4. Copy the token

### 3. Login

```bash
hf auth login
```

Paste your token when prompted.

Verify you're logged in:

```bash
hf auth whoami
```

### 4. Create a Private Repository

```bash
hf repo create YOUR_MODEL_NAME --private
```

### 5. Upload Your Model

```bash
hf upload YOUR_USERNAME/YOUR_MODEL_NAME . --repo-type model
```

This uploads all files in the current directory to your private Hugging Face repo.