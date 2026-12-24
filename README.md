# AI Resume Screening & Job Recommendation System

A Google Colab & Python project that extracts text from uploaded PDF/DOCX resumes, detects technical and soft skills, recommends matching engineering roles, identifies skill gaps, and generates professional profile summaries using the **Google Gemini API** and **Hugging Face Transformers** (`TinyLlama-1.1B-Chat-v1.0` and `google/flan-t5-small`) with a **Gradio** web interface.

---

## Key Features

- **Multi-Format Resume Parsing:** Extracts text from `.pdf` (`PyPDF2`) and `.docx` (`python-docx`) resumes.
- **API & Local LLM Integration:**
  - Connects to the **Google Gemini API** (`google-genai`, `gemini-2.0-flash`) using environment/Colab secret configuration.
  - Uses Hugging Face `transformers` pipelines (`TinyLlama/TinyLlama-1.1B-Chat-v1.0` and `google/flan-t5-small`) for offline/local summarization.
- **Skill Extraction & Gap Analysis:** Matches extracted resume text against curated technical and soft skill vocabularies, recommends a target job role (e.g., *AI Engineer*, *Machine Learning Engineer*, *Python Backend Developer*, *Frontend Developer*, *Java Developer*), and lists missing skills for that role.
- **Interactive Gradio Report UI:** Renders a structured Markdown screening report via `gradio.Interface`.

---

## Tech Stack

- **Notebook Environment:** Google Colab / Jupyter
- **APIs & LLMs:** `google-genai`, `transformers`, `sentencepiece`, `torch`
- **Document Parsing:** `PyPDF2`, `python-docx`
- **Web Interface:** `gradio`

---

## Quick Start (Google Colab or Local)

1. **Open `AI_Resume_Screening_System.ipynb` in Google Colab** (or Jupyter Notebook).
2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```
3. **Configure your Gemini API key:**
   Set the `GEMINI_API_KEY` environment variable (or add it to Google Colab Secrets) before running the Gemini cells:
   ```bash
   export GEMINI_API_KEY="your-api-key-here"
   ```
4. **Run the notebook cells** in order, upload a `.pdf` or `.docx` resume when prompted, and open the generated Gradio interface link.

---

## Project Structure

```text
├── AI_Resume_Screening_System.ipynb   # Main Google Colab notebook
├── requirements.txt                   # Python dependencies
├── .gitignore
└── README.md
```
