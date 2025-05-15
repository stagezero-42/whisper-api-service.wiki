This page provides detailed explanations for each field available on the Whisper API transcription interface. Understanding these options will help you get the best possible results from the service.

# Audio File
The audio file you want to transcribe or translate.

**Accepted Formats:** Common audio formats like** WAV, MP3, M4A, OGG, FLAC, AAC, Opus**. The underlying Whisper library uses FFmpeg to process audio, so most FFmpeg-supported formats should work.

**Max File Size: **Currently configured to 300 MB. Larger files may be rejected.

# Model Name
Specifies the Whisper model to use for transcription. Different models offer trade-offs between speed, accuracy, and resource usage.

### Standard Models:
**tiny, tiny.en**
**base, base.en**
**small, small.en**
**medium, medium.en**
**large **
Larger models (e.g., large) are more accurate but slower and require more memory/VRAM. Smaller models (e.g., tiny) are faster but less accurate.
.en suffixed models are optimized for English-only audio and are generally faster and more accurate for English than their multilingual counterparts.
**Default: base**
**Custom Models:** The "turbo" option (if enabled via checkbox) is an example. The system will attempt to load any model name provided if it corresponds to a valid model file accessible by the backend.
_**Models are downloaded on first use per model type and this can take some time depending on model size and internet speed.**_

# Task
Determines the operation to perform on the audio.

**transcribe:** Converts speech in the audio to text in its original language. (Default)
**translate:** Translates speech from any supported language directly into English text.

**Language**

Specify the language spoken in the audio by its ISO 639-1 code. Providing the correct language code can improve accuracy and speed. If left blank or set to None, Whisper will attempt to auto-detect the language (default behavior).

**Supported Language Codes (and English names):**

* af (Afrikaans)
* am (Amharic)
* ar (Arabic)
* as (Assamese)
* az (Azerbaijani)
* ba (Bashkir)
* be (Belarusian)
* bg (Bulgarian)
* bn (Bengali)
* bo (Tibetan)
* br (Breton)
* bs (Bosnian)
* ca (Catalan)
* cs (Czech)
* cy (Welsh)
* da (Danish)
* de (German)
* el (Greek)
* en (English)
* es (Spanish)
* et (Estonian)
* eu (Basque)
* fa (Persian)
* fi (Finnish)
* fo (Faroese)
* fr (French)
* gl (Galician)
* gu (Gujarati)
* ha (Hausa)
* haw (Hawaiian)
* he (Hebrew)
* hi (Hindi)
* hr (Croatian)
* ht (Haitian Creole)
* hu (Hungarian)
* hy (Armenian)
* id (Indonesian)
* is (Icelandic)
* it (Italian)
* ja (Japanese)
* jw (Javanese)
* ka (Georgian)
* kk (Kazakh)
* km (Khmer)
* kn (Kannada)
* ko (Korean)
* la (Latin)
* lb (Luxembourgish)
* ln (Lingala)
* lo (Lao)
* lt (Lithuanian)
* lv (Latvian)
* mg (Malagasy)
* mi (Maori)
* mk (Macedonian)
* ml (Malayalam)
* mn (Mongolian)
* mr (Marathi)
* ms (Malay)
* mt (Maltese)
* my (Myanmar)
* ne (Nepali)
* nl (Dutch)
* nn (Nynorsk)
* no (Norwegian)
* oc (Occitan)
* pa (Punjabi)
* pl (Polish)
* ps (Pashto)
* pt (Portuguese)
* ro (Romanian)
* ru (Russian)
* sa (Sanskrit)
* sd (Sindhi)
* si (Sinhala)
* sk (Slovak)
* sl (Slovenian)
* sn (Shona)
* so (Somali)
* sq (Albanian)
* sr (Serbian)
* su (Sundanese)
* sv (Swedish)
* sw (Swahili)
* ta (Tamil)
* te (Telugu)
* tg (Tajik)
* th (Thai)
* tk (Turkmen)
* tl (Tagalog)
* tr (Turkish)
* tt (Tatar)
* uk (Ukrainian)
* ur (Urdu)
* uz (Uzbek)
* vi (Vietnamese)
* yi (Yiddish)
* yo (Yoruba)
* yue (Cantonese)
* zh (Chinese)

# Preferred Output Format
Determines the structure or format of the transcription result. If "Return simplified output structure" is checked, the response will only contain the formatted_output field with the chosen format. Otherwise, it includes full transcription_details along with the formatted_output string (for TXT, SRT, VTT, TSV).

**JSON (Full details):** (Default if not simplified) Provides the complete, raw JSON output from Whisper under transcription_details. If simplified, formatted_output will contain just the transcribed text.

**Text (Plain text): **formatted_output contains the transcribed text as a single string.

**SRT (Subtitles):**
_If simplified:_ formatted_output is a JSON object like:
{"1": ["HH:MM:SS,mmm --> HH:MM:SS,mmm", "Segment text"], ...}
_If not simplified:_ formatted_output is a string in standard SRT format.
**VTT (Web Video Text Tracks):**
_If simplified:_ formatted_output is a JSON object like:
{"1": ["HH:MM:SS.mmm --> HH:MM:SS.mmm", "Segment text"], ...}
_If not simplified:_ formatted_output is a string in standard VTT format, starting with "WEBVTT".
**TSV (Tab Separated Values):** formatted_output contains a TSV string (start_ms, end_ms, text).
Return simplified output structure (Checkbox)

**If checked, the API response will be simplified:**

For Text (Plain Text), TSV, or JSON (Full details) preferences: The API will return {"formatted_output": "your_transcribed_text_or_tsv_string"}.
For SRT (Subtitles) or VTT (Web Video Text Tracks) preferences: The API will return a structured JSON object under formatted_output.
**If unchecked (Default):** The API returns a richer JSON object.

# Initial Prompt
Provide a text prompt to guide the model's transcription style, vocabulary, or to correct common misrecognitions.

**Purpose:** Can help improve accuracy for specific jargon, names, acronyms, or enforce a certain output style.
**Example:** "The patient reported symptoms of dyspnea. Dr. Evelyn Reed was the attending physician."
# Temperature
Controls the randomness of the output. Range: 0.0 to 1.0.

0.0: (Default) Most likely (deterministic) output using greedy decoding.
>0.0: Introduces randomness. Higher values can make output more diverse but potentially less accurate.
# Best Of
Number of candidate sequences to generate when sampling with temperature (if temperature > 0). The model picks the best one. If temperature is 0, this influences beam search.

Default: 5.
Effect: Higher values can improve results but increase computation time.
## Enable Word Timestamps (Checkbox)
If checked, the model will attempt to provide start and end timestamps for individual words. This will be reflected in the transcription_details.segments[n].words part of the full JSON response (i.e., when "simplified output" is not checked).

Default: Unchecked (False).
Consideration: Increases processing time and memory. Word timestamp accuracy can vary.
Verbose (server console)
Controls Whisper's logging output in the server's console (not in the API response).

**Whisper Default:** (Default) Usually shows progress bars.
**False (Suppress): **Reduces console output.
**True (Force):** May show more detailed logs.