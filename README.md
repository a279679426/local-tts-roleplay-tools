# 本地 TTS 角色工具

**简体中文** · [English](README.en.md) · [项目详情](https://a279679426.github.io/local-tts-roleplay-tools.html)

## 本地 Qwen3-TTS 怎么按角色切换音色？

用一份角色配置管理音色样本、系统提示和对话模型，再把选中的角色传给本地 Qwen3-TTS 处理器。

```mermaid
flowchart LR
  A["角色 ID"] --> B["注册器"] --> C["音色与提示"] --> D["语音处理器"]
```

## 快速开始

先检查角色配置与 Python 语法。这一步不加载模型，也不合成音频。

```sh
python -m json.tool characters.json > /dev/null
python -m py_compile voice_registry.py qwen3_tts_handler.py
```

查看 `characters.json` 中的 ref_audio、llm_model 和 system_prompt。先为一个测试角色配置获授权的样本，再核对注册器如何选择处理器。

## 使用说明

实际推理需另配语音管线、模型权重和音频样本。根据本机 Qwen3-TTS 版本核对 _synth 方法的接口。

## 相关文件

[characters.json](characters.json) · [voice_registry.py](voice_registry.py) · [qwen3_tts_handler.py](qwen3_tts_handler.py)
