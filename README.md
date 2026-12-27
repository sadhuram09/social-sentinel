<div align="center">

# SocialSentinel

### A cyberbullying detection and mental-health-impact visualisation system

Paste a message. See what kind of attack it is, which words gave it away, and how serious it looks.

[![Live demo](https://img.shields.io/badge/Live_demo-Vercel-000000?logo=vercel&logoColor=white)](https://social-sentinel-omega.vercel.app)
[![API](https://img.shields.io/badge/API-Render-4351E8?logo=render&logoColor=white)](https://social-sentinel-api.onrender.com/health)
[![Python](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white)](backend/.python-version)
[![Flask](https://img.shields.io/badge/Flask-3.0-000000?logo=flask&logoColor=white)](backend/requirements.txt)
[![React](https://img.shields.io/badge/React-19-149ECA?logo=react&logoColor=white)](frontend/package.json)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-1.5-F7931E?logo=scikitlearn&logoColor=white)](backend/ml/train_bullying.py)

**[Live demo](https://social-sentinel-omega.vercel.app)** ·
[Results](#results) ·
[Architecture](#system-architecture) ·
[Run it locally](#run-it-locally) ·
[API](#api) ·
[Limitations](#limitations)

<img src="docs/images/overview.jpg" alt="SocialSentinel overview page showing 85.0% accuracy, 45,308 messages, 0.975 ROC-AUC and 6 categories" width="860">

</div>

> **First visit?** The API runs on a free server that sleeps when idle. The first analysis can take a minute or two while it wakes up.

## Why this project

People are attacked online for their age, gender, religion or ethnicity. There are far too many messages for human moderators to read, and simple bad-word filters cannot say *what kind* of attack a message is.

SocialSentinel sorts a message into one of **six categories** and shows the exact words behind the decision, so a person can check the result instead of trusting it blindly.

| Category | What it means |
|---|---|
| Age | Bullying linked to age, mostly school bullying in this dataset |
| Ethnicity | Attacks on race or ethnic origin |
| Gender | Sexist or gender-based attacks |
| Religion | Attacks on a religion or its followers |
| Other | Bullying that fits none of the types above |
| Not cyberbullying | A normal message |

## Features

- **Six-way classification** with a trained TF-IDF and Logistic Regression model.
- **Word-level explanation.** Each bar is the word's real contribution to the score (weight × TF-IDF value), not an estimate.
- **Line-by-line scoring** when you paste a conversation.
- **Distress signal and risk level**, from a simple keyword rule and a formula [explained below](#how-a-message-is-scored).
- **Live feed** over WebSocket, scoring sample messages with the real model.
- **Three visualisation pages:** 3D network, 3D globe and echo chamber. These use sample data and are labelled that way in the app.

<div align="center">
<img src="docs/images/analyze.jpg" alt="Analyze page: a message classified as Age with 100% bullying score, 87% distress signal and HIGH risk, with the words that caused it" width="620">
</div>

## Results

Measured on **9,062 tweets the model never saw** during training. The run is seeded and can be repeated with one command.

| Accuracy | Weighted F1 | Macro ROC-AUC | Always guessing the largest class |
|:---:|:---:|:---:|:---:|
| **85.0%** | **0.851** | **0.975** | 17.6% |

| Category | Precision | Recall | F1 | Test tweets |
|---|:---:|:---:|:---:|:---:|
| Ethnicity | 0.98 | 0.98 | 0.98 | 1,589 |
| Age | 0.96 | 0.98 | 0.97 | 1,599 |
| Religion | 0.96 | 0.95 | 0.96 | 1,599 |
| Gender | 0.91 | 0.85 | 0.88 | 1,565 |
| Not cyberbullying | 0.64 | 0.66 | 0.65 | 1,535 |
| Other | 0.59 | 0.61 | 0.60 | 1,175 |

The model is strong on the four specific types. More than half of its mistakes (725 of 1,359) are mix-ups between *Other* and *Not cyberbullying*.

## System architecture

```mermaid
flowchart TB
    subgraph Training["Training (done once)"]
        direction LR
        D["Kaggle dataset<br/>47,692 tweets"] --> C["Remove duplicates, clean text<br/>45,308 tweets"]
        C --> T["TF-IDF<br/>30,000 words and word pairs"]
        T --> L["Logistic Regression<br/>80% train, 20% test"]
        L --> M[("Saved model<br/>3 .pkl files")]
    end

    subgraph Live["Live use (every message)"]
        direction LR
        U["React web page"] -->|"POST /api/analyze"| F["Flask API"]
        F --> P["Same cleaning<br/>and TF-IDF"]
        P --> S["Model<br/>6 probabilities"]
        F --> K["Distress check<br/>14 key phrases"]
        S --> R["Risk index"]
        K --> R
        S --> O["Category, scores,<br/>top words, risk level"]
        R --> O
    end

    G["Sample messages"] --> S
    S -->|"Socket.IO"| V["Live Feed page"]
    M --> S
```

### How a message is scored

1. **Clean.** Lower-case the text and remove links, @mentions, numbers and symbols. Training and serving share one [`clean()`](backend/ml/preprocessor.py) function, so both see text in the same form.
2. **Convert.** TF-IDF turns words and word pairs into numbers. Rare, telling words count for more.
3. **Classify.** Logistic Regression gives six probabilities. The highest one is the category.
4. **Score.** `bullying score = 1 − P(not cyberbullying)`
5. **Check distress.** Count matches from a fixed list of 14 phrases: `min(1, matches / 3 + 0.2)`
6. **Combine.** `risk index = 0.55 × bullying score + 0.45 × distress signal`

| Risk index | Level |
|---|---|
| Above 0.72 | HIGH |
| Above 0.45 | MEDIUM |
| 0.45 or below | LOW |

The weights 0.55 and 0.45 were chosen by hand. They were not learned from data.

## Tech stack

| Part | Technology |
|---|---|
| Frontend | React 19, Vite, React Router, Framer Motion |
| Visualisation | Three.js, react-force-graph-3d, react-globe.gl, D3, Recharts |
| Backend | Python 3.11, Flask, Flask-SocketIO, Gunicorn |
| Machine learning | scikit-learn, NumPy, pandas |
| Hosting | Vercel (frontend), Render (backend) |

## Run it locally

You need **Python 3.11 or 3.12**, **Node.js 22** and **Git**. The trained model is already in the repo, so you do not need to train anything.

**1. Get the code**

```bash
git clone https://github.com/sadhuram09/social-sentinel.git
cd social-sentinel
```

**2. Start the backend** (first terminal, keep it open)

```bash
cd backend
python3 -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
python3 run.py                  # Windows: python run.py
```

It should print `[bullying_model] detector: trained`. The API is now at `http://localhost:5000`.

**3. Start the frontend** (second terminal, keep it open)

```bash
cd frontend
cp .env.example .env            # Windows CMD: copy .env.example .env
npm install
npm run dev
```

Open **http://localhost:5173**.

<details>
<summary><b>Something not working?</b></summary>

| Problem | Fix |
|---|---|
| The backend prints `keyword-fallback` | The model files did not load. Check that `backend/ml/artifacts/` has three `.pkl` files, and reinstall the pinned requirements |
| The 3D Network or Globe page is black | These pages need WebGL. Turn on graphics acceleration in the browser settings and restart the browser |
| The page says "Analysis unavailable" | The backend is not running, or the hosted one is still waking up |
| The live feed stays on "Connecting" | Same cause as above. Open `/health` on the backend to check it |

</details>

### Environment variables

| Variable | Where | Default | Purpose |
|---|---|---|---|
| `VITE_BACKEND_URL` | frontend | hosted Render API | Backend address. Read at build time |
| `PORT` | backend | `5000` | Port to listen on |
| `ALLOWED_ORIGINS` | backend | hosted frontend and `localhost:5173` | Comma-separated websites allowed to call the API |

## Train the model again

```bash
cd backend
source venv/bin/activate
mkdir -p ml/datasets
curl -L -o ml/datasets/cyberbullying_tweets.csv \
  https://raw.githubusercontent.com/leoAshu/cyberbullying-classification/HEAD/data/cyberbullying_tweets.csv
python3 -m ml.train_bullying
```

This takes well under a minute on a normal laptop. It prints the full results and overwrites the files in `ml/artifacts/`.

Two steps keep the test fair: duplicate tweets are removed **before** the split, and TF-IDF learns only from the training part.

## API

Base URL: `https://social-sentinel-api.onrender.com`

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/health` | Is the server up, and is the trained model loaded? |
| `POST` | `/api/analyze` | Score a message or a conversation (one message per line) |
| `POST` | `/api/analyze/single` | Score one message, shorter reply |
| `GET` | `/api/stats` | Messages scored since start, and model metrics |
| `GET` | `/api/stream/status` | Is the live feed running? |
| Socket.IO | `new_tweet` event | One scored sample message every 2 to 4 seconds |

```bash
curl -X POST https://social-sentinel-api.onrender.com/api/analyze \
  -H "Content-Type: application/json" \
  -d '{"text": "The girls who bullied me in high school were right. I feel hopeless and alone"}'
```

<details>
<summary><b>Example reply</b> (shortened)</summary>

```json
{
  "bullying_type": "age",
  "bullying_score": 1.0,
  "depression_score": 0.87,
  "causal_link": 0.94,
  "risk_level": "HIGH",
  "models_used": "LogisticRegression+TF-IDF",
  "lines_analyzed": 1,
  "attribution": [
    { "token": "school",  "weight": 3.4974 },
    { "token": "high",    "weight": 2.0516 },
    { "token": "bullied", "weight": 1.6822 }
  ]
}
```

Two field names are older than their meaning. `depression_score` is the keyword distress signal, and `causal_link` is the risk index. Neither one is a diagnosis or proof of cause.

</details>

## Screenshots

| Live Feed | Echo Chamber (sample data) |
|:---:|:---:|
| <img src="docs/images/live-feed.jpg" alt="Live Feed page with scored sample messages"> | <img src="docs/images/echo.jpg" alt="Echo Chamber page showing how a post spreads"> |
| **3D Network (sample data)** | **Globe (sample data)** |
| <img src="docs/images/network.jpg" alt="3D conversation network page"> | <img src="docs/images/globe.jpg" alt="3D globe page with sample incidents"> |

## Project structure

```text
social-sentinel/
├── backend/
│   ├── run.py                     start the server
│   ├── app/
│   │   ├── routes/                HTTP and Socket.IO endpoints
│   │   ├── models/                classifier and distress check
│   │   └── services/              risk scoring and live feed
│   └── ml/
│       ├── preprocessor.py        text cleaning, shared by training and serving
│       ├── train_bullying.py      training and evaluation
│       └── artifacts/             trained model files
├── frontend/
│   └── src/
│       ├── pages/                 Overview, Analyze, Live Feed, Network, Globe, Echo
│       ├── components/            charts and 3D views
│       └── hooks/                 live feed connection
└── docs/                          design decisions and working notes
```

The dated notes in `docs/` and `CLAUDE.md` record how the project developed. Some were written in August 2026, before the model was trained, so they describe an older version. This README describes the current one.

## Limitations

- **It makes mistakes.** On the test set about 34% of normal tweets were flagged as some type of bullying, so a human should always review the result.
- **General insults are hard.** Plain name-calling is often missed, because the model is best at attacks on age, ethnicity, gender and religion.
- **It learned the dataset's habits.** Most Age tweets mention school, so a harmless message about school can lean towards Age.
- **English only.** It was trained on English tweets.
- **One message at a time.** It does not yet detect bullying that builds up across a conversation.
- **The distress signal is a keyword rule.** It is not a trained model and not a medical assessment.

## Future scope

- Detect escalation and group attacks across a whole conversation ([design decision](docs/adr/0002-escalation-detection-architecture.md)).
- Replace the keyword distress rule with a properly trained and tested model.
- Support Indian languages and mixed Hindi-English text.
- Compare against transformer models such as BERT.
- Connect the network, globe and echo pages to real conversation data.

## Responsible use

SocialSentinel is an academic project that supports human moderators. It should not be used on its own to punish, block or diagnose anyone. The app has no database, and it does not save the messages it scores.

If you or someone you know in India is struggling, Tele-MANAS offers free mental health support on **14416**.

## Team

| Name | GitHub | Presents |
|---|---|---|
| Sadhuram Agarwal | [@sadhuram09](https://github.com/sadhuram09) | Machine learning model and backend |
| Satyam Raj | [@thesatyamraj](https://github.com/thesatyamraj) | Frontend, live feed, visualisation and hosting |
| Rudraksh | [@Rudra3-spec](https://github.com/Rudra3-spec) | Dataset, text cleaning, results and limitations |

## References

1. J. Wang, K. Fu and C.-T. Lu, "SOSNet: A Graph Convolutional Network Approach to Fine-Grained Cyberbullying Detection," *2020 IEEE International Conference on Big Data*, pp. 1699–1708. [Paper](https://people.cs.vt.edu/ctlu/Publication/2020/IEEE-BD-SOSNet-Wang.pdf) · [Dataset](https://ieee-dataport.org/open-access/fine-grained-balanced-cyberbullying-dataset)
2. F. Pedregosa et al., "Scikit-learn: Machine Learning in Python," *Journal of Machine Learning Research*, vol. 12, pp. 2825–2830, 2011. [Paper](https://jmlr.org/papers/v12/pedregosa11a.html)
