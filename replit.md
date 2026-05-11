# ASR Pipeline

A web application for processing audio from public URLs through a multi-step AI pipeline. Submit a YouTube or any public video/audio URL and the system automatically downloads it, diarizes speakers, transcribes with Whisper, and clips into ≤22s segments for ASR dataset creation.

## Architecture

- **Frontend**: React + Vite (`artifacts/asr-pipeline/`) at `/`
- **Backend**: Express + TypeScript (`artifacts/api-server/`) at `/api`
- **Database**: PostgreSQL via Drizzle ORM
- **Processing**: Python scripts (`artifacts/api-server/scripts/`)

## Pipeline Steps

1. **Download** — `yt-dlp` extracts audio from any public URL (YouTube, etc.) as WAV
2. **Diarize** — `librosa` MFCC features + `sklearn` KMeans clustering separates speakers
3. **Transcribe** — `openai-whisper` (local, open source) transcribes each speaker segment
4. **Clip** — `pydub` + `ffmpeg` clips audio to ≤22 second segments
5. **Export** — ASR data (audio + text pairs) available per job

## Tech Stack

### Frontend
- React + Vite + TypeScript
- TanStack React Query (with 2s polling for active jobs)
- Tailwind CSS + shadcn/ui
- wouter for routing

### Backend
- Express 5 + TypeScript
- Drizzle ORM + PostgreSQL
- Python 3 scripts via child_process

### Python Dependencies
- `yt-dlp` — audio/video downloading
- `openai-whisper` — local speech recognition (base model)
- `librosa` — audio feature extraction (MFCC)
- `scikit-learn` — speaker clustering (KMeans)
- `pydub` — audio manipulation and clipping
- `soundfile`, `numpy`, `scipy` — audio I/O and math

### System Dependencies
- `ffmpeg` — audio format conversion
- `yt-dlp` (system) — video downloading

## Database Schema

- `jobs` — pipeline job tracking (id, url, title, status, currentStep, speakers, clips count, error)
- `clips` — individual ASR clips (id, jobId, speaker, start/end/duration, transcript, audioFile)

## API Endpoints

- `GET /api/healthz` — health check
- `GET /api/jobs` — list all jobs
- `POST /api/jobs` — submit URL for processing (starts pipeline async)
- `GET /api/jobs/stats` — aggregate statistics
- `GET /api/jobs/:id` — job details + status
- `DELETE /api/jobs/:id` — delete job and files
- `GET /api/jobs/:id/clips` — get ASR clips for a job

## Pages

- `/` — Dashboard: submit URLs, view job queue, pipeline stats
- `/jobs/:id` — Job detail: live step progress, speaker breakdown, clips with transcripts

## File Storage

Processed audio files stored in `/tmp/asr-jobs/<jobId>/clips/` during the session.

## Notes

- Whisper downloads the `base` model on first use (~74MB, cached automatically)
- Processing time depends on audio length: ~1-5 min per minute of audio
- Speaker count can be specified or auto-detected (1–8 speakers)
