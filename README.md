# GG Voice Studio (Qwen3-TTS Android Offline)

Aplicativo Android **100% offline** baseado no `Qwen3-TTS 0.6B` rodando nativamente na CPU do celular via **C++ (`qwen3-tts.cpp` + `ggml`)** e modelos quantizados em **GGUF (`Q4_K_M`)**, sem depender de PyTorch, Python ou servidor externo.

Baseado em [Danmoreng/qwen3-tts-android](https://github.com/Danmoreng/qwen3-tts-android) e documentado a partir da engenharia reversa de [QwenLM/Qwen3-TTS](https://github.com/QwenLM/Qwen3-TTS).

---

## Como gerar e baixar o seu próprio APK pelo celular (sem PC)

O repositório já possui o workflow `.github/workflows/android-release.yml` configurado para compilar o APK na nuvem:

1. Abra a aba **Actions** deste repositório no GitHub.
2. Selecione o workflow **Android Release**.
3. Toque em **Run workflow** (mantenha a branch `main`) e aguarde o build concluir (~5–10 min).
4. Ao finalizar, o arquivo **`qwen3-tts-android-...-arm64-v8a.apk`** estará disponível para download em **Releases** e nos **Artifacts** da execução.

---

## Arquitetura do Aplicativo

```mermaid
graph TB
    UI["Kotlin + Jetpack Compose<br/>MainActivity.kt (Studio, Voices, History, Settings)"]
    DB["Room Database + VoiceRecorder<br/>Perfis de voz e histórico .wav local"]
    JNI["Ponte JNI<br/>QwenEngine.kt ↔ qwen3_tts_jni.cpp"]
    CPP["Motor C++ (CMake / NDK arm64-v8a)<br/>qwen3-tts.cpp + ggml-cpu"]
    GGUF["Modelos GGUF (Q4_K_M)<br/>Talker 0.6B (~629 MB) + Tokenizer 12Hz (~255 MB)"]

    UI --> DB
    UI --> JNI
    JNI --> CPP
    CPP --> GGUF
```

### Componentes Principais
- **`app/src/main/java/com/qwen/tts/android/MainActivity.kt`**: interface Jetpack Compose com 4 abas (`Studio`, `Voices`, `History`, `Settings`), downloader HTTP dos arquivos GGUF e reprodução via `AudioTrack` a 24 kHz.
- **`app/src/main/java/com/qwen/tts/studio/engine/QwenEngine.kt`**: interface JNI para `libqwen3_tts_jni.so` (`nativeLoadModels`, `nativeSynthesize`, `nativeExtractSpeakerEmbedding`, ajuste de threads de CPU).
- **`app/src/main/cpp/CMakeLists.txt`**: compila o runtime `external/qwen3-tts.cpp` e o `ggml` em 5 módulos estáticos (`text_tokenizer`, `tts_transformer`, `audio_tokenizer_encoder`, `speech_tokenizer_encoder`, `audio_tokenizer_decoder`).
- **Requisitos:** Android 12+ (API 31) em arquitetura `arm64-v8a`.
