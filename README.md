# 🅿️ Parkonomics

*Exploring the hidden economics of campus parking, one parking spot at a time.*

**AI for Social Good | Fall 2026**  
San José State University

**Team Members:** Anh Tran, Elvis Plecq, Oleg Harte, Faith Wong, & Satvik Banakar  
**UN Sustainable Development Goals:** SDG 10 - Reduced Inequalities & SDG 11 - Sustainable Cities and Communities

## 01. Problem



## 02. AI Capability

Parkonomics integrates two generative AI capabilities through the Google Gemini API:

### Structured Data Extraction (Lab 2)

Converts natural-language descriptions of student commuting schedules into structured information, such as:

### Text Generation (Lab 1)

Transforms validated parking cost calculations into accessible, personalized explanations, including:

## 03. Workflow

| Stage | Process |
|---|---|
| Input | A hypothetical student's commuting schedule and supplied parking rates |
| API Call | Gemini extracts relevant information into structured fields |
| Validation | The system checks for missing, inconsistent, or invalid information |
| Local Processing | Python calculates and compares estimated parking expenses |
| AI Explanation | Gemini generates a plain-language summary of the calculated results |
| Output | A draft parking cost analysis for student or human review |

All mathematical calculations are performed locally using Python rather than relying on AI-generated estimates.

**Prototype:** [Insert notebook link]

### Workflow Demonstration

[Insert workflow screenshot]

### Sample Output

[Insert actual prototype output]

## 04. Edge Case Test

Potential test scenarios include:

### Testing Results

| Test Case | Expected Behavior | Actual Result | Retest Result |
|---|---|---|---|
| [Insert test] | TBD | TBD | TBD |

### Design Revision

[Document the AI critique prompt, actual output, identified failure, instruction revision decision, and retest results.]

## 05. Oversight and Tradeoff

---

### 🛠️ Built With

- Google Colab
- Python
- Google Gemini API
- GitHub

### 📂 Repository Contents

| File | Description |
|---|---|
| README.md | Project documentation |
| parkonomics.ipynb | Working AI prototype |
| presentation.pdf | Final project presentation |
| screenshots/ | Prototype and testing evidence |

---
