## AI Provider Groq

Use Groq-hosted models in Backdrop for chat or convert recorded speech to text with Whisper. Compatible chat models can also accept images or call tools.

## Set up Backdrop

1. Install and enable this module with AI and Key. [Backdrop module installation guide](https://backdropcms.org/user-guide/modules)
2. Create a Groq API key and store it as an Authentication key in Backdrop. [Groq API keys](https://console.groq.com/keys) Manage Backdrop keys at `admin/config/system/keys`.
3. Open **Configuration → AI → Settings → Providers** (`admin/config/ai/settings`). Select the Groq key and save.
4. Choose a provider and model for the relevant operation in **Default Models** (`admin/config/ai/settings/defaults`), or select the model in the module that uses it.

## Use and troubleshoot

Use a compatible chat model for a short prompt, or select a Whisper model and upload a short recording in a feature that supports speech-to-text. The adapter supports audio transcription and audio-to-text translation when the chosen model supports the task.

Chat uses the OpenAI-compatible Groq API and supports streaming and model-dependent JSON responses. The catalog is fetched from `/models`. If lookup fails, the adapter uses a built-in fallback list that can contain models Groq has retired. Groq's catalog lacks operation flags, so the adapter uses model-name patterns for vision, tool calling, thinking, and transcription. Review assignments in **Model Capabilities** at `admin/config/ai/settings/capabilities/groq` if a compatible model is missing.

If requests return an authentication or rate-limit error, check the selected key and your Groq account limits. If audio translation fails while transcription works, verify that the selected Whisper model supports translation. Text-to-speech, images, embeddings, and moderation are unavailable through this adapter.
