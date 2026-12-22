# StudentPulse AI

StudentPulse helps students choose a career goal, assess their skills, and plan what to practice next.

## Run the demo

1. Install [Python](https://www.python.org/downloads/) 3.11 or later. Python 3.12 is recommended. The ZIP includes the built frontend. You only need Node.js to edit or rebuild it.
2. Extract the ZIP. Open a terminal in the **studentpulse** folder containing `start.py`. If you are in its parent folder, run `cd studentpulse`.
3. Connect to the internet for the first setup and run the command for your system.

   | System | Command |
   | --- | --- |
   | Windows with Python 3.12 | `py -3.12 start.py` |
   | macOS or Linux | `python3 start.py` |

4. The launcher creates `backend/.venv` and installs Python dependencies automatically. Keep the terminal open. Once the server starts, open [StudentPulse](http://127.0.0.1:3000). If port 3000 is busy, add `--port 3001` to the command and open [port 3001](http://127.0.0.1:3001).
5. Press **Ctrl+C** in the terminal to stop the server. Run the same command to start it again.

For a sample student or mentor login, see [DEMO.md](DEMO.md).

**Demo data is temporary.** Stopping the server clears accounts, scores, and chat history. Refreshing the browser preserves them. Use sample details for local testing. To keep your data between sessions, configure MongoDB before creating an account.

The examples below use `python`. Substitute `py -3.12` on Windows or `python3` on macOS and Linux as needed. Stop the current server before changing startup options.

## Try the student workflow

1. Select **Get Started → Student → Create Account** and register a test account.
2. On the **Dashboard**, select a career goal such as **Software Developer**, then select **Save goal**.
3. Open **Skills Assessment**, take a quiz, and select **Submit assessment**. Review your score, suggested topics, and practice task.
4. Open **Career Readiness** to see skill targets, gaps, projects, and your score breakdown.
5. Ask **AI Career Coach** “Which skills should I improve?” With an AI model enabled, try “Explain Python loops with an example” followed by “Use the same example in a library app.”

## Choose a career coach

### Built-in guide

The basic demo requires no API key or large model download. If no provider or local model is configured, the guide recognizes common English and Hinglish questions and uses saved results to suggest skills to practice, seven-day plans, projects, and interview questions. Open-ended follow-ups require one of the options below.

### Google Gemini

```sh
python start.py --gemini
```

Paste your [Google AI Studio API key](https://aistudio.google.com/apikey) into the hidden terminal prompt and press Enter. The key stays invisible as you type. The launcher saves it in `backend/.env`. Run `python start.py` on subsequent launches or repeat the setup command to replace the key. Gemini requires no local model. With MongoDB configured, use `python start.py --gemini --mongo` initially and `python start.py --mongo` thereafter.

After a quiz, check that **AI Career Coach** shows Google Gemini. Ask “Based on my current score, what should I improve?” Then ask “Give me a practice task for that skill.”

Keep keys out of frontend code, screenshots, chats, public repositories, and shared archives. Rotate any exposed Gemini key in Google AI Studio.

The server reads `GEMINI_API_KEY` and optionally `GEMINI_MODEL` from its environment or `backend/.env`. The default is `gemini-3.5-flash-lite`. Gemini takes priority over OpenAI and the local model. Google receives the question, up to five recent exchanges, the role, the readiness breakdown and skill results. The app leaves out account details, contact fields and documents. Gemini usage may incur charges and is subject to provider limits. If the API is unavailable, the app displays a labelled local guide response. It does not forward Gemini requests to another cloud provider.

### Local AI with Qwen

```sh
python start.py --ai
```

On the first run, the launcher installs additional packages, downloads the 1.12 GB [Qwen2.5 1.5B Instruct](https://huggingface.co/Qwen/Qwen2.5-1.5B-Instruct-GGUF) CPU model, and verifies it. The model is separate from the ZIP. You need internet access for setup and a compatible 64-bit CPU package. No OpenAI key is required. The project reports testing on Linux x86-64 with Python 3.12. If installation fails, use `python start.py` for the built-in guide.

### OpenAI

Leave the Gemini key blank, set `OPENAI_API_KEY` in `backend/.env`, and restart the app. Optionally set `OPENAI_MODEL`. The default is `gpt-4.1-mini`. OpenAI takes priority over a local model and may incur charges. Keep your key on the server.

OpenAI mode sends the question, up to five recent exchanges, the goal, the calculated readiness breakdown and skill results to OpenAI. The app does not add contact details or uploaded files to the prompt. Local Qwen runs on the app server and uses up to two recent exchanges. Score lookups and quick actions can use the local guide directly. The chat identifies the source of each answer. If inference fails or the local model is busy, the guide offers a limited response. AI suggestions may be inaccurate. Check important advice and avoid sharing personal information in chat.

Each student has a separate conversation per goal with the last 12 exchanges. The trash button deletes that conversation. Mentor conversations remain separate.

## Save data permanently with MongoDB

1. Start a local MongoDB server or set up a MongoDB Atlas database.
2. Edit `backend/.env`. If it does not exist, copy `backend/.env.example` to `backend/.env`. Preserve any existing API keys.
3. Set `MONGODB_URI` (for example, `mongodb://127.0.0.1:27017` for a local server), the database name, and a private random `SECRET_KEY`. Keep this file private.
4. Run `python start.py --mongo` each time you want persistent storage. To install local AI as well, run `python start.py --ai --mongo`. Existing StudentPulse databases require no migration script.
5. To create an administrator for mentor approvals, activate the backend environment as described below and run `python create_admin.py` from `backend`. This requires persistent MongoDB storage.

## Scoring

There are 16 goals with four skills each. Each skill has four questions, graded on the server. The most recent attempt counts. Shared skills carry across roles. Changing your goal retains previous results and recalculates readiness for the new weights.

| Component | Maximum points |
| --- | ---: |
| Role-weighted assessments | 70 |
| CGPA out of 10 | 10 |
| Attendance out of 100 | 5 |
| Projects, up to 3 | 10 |
| Certificates, up to 2 | 5 |

Each quiz contributes `70 × (skill weight / 100) × (quiz score / 100)` points. A score below 75% creates an improvement item. The largest weighted shortfall comes first. Unattempted skills earn no points and stay unassessed. Readiness is a learning indicator. It cannot predict placement. Accounts with no selected goal retain their previous general scoring until they select a role.

## Development

The source is in `backend/app` and `frontend/src`. Role definitions are in `backend/app/services/careers.py`. Question banks and practice tasks are in `questions.py`.

For backend development, configure MongoDB and run the launcher once. From `studentpulse`, run `cd backend`. Activate the environment with `.\.venv\Scripts\Activate.ps1` in Windows PowerShell or `source .venv/bin/activate` on macOS or Linux. Then run the tests and start Flask.

```sh
python -m pytest -q
python run.py
```

In another terminal, from `frontend` with Node.js 22 or newer installed, run the following. Vite proxies the API to the Flask server on port 5000.

```sh
npm ci
npm run dev
```

After frontend changes run `npm run build` in `frontend` to refresh the packaged app. The demo launcher serves `frontend/dist`. To start an already installed copy without the launcher, run `python serve.py --demo` from `backend` in the activated environment.
