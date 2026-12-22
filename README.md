# VideoFlow

English · [Русский](README.ru.md)

Turns study material into cited notes, self-check questions and a two-voice podcast. It accepts YouTube videos, recordings from other platforms, podcasts, articles, PDFs and pasted text. You can then ask questions, and the answers cite the exact timestamp or paragraph.

![VideoFlow home page](docs/screenshots/home-light.webp)

<table>
  <tr>
    <td><img src="docs/screenshots/video-summary.webp" alt="Notes with timestamps"></td>
    <td><img src="docs/screenshots/video-quiz.webp" alt="Self-check questions"></td>
  </tr>
</table>

## How it works

```
START → load → transcript → classify ─┬─▶ reject → END        (not study material)
                                      │
                                      └─▶ start_pipeline ─┬─▶ summarize → keywords → END
                                                          └─▶ index → END

On request, a second graph:
START → script ⇄ critic → save_script → END                   (up to 2 rewrites)
```

This is a LangGraph pipeline with fixed steps and one feedback loop, script writer ⇄ critic.

- **Transcript:** platform subtitles, or Groq Whisper when there are none. Articles go through trafilatura, PDFs through pypdf.
- **Notes:** written by Gemini, streamed to the page, with links to timestamps or paragraphs.
- **Resume:** each step saves its result to PostgreSQL, so an interrupted job continues from the last finished step.
- **Questions:** ChromaDB vectors (`paraphrase-multilingual-MiniLM-L12-v2`) and BM25 with stemming, merged with Reciprocal Rank Fusion. Answers are streamed with citations.
- **Podcast:** the script and the ElevenLabs audio run only when you ask for them.
- **Safety:** optional API token and app password, hourly limits. Article links to private networks are refused, and every redirect is checked again.
- **Metrics:** time per step, time to first line and tokens are stored for each material (`GET /stats`); LangSmith tracing is optional.

**Stack:** Python, FastAPI, LangGraph, Gemini, PostgreSQL, ChromaDB, Next.js 16, React 19, Docker Compose.

## Run it

```bash
git clone https://github.com/BektassovAlisher/youtube-flow.git
cd youtube-flow
cp .env.example .env   # add your API keys
docker compose up -d --build
```

The UI is at http://localhost:3000 and the API docs at http://localhost:8000/docs. Gemini is the only key you need for notes and questions. Groq, ElevenLabs and Tavily add speech recognition, audio and recommendations.

## Tests

The tests use no network and no API keys: models, YouTube, ElevenLabs and embeddings are faked.

```bash
pip install -r backend/requirements-dev.txt
cd backend && python -m pytest
```

## Limitations

- Retrieval and citation accuracy have not been measured yet. The tests check that the code works, not how good the answers are.
- Scanned PDFs without a text layer are rejected.

The [Russian README](README.ru.md) covers every environment variable, the API and each pipeline step.
