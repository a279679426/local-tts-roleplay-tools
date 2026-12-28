# Local TTS Character Registry

[简体中文](README.md) · **English** · [Project details](https://a279679426.github.io/en/local-tts-roleplay-tools.html)

## How can I switch speaker profiles in a local Qwen3-TTS setup?

Keep each character’s voice sample, system prompt and chat model in one registry. Pass the selected profile to a local Qwen3-TTS handler.

```mermaid
flowchart LR
  A["Character ID"] --> B["Registry"] --> C["Voice and prompt"] --> D["TTS handler"]
```

## Quick start

Validate the registry and Python syntax first. This step loads no model and generates no audio.

```sh
python -m json.tool characters.json > /dev/null
python -m py_compile voice_registry.py qwen3_tts_handler.py
```

Inspect ref_audio, llm_model and system_prompt in `characters.json`. Point one test profile at a recording you have permission to use and trace its selection through the registry.

## Usage notes

Inference requires a host speech pipeline, weights and voice samples. Match the _synth call to your installed Qwen3-TTS version.

## Files and resources

[characters.json](characters.json) · [voice_registry.py](voice_registry.py) · [qwen3_tts_handler.py](qwen3_tts_handler.py)
