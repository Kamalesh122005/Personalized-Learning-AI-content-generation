# 📘 Personalized Learning AI Content Generation & Educational Analytics

A state-of-the-art personalized educational platform featuring **AI-driven content generation**, **automated transcription**, and an **educational data analytics dashboard**. 

This repository houses two integrated systems:
1. **Adaptive Flask Learning App**: Generates tailored notes, quizzes, and remediation paths using Gemini 2.0 Flash Lite, YouTube audio transcriptions (Whisper), and academic references (Wikipedia & Google Books).
2. **Streamlit Analytics Dashboard**: Analyzes student learning effectiveness using statistical tests (Paired $t$-test) and predictive modeling (Multiple Linear Regression) on pre- and post-test scores.

---

## 🚀 System Architecture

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

## ✨ Features

### 1. 🎓 Personalized Learning Platform (Flask)
*   **AI-Generated Lessons**: Input any topic and learning level (`Beginner`, `Intermediate`, `Advanced`) to generate structured lessons with summary, key concepts, definitions, examples, and learning tips.
*   **Video-to-Study Guide**: Submits any YouTube video URL, downloads & transcribes the audio using **Faster Whisper**, and generates comprehensive study guides.
*   **Adaptive Quizzing**: Dynamically structures quizzes of varying lengths based on the level (5 questions for Beginner, 7 for Intermediate, 10 for Advanced).
*   **Targeted Remediation**: Scans score outputs. If a learner scores $\le 50\%$, the system automatically identifies weak concepts and triggers focused remediation, providing a custom lesson and a fresh quiz excluding prior questions.
*   **Academic Verification**: Enriches Gemini prompts by fetching real-time verification articles from the **Wikipedia API** and references from the **Google Books API**.

### 2. 📊 Educational Analytics Dashboard (Streamlit)
*   **Exploratory Data Analysis (EDA)**: Interactive breakdown of study sessions, notes distribution, and score gains.
*   **Paired t-Test Stats**: Evaluates pre-test vs. post-test performance to prove statistical significance ($p < 0.05$) of AI learning content.
*   **Predictive ML Model**: Trains a Multiple Linear Regression model (`scikit-learn`) using features (`pre_test_score`, `session_time`, `used_notes`) to predict the expected `post_test_score`. Includes interactive test split ratios and evaluation metrics ($R^2$ score and Mean Squared Error).

---

## 📂 Project Directory Structure

```text
├── app.py                             # Main Flask server application
├── data-analytics.py                  # Streamlit analytics dashboard
├── content_effectiveness_updated.csv  # Students' learning performance dataset
├── requirements.txt                   # Complete Python dependencies list
├── .gitignore                         # Configured Git ignore list
├── templates/                         # HTML structure templates
│   ├── dashboard.html
│   ├── index.html
│   ├── login.html
│   ├── quiz.html
│   ├── quiz_history.html
│   ├── register.html
│   ├── topic.html
│   └── youtube.html
└── static/                            # CSS styles and JavaScript control files
    ├── style.css
    ├── quiz.js
    ├── script.js
    ├── topic.js
    └── youtube.js
```

---

## 🛠️ Installation & Setup

### Prerequisites
1. **Python 3.10+** installed.
2. **FFmpeg** installed (required for audio transcription):
   *   *macOS*: `brew install ffmpeg`
   *   *Linux (Ubuntu/Debian)*: `sudo apt update && sudo apt install ffmpeg`
   *   *Windows*: Download from [FFmpeg Official Page](https://ffmpeg.org/download.html) and add binary to your system PATH.
3. **Node.js** (or Deno/Bun) installed on your system (required by `yt-dlp` for extracting YouTube formats).

---

### Step-by-Step Installation

1. **Clone the Repository**:
   ```bash
   git clone https://github.com/Kamalesh122005/Personalized-Learning-AI-content-generation.git
   cd Personalized-Learning-AI-content-generation
   ```

2. **Set up a Virtual Environment**:
   ```bash
   python -m venv .venv
   source .venv/bin/activate  # On Windows, use `.venv\Scripts\activate`
   ```

3. **Install Dependencies**:
   ```bash
   pip install --upgrade pip
   pip install -r requirements.txt
   ```

4. **Environment Variables Config (`.env`)**:
   Create a `.env` file in the root directory:
   ```env
   # API keys
   GEMINI_API_KEY=your_gemini_api_key_here
   SECRET_KEY=your_flask_session_secret_key
   
   # Transcription Settings (Optional)
   WHISPER_MODEL=tiny   # tiny, base, small, medium, large-v3
   FAST_TRANSCRIBE_SECONDS=120
   ```

---

## 🎮 Running the Applications

### Run the Flask Application (Personalized Learning App)
```bash
python app.py
```
Open [http://127.0.0.1:5000](http://127.0.0.1:5000) in your browser to sign up, log in, generate topic courses, and practice interactive quizzes.

### Run the Streamlit Dashboard (Educational Analytics Dashboard)
```bash
streamlit run data-analytics.py
```
This launches a browser window (usually at [http://localhost:8501](http://localhost:8501)) with statistical distributions, correlation maps, paired hypothesis tests, and multiple regression models.

---

## 🛡️ Technologies Used
*   **Backend**: Python, Flask, Pydantic, Werkzeug
*   **Frontend**: HTML5, CSS3 (Vanilla), JavaScript (ES6)
*   **LLM Core**: Google GenAI SDK (`gemini-2.0-flash-lite`)
*   **Media & Processing**: `yt-dlp`, `faster-whisper`, `ffmpeg`
*   **Analytics**: Streamlit, Pandas, NumPy, Scipy (Stats), Scikit-Learn, Plotly Express
