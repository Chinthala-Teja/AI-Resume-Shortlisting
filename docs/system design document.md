# System Design (Level 2)

## 1. Overview

The system evaluates resumes against a Job Description (JD) using AI-assisted processing. It extracts structured information from unstructured resumes and computes multi-dimensional scores to assist in candidate shortlisting.

---

## 2. Input

* Job Description (plain text)
* Resumes (PDF / text)
* Optional metadata (GitHub / LinkedIn links)

---

## 3. High-Level Flow

```id="flow123"
JD + Resumes
      ↓
Text Extraction (Parser)
      ↓
Structured Data Extraction (LLM)
      ↓
Skill & Data Normalization
      ↓
Scoring Engine
      ↓
Explanation Generator
      ↓
Final Output
```

---

## 4. Data Processing Strategy

### Step 1: Text Extraction

* Extract raw text from PDF resumes
* Handle inconsistent formatting

### Step 2: Structured Extraction (LLM)

Convert raw text into structured JSON:

```json id="json123"
{
  "skills": [],
  "experience": [],
  "projects": [],
  "achievements": []
}
```

### Step 3: Normalization

* Convert text to lowercase
* Remove duplicates
* Standardize skill names

---

## 5. Similarity Strategy

* Use semantic similarity to compare JD skills and resume skills
* Approach:

  * Convert skills into embeddings
  * Compute similarity using cosine similarity
* Helps detect related technologies:

  * Example: Kafka ≈ AWS Kinesis

---

## 6. Scoring Logic

### Exact Match

* Ratio of directly matching skills between JD and resume

### Similarity Score

* Based on semantic similarity between skill sets

### Achievement Score

* Detect presence of measurable impact:

  * Numbers (%, metrics)
  * Action-oriented statements

### Ownership Score

* Detect leadership/initiative keywords:

  * “led”, “built”, “designed”

---

## 7. Explainability

For each score, generate a short explanation:

* Exact → matched vs missing skills
* Similarity → related technologies identified
* Achievement → presence/absence of quantified impact
* Ownership → evidence of leadership

---

## 8. Output Format

```json id="out123"
{
  "scores": {
    "exact": 0.0,
    "similarity": 0.0,
    "achievement": 0.0,
    "ownership": 0.0
  },
  "explanations": {
    "exact": "",
    "similarity": "",
    "achievement": "",
    "ownership": ""
  }
}
```

---

## 9. Initial Design Decisions

* Use in-memory processing instead of database
* Focus on scoring engine (core module)
* Use LLM for extraction and explanation only

---
