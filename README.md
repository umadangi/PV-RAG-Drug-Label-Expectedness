# PV Drug Label Expectedness Check (RAG Workflow)

An Applied AI Pharmacovigilance workflow built in Python using the **Google Gemini API** to automate **Adverse Event Expectedness (Listed / Unlisted)** checks directly against Reference Safety Information (Drug Label / SmPC PDFs).

## Problem Statement
In manual Pharmacovigilance case processing (e.g., Argus/LSMV), safety specialists have to read lengthy SmPC/Drug Label PDFs to verify whether a reported adverse event is **Expected (Listed)** or **Unexpected (Unlisted)**. This manual lookup is time-consuming and prone to human fatigue.

## How This Solution Works
This project implements a **Retrieval-Augmented Generation (RAG)** pattern with strict **Anti-Hallucination Guardrails**:
1. **PDF Generation & Ingestion:** Programmatically generates a sample Reference Drug Label PDF (`metformin_label.pdf` using `FPDF`) and uploads it to the Gemini API using `client.files.upload`.
2. **Strict Guardrail Prompting:** Instructs the model to evaluate the reported adverse event **strictly** from the attached PDF without using outside memory.
3. **Audit-Ready Output:** Returns:
   - **Status:** `Expected (Listed)` or `Unexpected (Unlisted)`
   - **Exact Quote / Proof from PDF:** Direct sentence from the label (or `"Not found in PDF"`)
   - **Short Reason:** Concise justification for human-in-the-loop verification.

## Tech Stack
- **Language:** Python (Google Colab)
- **AI Model & SDK:** Google Gemini API (`google-genai`, `gemini-3.5-flash-lite`)
- **PDF Handling:** `FPDF`

## How to Run
1. Open `PV_Project2_RAG_Expectedness.ipynb` in Google Colab.
2. Replace `"YOUR_GEMINI_API_KEY"` with your own Gemini API key.
3. Run the cells sequentially to generate the dummy PDF and test both Listed (`Metallic taste`) and Unlisted (`Severe skin rash`) adverse events.

> *Disclaimer: This project uses synthetic/dummy drug label data strictly for educational and portfolio demonstration purposes.*
