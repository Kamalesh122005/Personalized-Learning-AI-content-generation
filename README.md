<div align="center">
  <img src="static/banner.png" alt="Personalized Learning AI Content Generation Banner" width="100%" />

  # 📘 Personalized Learning AI Content Generation & Educational Analytics

  [![Python Version](https://img.shields.io/badge/python-3.10%2B-blue.svg)](https://www.python.org/)
  [![Flask Framework](https://img.shields.io/badge/framework-Flask-lightgrey.svg)](https://flask.palletsprojects.com/)
  [![Streamlit Dashboard](https://img.shields.io/badge/dashboard-Streamlit-red.svg)](https://streamlit.io/)
  [![AI Core](https://img.shields.io/badge/AI%20Core-Gemini%202.0%20Flash%20Lite-violet.svg)](https://ai.google.dev/)
  [![Transcription](https://img.shields.io/badge/audio-Faster%20Whisper-green.svg)](https://github.com/SYSTRAN/faster-whisper)
  
  ---
  
  **An advanced, end-to-end educational ecosystem combining AI-driven adaptive learning with interactive data analytics.**
  
  *Generate tailored study material, transcribe video lectures, test concepts with dynamically sized quizzes, receive personalized remediation, and analyze learning outcomes using professional statistical modeling.*
</div>

---

## 📖 Table of Contents
- [🔍 System Architecture](#-system-architecture)
- [✨ Key Features](#-key-features)
  - [Flask Adaptive Web App](#1-flask-adaptive-web-app)
  - [Streamlit Analytics Dashboard](#2-streamlit-analytics-dashboard)
- [📂 Project Structure](#-project-structure)
- [🛠️ Installation & Configuration](#%EF%B8%8F-installation--configuration)
  - [Prerequisites](#prerequisites)
  - [Setup Steps](#setup-steps)
  - [Environment Configurations](#environment-configurations)
- [🚀 Running the Applications](#-running-the-applications)
- [🔌 API Endpoint Specifications](#-api-endpoint-specifications)
- [🧮 Data Analytics & Modeling Details](#-data-analytics--modeling-details)
- [🛡️ Technologies & Libraries](#-technologies--libraries)

---

## 🔍 System Architecture

```mermaid
graph TD
    User([Student / Educator]) -->|Interacts with Web UI| FlaskApp[Flask Web Server]
    User -->|Interacts with Analytics UI| StreamlitApp[Streamlit Analytics Dashboard]
    
    %% Flask App Processing Pipeline
    subgraph Flask App Backend
        FlaskApp -->|Query Topic| RefFetcher[Wikipedia & Google Books API]
        FlaskApp -->|Submit Youtube URL| AudioTranscriber[yt-dlp & faster-whisper]
        RefFetcher -->|Contextual Data| LLMProcessor[Gemini 2.0 Flash Lite]
        AudioTranscriber -->|Transcribed Audio| LLMProcessor
        LLMProcessor -->|Generates level-tailored Notes & Quizzes| User
        FlaskApp -->|Stores results| JSONDB[(Local JSON DB: Users & Scores)]
    end
    
    %% Analytics Pipeline
    subgraph Analytics & Modeling
        StreamlitApp -->|Reads Dataset| CSVFile[(content_effectiveness_updated.csv)]
        CSVFile -->|EDA & Visualizations| StatsAnalysis[Paired t-test Stats]
        CSVFile -->|Feature Inputs| PredictiveModel[Multiple Linear Regression Model]
        StatsAnalysis -->|Descriptive Metrics| User
        PredictiveModel -->|Predicts Post-Test Score| User
    end
```

---

## ✨ Key Features

### 1. Flask Adaptive Web App
*   **Adaptive Content Generation**: Input any topic and learning level (`Beginner`, `Intermediate`, `Advanced`). The backend fetches reference sources and queries the `gemini-2.0-flash-lite` model using customized learning guidelines to generate complete lessons (summary, concepts, definitions, examples, tips, and tests).
*   **Academic Verification (Grounding)**: Automates queries to the **Wikipedia API** and **Google Books API** to retrieve authoritative academic paragraphs. These are injected into the Gemini context window to minimize hallucination.
*   **Multimodal Audio Study Guides**: Users can input YouTube video links. The system resolves direct streams using `yt-dlp`, extracts audio, transcribes it locally using **Faster Whisper (int8 quantization for speed)**, and structures study notes across three distinct learning difficulties in parallel.
*   **Dynamic Interactive Quiz Engine**: Generates tests directly mapping to notes contents:
    *   **Beginner**: 5 questions (tests fundamental concepts).
    *   **Intermediate**: 7 questions (mixes fundamentals and reasoning).
    *   **Advanced**: 10 questions (includes analysis-level checks).
*   **Remediation Loop**: When a student scores $\le 50\%$, the backend identifies incorrect answers, constructs a targeted explanation of the weak points, generates a localized study note, and triggers a fresh quiz ensuring **no repeat questions**.

### 2. Streamlit Analytics Dashboard
*   **Exploratory Data Analysis (EDA)**: Real-time insights, metrics, and distribution charts of scores (pre/post-tests), learning modes, and note usage.
*   **Descriptive statistics**: Auto-calculates sample averages, standard deviations, and score gains.
*   **Inferential Statistics (Paired t-Test)**: Evaluates pre-test vs. post-test performance to prove statistical significance ($p < 0.05$). Calculates **Cohen's $d$ Effect Size** to evaluate practical instructional utility.
*   **Predictive ML Model**: Multiple Linear Regression predicting student `post_test_score` based on `pre_test_score`, `session_time`, and `used_notes` with real-time test split sliding scaling, intercepts, feature coefficients, and actual vs. predicted scatter trend plots.

---

## 📂 Project Structure

```text
├── app.py                             # Flask application (Backend APIs & page routes)
├── data-analytics.py                  # Streamlit analytics dashboard
├── content_effectiveness_updated.csv  # Students learning performance dataset
├── requirements.txt                   # Complete Python dependencies list
├── .gitignore                         # Configured Git ignore list
├── templates/                         # HTML structure templates
│   ├── dashboard.html                 # Main dashboard showing previous quiz records
│   ├── index.html                     # Core landing portal
│   ├── login.html                     # Authentication login view
│   ├── quiz.html                      # Interactive testing form
│   ├── quiz_history.html              # Historical records list
│   ├── register.html                  # Authentication registration view
│   ├── topic.html                     # Topic note generator dashboard
│   └── youtube.html                   # YouTube audio notes processor panel
└── static/                            # CSS styles and JavaScript controller files
    ├── banner.png                     # Generated branding banner
    ├── style.css                      # Master application stylesheets
    ├── quiz.js                        # Form handling, grading, and remediation
    ├── script.js                      # Core dashboard scripts
    ├── topic.js                       # Topic API calls and note rendering
    └── youtube.js                     # Video submission and notes interface
```

---

## 🛠️ Installation & Configuration

### Prerequisites
1. **Python 3.10+** (Required).
2. **FFmpeg** (Required for processing Whisper audio):
   *   *macOS*: `brew install ffmpeg`
   *   *Linux (Ubuntu/Debian)*: `sudo apt update && sudo apt install ffmpeg`
   *   *Windows*: Install via chocolatey `choco install ffmpeg` or download from [ffmpeg.org](https://ffmpeg.org).
3. **Node.js** (Required by `yt-dlp` for extracting JavaScript players).

### Setup Steps
```bash
# 1. Clone the repository
git clone https://github.com/Kamalesh122005/Personalized-Learning-AI-content-generation.git
cd Personalized-Learning-AI-content-generation

# 2. Create and activate virtual environment
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate

# 3. Upgrade pip and install requirements
pip install --upgrade pip
pip install -r requirements.txt
```

### Environment Configurations
Create a `.env` file in the root directory:
```env
# Essential configuration
GEMINI_API_KEY=AIzaSy...              # Google Gemini API key
SECRET_KEY=supersecretkey              # Flask session secret key

# Transcription Customization (Optional)
WHISPER_MODEL=tiny                     # options: tiny, base, small, medium, large
FAST_TRANSCRIBE_SECONDS=120            # Clip transcription length limits (seconds)
```

---

## 🚀 Running the Applications

### 💻 Launch Flask Web Server
```bash
python app.py
```
Open [http://127.0.0.1:5000](http://127.0.0.1:5000) in your web browser. Register an account, log in, search for a learning topic, or transcribe a lecture video to start studying.

### 📊 Launch Streamlit Analytics Dashboard
```bash
streamlit run data-analytics.py
```
This boots up the local analytics server on [http://localhost:8501](http://localhost:8501), providing interactive access to dataset statistics, EDA visualizations, statistical validation, and predictive models.

---

## 🔌 API Endpoint Specifications

The Flask app exposes standard endpoints structured using Pydantic validation schemas:

| Endpoint | Method | Payload (JSON) | Output (JSON) | Description |
| :--- | :--- | :--- | :--- | :--- |
| `/api/topic` | `POST` | `{"topic": str, "level": str}` | `LearningModule` (JSON) | Generates tailored summaries, definitions, concepts, and quizzes. |
| `/api/youtube` | `POST` | `{"url": str}` | `{transcript: str, notes_beginner: ..., notes_intermediate: ..., notes_advanced: ...}` | Downloads audio, transcribes it, and structures study notes across three levels in parallel. |
| `/api/youtube_transcript` | `POST` | `{"url": str}` | `{"transcript": str, "elapsed_seconds": float}` | Transcribes audio and returns raw text without generating study notes. |
| `/api/youtube_notes` | `POST` | `{"transcript": str}` | Three-level notes mapping | Generates notes and quizzes directly from pre-loaded transcripts. |
| `/submit_quiz` | `POST` | `{"answers": list}` | `{score: int, total: int, percentage: float, needs_remediation: bool, focused_learning: LearningModule}` | Grades quiz, updates logs, and triggers a remediation pathway if the score is $\le 50\%$. |

---

## 🧮 Data Analytics & Modeling Details

### Paired t-Test Formulation
To test if study notes lead to a statistically significant improvement:
*   **Null Hypothesis ($H_0$)**: $\mu_{\text{post}} - \mu_{\text{pre}} = 0$ (No change in score).
*   **Alternative Hypothesis ($H_1$)**: $\mu_{\text{post}} - \mu_{\text{pre}} > 0$ (Scores improved after reading notes).
*   **Calculations**: The page calculates $t$-statistic, $p$-value, 95% Confidence Intervals, and **Cohen's $d$** (defined as $\frac{\mu_{\text{diff}}}{\sigma_{\text{diff}}}$) to classify the size of the educational effect.

### Multiple Linear Regression Model
Fits the model:
$$\text{Post-test Score} = \beta_0 + \beta_1(\text{Pre-test Score}) + \beta_2(\text{Session Time}) + \beta_3(\text{Used Notes}) + \epsilon$$

Calculates metrics:
*   **Mean Squared Error (MSE)**: The average squared difference between estimated values and actual values.
*   **$R^2$ Score**: Proportion of variance in post-test scores predictable from the inputs.

---

## 🛡️ Technologies & Libraries

*   **Core Backend**: Flask, Pydantic, Python-Dotenv, Werkzeug
*   **AI Integration**: Google GenAI SDK (`gemini-2.0-flash-lite`), Faster-Whisper, yt-dlp
*   **References**: Wikipedia API, Google Books API
*   **Analytics**: Streamlit, Pandas, NumPy, Scikit-Learn, SciPy, Plotly Express
*   **Design Framework**: Vanilla CSS Grid & Flexbox, HTML5 Canvas & SVG elements
