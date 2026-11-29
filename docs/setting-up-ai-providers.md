[← Prev: AI workflow & presets](ki-workflow.md) | [Home](../README.md) | [Next: Macros from a description →](makro-generator.md)

# Setting up AI providers

You can work with a local model on your own computer or with a cloud provider. Local means free, private and offline, but noticeably weaker at FreeCAD code. Cloud models know the FreeCAD API much better, but cost money and your requests leave the machine. Both can be set up side by side and switched at any time.

## Supported providers

| Local | Cloud |
|-------|-------|
| Ollama | Anthropic (Claude), OpenAI (ChatGPT), GitHub Copilot, Google Gemini, DeepSeek, Groq, Mistral, OpenRouter, Together AI, Hugging Face, xAI (Grok), Fireworks AI, Moonshot, Qwen (Alibaba), Cohere, SambaNova, MiniMax, Llama API |

Each provider comes with a list of suggested models. 🔄 in ⚙ Settings fetches the current model list directly from the provider.

## Ollama (local)

Ollama needs no account and no API key.

```bash
# 1. Install Ollama (Linux; other systems: https://ollama.com)
curl -fsSL https://ollama.com/install.sh | sh

# 2. Download a model. This one works best for FreeCAD code:
ollama pull qwen2.5-coder:7b

# 3. Start the service if it is not running already (listens on http://localhost:11434)
ollama serve
```

In the editor: ⚙ Settings → AI source **Ollama** → 🔄 reload models → pick the model. 🔌 checks whether Ollama answers.

If no code model is installed, the editor shows a hint suggesting `qwen2.5-coder`. Other models such as `llama3.1:8b` or `codellama` work too. The [Ollama field report](OLLAMA_ERFAHRUNGEN.md) compares them.

Two things to know before you start: Ollama only uses a context window of 2,048 tokens unless told otherwise. The editor sends 8,192 by default, adjustable under **Context** in ⚙ Settings. And FC12 and FC13 are switched off for Ollama, because local models fail at them reliably.

## Cloud providers

1. Create an API key in your account with the provider.
2. In ⚙ Settings choose the provider under AI source.
3. Paste the key into its field. It is saved as soon as you leave the field.
4. 🔄 loads the model list, 🔌 checks that a key is stored.

The welcome dialog does the same on first start.

### Keeping keys in a file

Instead of the key you can enter `file:/path/to/keyfile`. The editor then reads the key from that file each time it is needed. This keeps the key out of FreeCAD's settings and makes rotating keys easier.

## Security

FreeCAD's settings have no encryption, so keys stored there are saved in plain text. Use keys with a spending limit or restricted rights wherever the provider offers them, and don't use keys with full access to a production account. The `file:` option above helps if you want to control where the key is stored.

---

[← Prev: AI workflow & presets](ki-workflow.md) | [Home](../README.md) | [Next: Macros from a description →](makro-generator.md)
