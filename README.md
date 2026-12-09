## Hi, I'm Mukesh Sarwa

I build [ReelRead](https://reelread.tech/?utm_source=github&utm_medium=profile): paste a YouTube talk, get a reusable Claude skill that captures how the speaker thinks (mental models, rules, anti-patterns), not a summary. It's live.

### Proof
- **Live product:** [reelread.tech](https://reelread.tech/?utm_source=github&utm_medium=profile). FastAPI on Railway, Postgres (Neon), Redis + ARQ workers, Cloudflare R2.
- **Six free, credited skills** from Karpathy, Hickey, Munger, Barry Zhang, Cliff Ennico and more: [free-claude-skills](https://github.com/mukeshsarwa33-droid/free-claude-skills).
- **Quality is measured, not guessed:** an auto-scorer grades every skill, and prompt changes are judged on scores. The Cliff Ennico skill is at 8/10.
- **Multi-LLM pipeline:** transcript, time-based chunks, per-chunk extraction (Groq, with Gemini fallback), then one blended `SKILL.md`.
- **A bug I caught before it cost users:** skills lived on container disk and vanished on redeploy. Fixed with R2 storage, Redis indexes, an idempotent backfill script and regression tests (PR #9).

### Stack
Python, FastAPI, Pydantic, PostgreSQL, Redis/ARQ, Docker, Railway, Vercel, yt-dlp, youtube-transcript-api, ReportLab, pytest. LLMs: Gemini, Groq, Claude.

### Open to
AI Engineer and Full-Stack roles, and freelance LLM automation. Send me the talk you'd turn into a skill.

[LinkedIn](https://www.linkedin.com/in/mukeshsarwa/) · [ReelRead](https://reelread.tech/?utm_source=github&utm_medium=profile) · [free-claude-skills](https://github.com/mukeshsarwa33-droid/free-claude-skills)
