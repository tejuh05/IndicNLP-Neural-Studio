<img width="1877" height="832" alt="Screenshot 2026-12-08 113819" src="https://github.com/user-attachments/assets/5ca9379c-ceca-493f-afc2-247df09aa15d" />
<img width="1011" height="888" alt="Screenshot 2026-12-08 113914" src="https://github.com/user-attachments/assets/8d63ef12-c68c-4723-8b3d-fb1a9cdfa025" />
<img width="1877" height="820" alt="Screenshot 2026-12-08 113845" src="https://github.com/user-attachments/assets/b9fb4ba4-aea1-49e2-aba5-cdd411611daf" />

# IndicNLP Neural Studio 🇮🇳

### An Interactive Kannada-English (Kanglish) Code-Mixed NLP Analysis Platform

IndicNLP Neural Studio is a web-based Natural Language Processing (NLP) platform designed to analyse **Kannada-English code-mixed language, commonly known as Kanglish**.

The platform aims to understand sentences where Kannada and English words are mixed, including Kannada words written using English characters (Romanized Kannada).

It provides an interactive workspace for token-level language identification, morphological analysis, code-mixing measurement, dataset annotation, and AI-assisted language interpretation.

---

## 🎯 Project Overview

In everyday communication, Kannada speakers frequently mix Kannada and English while chatting, messaging, and communicating online.

For example:

- `Nale nivu office ge bartira?`
- `Nanu college ge hogtini.`
- `Tomorrow exam ide.`
- `Meeting mugithu, manege hogona.`

Traditional NLP systems may struggle with these sentences because Kannada words are often written using English characters rather than Kannada script.

**IndicNLP Neural Studio aims to address this challenge** by combining rule-based NLP techniques, linguistic analysis, and AI-assisted contextual interpretation.

---

## ✨ Key Features

### 1. Token Inspector
- Breaks sentences into individual tokens.
- Identifies Kannada, English, hybrid, punctuation, and unknown tokens.
- Supports Kannada Unicode and Romanized Kannada.
- Displays token-level language identification results.
- Helps users inspect how mixed-language sentences are processed.

### 2. Morphological Parser
- Analyses Kannada word structures.
- Identifies roots and grammatical suffixes.
- Supports Kannada-English hybrid constructions.
- Detects suffix patterns such as `-ge`, `-alli`, `-inda`, and `-annu`.
- Provides morphological information for supported word patterns.

### 3. Dataset Annotation Hub
- Provides a workspace for managing code-mixed language data.
- Supports manual token correction and annotation.
- Allows dataset import and export.
- Helps maintain curated Kannada-English test sentences.
- Supports evaluation using manually verified data.

### 4. Generative AI Playground
- Uses Gemini API for AI-assisted language interpretation.
- Helps analyse contextual meaning in code-mixed sentences.
- Supports synthetic Kanglish sentence generation.
- Distinguishes AI-assisted interpretations from deterministic rule-based NLP results.

### 5. Code-Mixing Index (CMI)
- Measures the degree of Kannada-English mixing in a sentence.
- Analyses the distribution of Kannada and English tokens.
- Displays code-mixing statistics.
- Provides an understandable representation of language mixing.

### 6. Romanized Kannada Support
- Handles Kannada words written using English characters.
- Supports common transliteration variations.
- Analyses mixed-script and code-mixed sentences.
- Uses linguistic patterns and contextual information to improve language identification.

---

## 🧠 NLP Processing Approach

IndicNLP Neural Studio follows a hybrid NLP approach.

Instead of depending entirely on predefined word lists or AI-generated responses, the system combines different processing techniques.

**Processing Pipeline:**

1. **Input Processing** – Accepts Kannada-English mixed sentences.
2. **Tokenization** – Divides the sentence into individual tokens.
3. **Script Detection** – Identifies Kannada Unicode and Latin-script text.
4. **Language Identification** – Classifies tokens as Kannada, English, hybrid, or unknown.
5. **Transliteration Analysis** – Handles Romanized Kannada variations.
6. **Morphological Analysis** – Identifies roots and suffixes.
7. **Contextual Interpretation** – Uses contextual analysis and Gemini AI when required.
8. **Code-Mixing Analysis** – Calculates language distribution and CMI.
9. **Result Visualization** – Displays token classifications and analysis results.

