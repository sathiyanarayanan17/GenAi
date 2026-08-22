# CS4V48 - GenAI & LLM Lab Manual

[![GitHub](https://img.shields.io/badge/GitHub-Repository-blue?logo=github)](https://github.com/sathiyanarayanan17/GenAi.git)
[![Python](https://img.shields.io/badge/Python-3.8+-green?logo=python)](https://python.org)
[![Colab](https://img.shields.io/badge/Google%20Colab-Ready-orange?logo=googlecolab)](https://colab.research.google.com/)

> 🔗 **Repository:** [https://github.com/sathiyanarayanan17/GenAi](https://github.com/sathiyanarayanan17/GenAi)

This repository is a collection of **12 lab manual assignment codes** for the Generative AI and Large Language Models course. All experiments are **executable directly** in **VS Code** or **Google Colab**.

---

## 📋 Table of Contents

- [Prerequisites](#prerequisites)
- [Quick Start](#quick-start)
- [Lab Experiments](#lab-experiments)
- [Screenshots](#screenshots)
- [How to Run](#how-to-run)
- [Project Structure](#project-structure)
- [Notes](#notes)

---

## Prerequisites

Install the required dependencies before running:

```bash
pip install transformers torch sentence-transformers faiss-cpu datasets gradio diffusers evaluate Pillow requests
```

> **Colab Users:** Run the above cell first. All models will be downloaded automatically on first execution.

---

## Quick Start

```bash
# Clone the repository
git clone https://github.com/sathiyanarayanan17/GenAi.git

# Navigate to the project
cd GenAi

# Install dependencies
pip install transformers torch sentence-transformers faiss-cpu datasets gradio diffusers evaluate Pillow requests

# Run any lab (example: Lab 1)
cd Lab1_Text_Generation
python lab1.py
```

---

## Lab Experiments

| # | Lab | Code | Output | Description |
|---|-----|------|--------|-------------|
| 1 | Text Generation | `lab1.py` | `output.txt` | Generate text using pre-trained GPT-2 |
| 2 | Prompt Engineering | `lab2.py` | `output.txt` | Zero-shot, Few-shot & Chain-of-Thought prompting |
| 3 | Chatbot | `lab3.py` | `output.txt` | Conversational AI using DialoGPT |
| 4 | Summarization & QA | `lab4.py` | `output.txt` | Text summarization with BART & QA with DistilBERT |
| 5 | Sentiment & Classification | `lab5.py` | `output.txt` | Sentiment analysis & zero-shot document classification |
| 6 | RAG System | `lab6.py` | `output.txt` | Retrieval-Augmented Generation with FAISS vector DB |
| 7 | Code Generation | `lab7.py` | `output.txt` | AI-powered code generation & debugging assistant |
| 8 | Image Generation | `lab8.py` | `output.txt` | Generate images using Stable Diffusion |
| 9 | Multimodal AI | `lab9.py` | `output.txt` | Image captioning & visual QA using BLIP |
| 10 | Fine-Tuning | `lab10.py` | `output.txt` | Fine-tune DistilBERT for medical text classification |
| 11 | Content Generation UI | `lab11.py` | `output.txt` | Gradio-based text generation & summarization app |
| 12 | Deployment & Evaluation | `lab12.py` | `output.txt` | Deploy summarization service with ROUGE evaluation |

---

## Screenshots

### Lab 1 – Text Generation (GPT-2)
![Lab 1 Output](screenshots/lab1_output.png)

### Lab 2 – Prompt Engineering
![Lab 2 Output](screenshots/lab2_output.png)

### Lab 3 – Chatbot (DialoGPT)
![Lab 3 Output](screenshots/lab3_output.png)

### Lab 4 – Summarization & QA
![Lab 4 Output](screenshots/lab4_output.png)

### Lab 5 – Sentiment & Classification
![Lab 5 Output](screenshots/lab5_output.png)

### Lab 6 – RAG System
![Lab 6 Output](screenshots/lab6_output.png)

### Lab 7 – Code Generation
![Lab 7 Output](screenshots/lab7_output.png)

### Lab 8 – Image Generation (Stable Diffusion)
![Lab 8 Output](screenshots/lab8_output.png)

### Lab 9 – Multimodal AI (BLIP)
![Lab 9 Output](screenshots/lab9_output.png)

### Lab 10 – Fine-Tuning (DistilBERT)
![Lab 10 Output](screenshots/lab10_output.png)

### Lab 11 – Content Generation UI (Gradio)
![Lab 11 Output](screenshots/lab11_output.png)

### Lab 12 – Deployment & Evaluation
![Lab 12 Output](screenshots/lab12_output.png)

---

## How to Run

### Option 1: VS Code
1. Clone the repository:
   ```bash
   git clone https://github.com/sathiyanarayanan17/GenAi.git
   ```
2. Install Python 3.8+ and the required packages
3. Open the `GenAi` folder in VS Code
4. Navigate to any lab folder and run the `.py` file

### Option 2: Google Colab
1. Upload the `.py` file to Colab or copy-paste the code into a Colab notebook
2. Change runtime to **GPU** for Labs 8, 9 (image/multimodal tasks)
3. Run all cells — dependencies will auto-install

---

## Project Structure

```
GenAi/
├── README.md
├── screenshots/
│   ├── lab1_output.png
│   ├── lab2_output.png
│   ├── lab3_output.png
│   ├── lab4_output.png
│   ├── lab5_output.png
│   ├── lab6_output.png
│   ├── lab7_output.png
│   ├── lab8_output.png
│   ├── lab9_output.png
│   ├── lab10_output.png
│   ├── lab11_output.png
│   └── lab12_output.png
├── Lab1_Text_Generation/
│   ├── lab1.py
│   ├── doc.md
│   └── output.txt
├── Lab2_Prompt_Engineering/
│   ├── lab2.py
│   ├── doc.md
│   └── output.txt
├── Lab3_Chatbot/
│   ├── lab3.py
│   ├── doc.md
│   └── output.txt
├── Lab4_Summarization_QA/
│   ├── lab4.py
│   ├── doc.md
│   └── output.txt
├── Lab5_Sentiment_Classification/
│   ├── lab5.py
│   ├── doc.md
│   └── output.txt
├── Lab6_RAG_VectorDB/
│   ├── lab6.py
│   ├── doc.md
│   └── output.txt
├── Lab7_Code_Generation/
│   ├── lab7.py
│   ├── doc.md
│   └── output.txt
├── Lab8_Image_Generation/
│   ├── lab8.py
│   ├── doc.md
│   └── generated_city.png
├── Lab9_Multimodal_AI/
│   ├── lab9.py
│   └── doc.md
├── Lab10_Fine_Tuning/
│   ├── lab10.py
│   └── doc.md
├── Lab11_Content_Generation_UI/
│   ├── lab11.py
│   └── doc.md
└── Lab12_Deployment_Evaluation/
    ├── lab12.py
    └── doc.md
```

---

## Notes

- **GPU Recommended** for Labs 8, 9, 10, 11, 12 for faster model loading
- Labs 1-7 run efficiently on **CPU** as well
- Models are downloaded from Hugging Face on first run (~500MB - 5GB depending on the lab)
- Lab 3 is interactive — it expects user input via terminal
- Lab 11 & 12 launch a local **Gradio** web interface

---

## Output Files

Each lab folder contains an `output.txt` file with the **expected output** when the code is executed. Use these to verify your results match the expected behavior.

---

## 👤 Author

**Sathiyanarayanan S**

- GitHub: [@sathiyanarayanan17](https://github.com/sathiyanarayanan17)

---

## 📄 License

This project is for educational purposes as part of the CS4V48 course curriculum.
