# Voice Assistant Exercises with OpenAI APIs

This Jupyter notebook contains three hands-on exercises demonstrating how to build voice-enabled AI applications using OpenAI's Whisper, GPT-4, and Text-to-Speech (TTS) APIs.

## Overview

Learn to create interactive voice assistants by combining speech recognition, natural language processing, and audio generation. Each exercise builds upon the previous one, progressively adding more functionality.

## Prerequisites

- Python 3.9 or higher
- OpenAI API key (set as environment variable `OPENAI_API_KEY`)
- Audio input file (`nationalite1.mp3` or your own)

## Dependencies

The notebook automatically installs required packages:
- `openai` - OpenAI API client
- `sounddevice` - Audio playback
- `soundfile` - Audio file handling

## Exercises

### Exercise 1: Whisper + GPT-4 Pipeline

Build a simple voice question-answering system that:
1. Records or loads a voice message with a question
2. Transcribes the audio using Whisper STT (Speech-to-Text)
3. Sends the transcribed text to GPT-4 for processing
4. Converts GPT-4's response to speech using TTS
5. Saves the audio response

**Key Features:**
- Automatic dependency installation
- Simple pipeline architecture
- French language supporte

### Exercise 2: Interactive Voice-Based Assistant

Create a more sophisticated voice assistant with:
- Audio transcription via Whisper
- Conversational context maintenance
- GPT-4 response generation with conversation history
- TTS output with multiple voice options
- Automatic audio playback

**Key Features:**
- Conversation memory across interactions
- User-friendly command-line interface
- Configurable audio input
- Multiple voice options (alloy, echo, fable, onyx, nova, shimmer)

### Exercise 3: Audio Processing Pipeline

Build an advanced audio processing workflow:
1. Transcribe audio input
2. Summarize the transcription using GPT-4
3. Translate the summary to another language
4. Convert the translated summary to speech
5. Save the final audio output

**Key Features:**
- Multi-step NLP pipeline
- Language translation capabilities
- Customizable target language
- Complete audio transformation workflow.

## Usage

### Setting Up

```bash
# Set your OpenAI API key
export OPENAI_API_KEY="your-api-key-here"

# Launch Jupyter Notebook
jupyter notebook Exercices_copy.ipynb
```

### Running the Exercises

1. Open the notebook in Jupyter
2. Run each cell sequentially
3. Make sure you have an audio file (default: `nationalite1.mp3`) in the same directory
4. Follow the prompts and observe the output

### Example Workflow (Exercise 3)

```python
results = process_audio("your_audio.mp3", "Spanish")
print(results["original"])      # Original transcription
print(results["summary"])       # Summarized text
print(results["translation"])   # Translated summary
print(results["audio"])         # Output audio file path
```

## Files Generated

- `response.mp3` - Audio response from Exercise 1 and 2
- `final_[language].mp3` - Translated audio from Exercise 3

## API Models Used

- **Whisper-1**: Speech recognition and transcription
- **GPT-4**: Natural language understanding and generation
- **TTS-1**: Text-to-speech synthesis

## Notes

- The notebook includes deprecation warnings for the `stream_to_file()` method, which can be ignored or updated to use `.with_streaming_response.method()`
- Ensure your audio files are in a supported format (MP3, WAV, etc.)
- The conversation history in Exercise 2 persists within a single execution
- GPU acceleration is not required but can improve performance

## Troubleshooting

**Audio playback issues:**
- If automatic playback fails, audio files are still saved to disk
- Check that your system has audio output configured
- Install additional audio libraries if needed: `pip install pyaudio`

**API errors:**
- Verify your OpenAI API key is correctly set
- Check your API usage limits and billing status
- Ensure you have access to GPT-4 and Whisper models

**File not found errors:**
- Confirm your audio file is in the correct directory
- Use absolute paths if relative paths don't work
- Check file permissions

## Future Enhancements

- Add real-time audio recording
- Implement streaming responses
- Support for multiple languages simultaneously
- Add error handling and retry logic
- Create a GUI interface
- Integrate with voice activity detection

## License

This notebook is for educational purposes. Please review OpenAI's usage policies and terms of service when using their APIs.

## Additional Resources

- [OpenAI API Documentation](https://platform.openai.com/docs)
- [Whisper Documentation](https://platform.openai.com/docs/guides/speech-to-text)
- [GPT-4 Documentation](https://platform.openai.com/docs/guides/gpt)
- [TTS Documentation](https://platform.openai.com/docs/guides/text-to-speech)