---

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Frontend | React, TypeScript |
| Build Tool | Vite |
| Styling | Tailwind CSS |
| Backend | Node.js, Express.js |
| AI Integration | Google Gemini API |
| NLP Processing | Rule-based NLP, linguistic patterns, contextual analysis |
| Data Format | JSON, CSV |

---

## 🏗️ System Architecture

The application follows a frontend-backend architecture.

```text
             USER
               |
               v
       React Frontend
               |
               v
       Express Backend
               |
       NLP Processing Engine
               |
     +---------+----------+
     |         |          |
     v         v          v
 Token       Language   Morphological
 Processing  Detection  Analysis
     |         |          |
     +---------+----------+
               |
       Contextual Analysis
               |
        Gemini API
               |
               v
       Code-Mixing Analysis
               |
               v
       Results & Visualization
```

---

## 📂 Project Modules

| Module | Purpose |
|---|---|
| Token Inspector | Tokenization and language identification |
| Morphological Parser | Root and suffix analysis |
| Dataset Annotation Hub | Dataset management and annotation |
| Generative AI Playground | AI-assisted language interpretation |
| CMI Analysis | Code-mixing measurement |

---

## 🚀 Getting Started

Follow these steps to run the project locally.

### Prerequisites

Make sure you have installed:

- Node.js
- npm
- Git
- Google Gemini API key

### 1. Clone the Repository

```bash
git clone YOUR_REPOSITORY_URL
```

### 2. Navigate to the Project

```bash
cd IndicNLP-Neural-Studio
```

### 3. Install Dependencies

Install the frontend and backend dependencies in their respective project directories.

```bash
npm install
```

### 4. Configure Environment Variables

Create a `.env` file in the backend directory.

```env
GEMINI_API_KEY=your_gemini_api_key
GEMINI_MODEL=your_supported_gemini_model
PORT=5000
```

Replace the placeholder values with your actual configuration.

**Important:** Never upload your API key or `.env` file to GitHub.

### 5. Run the Application

Start the backend and frontend development servers using the scripts defined in their respective `package.json` files.

Open the local development URL displayed by Vite in your browser.

---

## 🧪 Example Input

**Input Sentence:**

```text
Nale nivu office ge bartira?
```

**Expected Token Analysis:**

| Token | Expected Language |
|---|---|
| Nale | Kannada (Romanized) |
| Nivu | Kannada (Romanized) |
| Office | English |
| Ge | Kannada |
| Bartira | Kannada (Romanized) |
| ? | Punctuation |

*Note: These are expected classifications for the example, not a claim of perfect accuracy across all Romanized Kannada inputs.*

---

## 📊 Evaluation

The NLP engine can be evaluated using manually annotated Kannada-English code-mixed datasets.

Important evaluation metrics include:

- Accuracy
- Precision
- Recall
- Macro F1-score
- Confusion Matrix
- Token Classification Error Analysis

Evaluation results should be calculated against manually verified ground-truth labels.

---

## 🔮 Future Enhancements

- Improve generalization to previously unseen Romanized Kannada words.
- Enhance context-aware language identification.
- Support more Kannada transliteration variations.
- Improve morphological analysis for complex hybrid words.
- Expand curated Kannada-English code-mixed datasets.
- Improve evaluation using larger manually annotated corpora.
- Explore multilingual NLP models for better contextual understanding.
- Improve the user correction and annotation workflow.

---

## 🎓 Project Information

**Project Name:** IndicNLP Neural Studio

**Domain:** Natural Language Processing (NLP)

**Language Focus:** Kannada-English Code-Mixing (Kanglish)

**Project Type:** Web-Based NLP Analysis Platform

---

## 👩‍💻 Developed By

**Tejashree H.**

B.Tech – Computer Science and Engineering

Srinivas University, Mangalore

---

## 📄 License

This project is developed for academic and educational purposes.

