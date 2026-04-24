# Meeting Analyzer Analysis Bundle

Bu klasor, `meeting_analyzer` icindeki Whisper STT + speech analysis + AI analysis akisindan secilmis bir kopyadir.

Amac:
- Arkadasinizin ilgili pipeline dosyalarini ana projeden ayri inceleyip gelistirebilmesi
- Orijinal yol yapisini koruyarak dosyalarin baglamini kaybetmemek

Ana dosyalar:
- `meeting_analyzer/src/services/speech_analysis_service.py`
- `meeting_analyzer/module1_vad/mcvad.py`
- `meeting_analyzer/module1_vad/energy_vad.py`
- `meeting_analyzer/src/services/ai_transcription.py`
- `meeting_analyzer/src/services/ai_analysis_service.py`
- `meeting_analyzer/src/services/ai_llm_client.py`
- `meeting_analyzer/src/routers/meetings.py`

Eklenen destek dosyalari:
- `meeting_analyzer/module1_vad/*`
- `meeting_analyzer/src/services/ai_output_models.py`
- `meeting_analyzer/src/services/participant_identity.py`
- `meeting_analyzer/src/services/meeting_store.py`
- `meeting_analyzer/src/services/session_store.py`
- `meeting_analyzer/src/services/livekit_service.py`
- `meeting_analyzer/src/routers/sessions.py`
- `meeting_analyzer/src/routers/recordings.py`
- `meeting_analyzer/src/server.py`
- `meeting_analyzer/main.py`

Notlar:
- Bu paket, tam uygulamanin bire bir calisan bir kopyasi degil; odakli bir kod handoff paketidir.
- Calistirmak isterse ek bagimliliklar gerekebilir: `fastapi`, `httpx`, `numpy`, `scipy`, `pydantic`, `faster-whisper`, `ffmpeg`.
- `livekit_service.py` ve store dosyalari baglam korumak icin dahil edildi.
- `__pycache__` klasorleri varsa gormezden gelinebilir.

Onerilen calisma alani:
1. `ai_transcription.py` -> Whisper parametreleri ve hallucination filtreleri
2. `speech_analysis_service.py` + `module1_vad/` -> overlap ve VAD mantigi
3. `ai_analysis_service.py` -> transcript birlestirme, ozet ve action item akisi
4. `routers/meetings.py` -> frontend'e donen transcript/timeline/summary yapisi
