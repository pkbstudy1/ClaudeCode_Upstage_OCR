# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Receipt Expense Tracker — a lightweight web app that uploads receipt images/PDFs, OCR-parses them via Upstage Vision LLM (LangChain), and stores structured expense data in a JSON file. No database; no auth. 1-day sprint MVP.

## Repository Structure (planned)

```
receipt-tracker/
├── frontend/          # React + Vite + TailwindCSS
│   ├── src/
│   │   ├── pages/     # Dashboard.jsx, UploadPage.jsx, ExpenseDetail.jsx
│   │   ├── components/
│   │   └── api/axios.js
│   ├── package.json
│   └── vite.config.js
├── backend/           # Python FastAPI
│   ├── main.py        # App entry point, CORS, router registration
│   ├── routers/       # upload.py, expenses.py, summary.py
│   ├── services/      # ocr_service.py, storage_service.py
│   ├── data/expenses.json
│   └── requirements.txt
├── images/            # Sample receipt images for testing
├── vercel.json
└── PRD_영수증_지출관리앱.md  # Full PRD (v1.3) — authoritative spec
```

## Development Commands

### Backend

```bash
# Setup
cd backend
python -m venv venv
source venv/bin/activate   # Windows: venv\Scripts\activate
pip install -r requirements.txt

# Run dev server
uvicorn main:app --reload

# Verify: http://localhost:8000/docs (Swagger UI)
```

### Frontend

```bash
# Setup
cd frontend
npm install

# Run dev server
npm run dev   # http://localhost:5173

# Build
npm run build
```

### Test OCR endpoint manually

```bash
curl -X POST http://localhost:8000/api/upload \
  -F "file=@../images/01_emart.png"
```

Sample receipt images for testing are in `images/`.

## Architecture

**Request flow:** Browser → `POST /api/upload` → `ocr_service.parse_receipt()` → LangChain Chain → `ChatUpstage` (document-digitization-vision) → JSON → `storage_service.append_expense()` → `backend/data/expenses.json`

**LangChain pipeline** (`ocr_service.py`): image bytes → Base64 encode → `ChatUpstage` with system prompt (JSON-only output schema) → `JsonOutputParser` → structured expense dict.

**Storage** (`storage_service.py`): plain read/write on `expenses.json` (array append). UUID v4 generated server-side on save.

**Frontend data persistence**: on Vercel, the serverless container doesn't persist the filesystem between requests. MVP fix: mirror saved expenses to browser `localStorage` as a fallback.

## API Endpoints

| Method | Path | Notes |
|--------|------|-------|
| POST | `/api/upload` | `multipart/form-data`, returns parsed expense JSON |
| GET | `/api/expenses` | Query params: `from`, `to` (YYYY-MM-DD) |
| DELETE | `/api/expenses/{id}` | UUID path param |
| PUT | `/api/expenses/{id}` | Partial update via JSON body |
| GET | `/api/summary` | Query param: `month` (YYYY-MM) |

File validation: JPG/PNG/PDF only, max 10 MB. Validate both client-side and server-side.

## Environment Variables

| Variable | Where set | Purpose |
|----------|-----------|---------|
| `UPSTAGE_API_KEY` | `.env` / Vercel env | Upstage API auth |
| `VITE_API_BASE_URL` | `.env` / Vercel env | Backend base URL for frontend |
| `DATA_FILE_PATH` | Vercel env | Override `expenses.json` path (use `/tmp/expenses.json` on Vercel) |

When `VERCEL=1` is detected, backend should auto-use `/tmp/expenses.json`.

## Key Implementation Notes

**Upstage LangChain usage**: use `langchain-upstage` package with `ChatUpstage`. Before implementing, verify current API with context7: `"langchain-upstage의 ChatUpstage로 이미지를 Vision LLM에 전달하는 최신 방법을 use context7로 찾아줘"`.

**PDF handling**: `pdf2image` requires Poppler. On Vercel serverless, Poppler is unavailable — show a clear error and guide users to upload images instead.

**CORS**: FastAPI must allow the Vercel frontend origin. During local dev, `allow_origins=["*"]` is fine; restrict in production.

**Vercel routing** (`vercel.json`): all `/api/*` routes → `backend/main.py` (via `@vercel/python`); everything else → `frontend/dist/`.

## UI Design Tokens

Primary color: `indigo-600`. Background: `gray-50`. Cards: `bg-white rounded-xl border border-gray-200 shadow-sm`. Font: Pretendard → Noto Sans KR fallback.

Category badge colors: 식료품=green, 외식=orange, 교통=blue, 쇼핑=purple, 의료=red, 기타=gray.

Responsive grid for ExpenseList: `grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4`.

## Vibe Coding Principles (from PRD)

1. **Define "done" before coding** — write a 3–5 item checklist per feature before implementing.
2. **Research before implementing new tech** — use context7 to check current docs for `langchain-upstage`, `pdf2image`, Vercel Python serverless, and Vite env injection before touching those integrations.
3. **Diagnose before fixing bugs** — explain root cause and propose fix direction before writing any code.
