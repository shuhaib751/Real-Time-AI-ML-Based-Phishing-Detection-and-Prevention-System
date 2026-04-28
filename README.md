# PhishGuard AI 🛡️

**PhishGuard AI** is a real-time, browser-based phishing detection system. It leverages a novel **Neuro-Forest Hybrid Model** (combining a Deep Learning CNN and a Machine Learning Random Forest) to analyze URLs in real-time and warn users before they click on malicious or phishing links.

## 🌟 Key Features

*   **Real-Time Protection**: Intercepts and scans URLs directly within your browser.
*   **Neuro-Forest Hybrid AI**: 
    *   **TM-CNN (Deep Learning)**: Analyzes character-level sequences to capture malicious patterns hidden in the URL structure.
    *   **Random Forest (Machine Learning)**: Analyzes structural features (length, subdomains, HTTPS usage, digit ratios) and TF-IDF term frequencies.
*   **Lightning Fast Inference**: optimized to execute in just milliseconds, ensuring no noticeable delay during web browsing.
*   **Visual Indicators**: Provides intuitive on-page tooltips and popup alerts to indicate whether a site is safe or dangerous.

---

## 🛠️ Tech Stack

### Extension (Frontend)
*   **JavaScript (Manifest V3)**: Core extension logic.
*   **HTML/CSS**: Popup interfaces and on-page visual injection.

### Backend (API)
*   **Python**: Core programming language.
*   **FastAPI / Uvicorn**: High-performance RESTful API.
*   **TensorFlow / Keras**: Deep learning (CNN) model construction and inference.
*   **Scikit-Learn**: Machine learning (Random Forest, TF-IDF, Scaler) pipeline.
*   **Pandas & NumPy**: Data processing and numerical operations.

---

## 🚀 Installation & Setup

### 1. Backend Setup

1. **Navigate to the backend directory:**
   ```bash
   cd backend
   ```
2. **Install the required dependencies:**
   Make sure you have Python 3.8+ installed.
   ```bash
   pip install -r requirements.txt
   ```
3. **Run the FastAPI server:**
   ```bash
   python app.py
   # Or using uvicorn directly:
   # uvicorn app:app --host 127.0.0.1 --port 8000 --reload
   ```
   *The server will start on `http://127.0.0.1:8000`.*

### 2. Chrome Extension Setup

1. Open Google Chrome and navigate to `chrome://extensions/`.
2. Enable **Developer mode** (toggle in the top right corner).
3. Click on **Load unpacked** in the top left menu.
4. Select the `extension` folder from this repository.
5. The **PhishGuard AI** icon should now appear in your browser extensions bar!

---

## 🧠 Architecture Overview

The system operates via a client-server model:

1. **Client (Chrome Extension)**: Monitors user behavior. When a user hovers over or clicks a link, `content.js` sends the URL to `background.js`, which then forwards it to the backend.
2. **Server (FastAPI)**: Receives the URL and passes it through the prediction pipeline.
    *   **DL Branch**: Tokenizes the URL into character sequences and feeds it to the Text-Mining CNN (TM-CNN).
    *   **ML Branch**: Extracts heuristic features (dots, hyphens, keyword counts) and applies TF-IDF, then feeds the structured data to the Random Forest model.
3. **Ensemble Decision**: The probabilities from both models are weighted (e.g., 50/50) to generate a final confidence score. If the probability exceeds 0.5, the URL is flagged as `phishing`.

---

## 📂 Directory Structure

```text
PhishGuard/
│
├── backend/                  # Python Backend & AI Models
│   ├── models/               # Serialized ML/DL models (.h5, .pkl)
│   ├── app.py                # FastAPI Server
│   ├── neuro_forest.py       # Hybrid model logic & evaluation
│   ├── train_models.py       # Training pipeline script
│   ├── balanced_urls.csv     # Dataset for training
│   └── requirements.txt      # Python dependencies
│
├── extension/                # Chrome Extension Files
│   ├── background.js         # Background service worker (API calls)
│   ├── content.js            # Injected script (DOM manipulation)
│   ├── content.css           # Styling for tooltips
│   ├── manifest.json         # Extension configuration (Manifest V3)
│   ├── popup.html            # Extension popup UI
│   └── popup.css / popup.js  # Popup styling and logic
│
└── benchmark_models.py       # Benchmarking utility for models
```

---

## 🛡️ Security & Privacy
PhishGuard AI respects your privacy. 
* All API evaluations happen completely locally on your own machine.
* URLs are evaluated in real-time and discarded immediately. No browsing data or histories are logged or stored.
