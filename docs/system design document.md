# System Design (Initial Draft)

## 1. Overview

The system takes a Job Description (JD) and multiple resumes, processes them, and evaluates candidates based on multiple scoring metrics. The goal is to help in shortlisting candidates efficiently using AI-based analysis.

---

## 2. Input

* Job Description (text)
* Multiple resumes (PDF or text)
* Optional: links like GitHub / LinkedIn

---

## 3. Processing Flow

1. Parse resumes and JD to extract raw text
2. Convert unstructured text into structured JSON using LLM
3. Store/process JD once in memory
4. Compare each resume with JD
5. Perform similarity checks and evaluation
6. Generate scores for each candidate

---

## 4. Structured Data (Example)

```json
{
  "skills": [],
  "experience": [],
  "projects": [],
  "achievements": []
}
```

---

## 5. Scoring Metrics

* **Exact Match**

  * Direct match between JD skills and resume skills

* **Similarity**

  * Semantic similarity between skills (e.g., Kafka ~ Kinesis)

* **Achievement**

  * Based on measurable impact (numbers, results)

* **Ownership**

  * Based on keywords like “led”, “built”, “designed”

---

## 6. Output

```json
{
  "scores": {
    "exact": 0,
    "similarity": 0,
    "achievement": 0,
    "ownership": 0
  },
  "explanations": {}
}
```

---

## 7. Basic Idea for Explainability

System should explain why a score is given (e.g., missing skills, similar technologies used, lack of measurable impact).

---
