# FetchCare.ai

Streamlit pet triage assistant. Owners manage multiple pets, log symptoms (meals, poop, swelling, weight), and chat with **Pip** â€” a warm, non-diagnostic AI that helps decide whether a vet visit may be needed.

Pip does **not** diagnose or prescribe. Guidance is framed around urgency and next steps, in line with the spirit of the Veterinary Surgeons Act 1966.

## Features

- Multi-pet profiles (dog, cat, rabbit, other)
- Per-pet chat history with optional symptom photo upload
- Sidebar trackers for meals, poop, swelling, and weight
- Firestore-backed persistence (auth + messages + trackers)
- One-click **vet report** download (profile + recent logs; informational only)

## Stack

- Python + [Streamlit](https://streamlit.io)
- OpenAI (`gpt-4o`) for chat
- Firebase / Firestore for storage
- Local `.env` or Streamlit secrets for keys

## Quick start

```bash
python -m venv .venv
# Windows
.venv\Scripts\activate
pip install -r requirements.txt
```

Create a `.env` (or Streamlit secrets) with:

```env
OPENAI_API_KEY=...
# plus Firebase / Firestore credentials used by auth.py and firestore_utils.py
```

Run the app:

```bash
streamlit run app.py
```

## Repository layout

| File | Role |
|------|------|
| `app.py` | Main Streamlit UI (chat, trackers, report) |
| `auth.py` | Login / session |
| `firestore_utils.py` | Message and tracker persistence |
| `requirements.txt` | Python dependencies |
| `.devcontainer/` | Optional Codespaces / Dev Container setup |

## Disclaimer

FetchCare.ai is an informational triage helper for pet owners. It is **not** a veterinary diagnosis or treatment service. Always consult a qualified vet for clinical decisions.
