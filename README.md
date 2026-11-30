# 🅿️ Parkonomics

*Exploring the hidden economics of campus parking, one parking spot at a time.*

**AI for Social Good | Fall 2026**  
San José State University

**Team Members:** Anh Tran, Elvis Plecq, Oleg Harte, Faith Wong, & Satvik Banakar  
**UN Sustainable Development Goals:** SDG 10 - Reduced Inequalities & SDG 11 - Sustainable Cities and Communities

## 01. Problem

## 01. Problem

### Problem Statement

Commuting students at San José State University often struggle to determine the most cost-effective way to pay for parking throughout the semester. With different parking payment plans, commuting frequencies, and parking durations, students may worry about overpaying or committing to a payment plan that does not suit their individual schedules.

### Target Users

Parkonomics is designed for SJSU commuting students, particularly those who are financially conscious, have limited budgets, or attend campus on irregular schedules.

### User Persona

Alex is a fictional SJSU student who commutes to campus three days a week while working a part-time job. With a limited budget, Alex wants to minimize transportation expenses but is unsure whether purchasing a semester parking permit or paying for parking individually would be more affordable. Alex worries about spending more money than necessary by selecting the wrong payment plan.

### Existing Alternatives and Limitations

Students can currently compare parking options by reviewing published parking rates and manually calculating their estimated semester expenses using a calculator or spreadsheet.

Although these methods can provide accurate results, they require students to organize their commuting schedules, understand different pricing structures, and perform calculations independently. This process can be time-consuming and confusing, particularly for students with varying parking durations or irregular schedules.

### Our Proposed Solution

Parkonomics aims to simplify this decision-making process by allowing students to describe their commuting schedules in natural language and receive a personalized parking cost comparison. By combining AI-powered information extraction with Python-based calculations, the system aims to reduce uncertainty and help students make more informed financial decisions.

### Alignment with UN Sustainable Development Goals

**SDG 10 – Reduced Inequalities**

Parkonomics aims to reduce financial and informational barriers by making parking cost comparisons more accessible to students, regardless of their financial circumstances or technical knowledge.

**SDG 11 – Sustainable Cities and Communities**

Parkonomics supports informed transportation planning by helping students evaluate their parking options and make more efficient use of existing campus parking resources.


## 02. AI Capability

Parkonomics integrates two generative AI capabilities through the Google Gemini API:

### Structured Data Extraction (Lab 2)

Converts natural-language descriptions of student commuting schedules into structured information, such as: 
-Specific days of campus attendance

-Number of commuting days per week

-Parking duration for each campus visit

-Number of commuting weeks throughout the semester

-Variations in weekly commuting schedules

-Missing, incomplete, or ambiguous information

This capability allows students to describe their commuting schedules in everyday language rather than manually organizing their information into a calculator or spreadsheet.
### Text Generation (Lab 1)

Transforms validated parking cost calculations into accessible, personalized explanations, including: 
Estimated total parking expenses throughout the semester

-Cost comparisons between different parking payment plans

-Identification of the most cost-effective parking option

-Potential savings from choosing one payment plan over another

-Personalized recommendations based on individual commuting schedules

-Explanations of relevant assumptions and limitations

This capability helps students understand their parking expenses and make informed financial decisions without having to interpret complex calculations independently.

Integration of AI Capabilities

By combining these two capabilities, Parkonomics simplifies both the input and output processes. Structured data extraction helps the system understand individual commuting schedules, while text generation helps students understand their parking cost comparisons.

All mathematical calculations are performed locally using Python rather than relying on AI-generated estimates to reduce the risk of calculation errors.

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

### Human Oversight

Parkonomics supports student decision-making rather than replacing it. Students retain control over their final parking payment decisions and should review their commuting information, estimated expenses, and official parking rates before selecting a payment plan.

When information is incomplete, ambiguous, or inconsistent, the system should request clarification rather than make unsupported assumptions.

### Ethical Risks and Mitigation

| Potential Risk | Proposed Mitigation |
|---|---|
| AI misinterprets commuting schedules | Validate extracted information before calculating costs |
| AI assumes missing information | Request clarification from the student |
| Incorrect mathematical calculations | Perform all calculations locally using Python |
| Misleading parking recommendations | Encourage students to review results and verify official rates |
| Exposure of personal information | Use hypothetical, nonidentifying student data |

Incorrect recommendations could disproportionately affect students with limited financial resources, contradicting Parkonomics' goal of reducing financial inequalities.

### Design Tradeoffs

| Design Decision | Benefit | Tradeoff |
|---|---|---|
| Natural-language input | Greater convenience and accessibility | Potential AI misinterpretation |
| Structured data extraction | Reduces manual data entry | Requires additional validation |
| Python-based calculations | Consistent mathematical results | Limited to programmed pricing rules |
| AI-generated explanations | Personalized and accessible results | Potentially misleading interpretations |
| Human review and clarification | Improved reliability | Additional time and user effort |

### Privacy and Limitations

- The prototype uses hypothetical student commuting information.
- Sensitive personal information is not required.
- Results depend on the accuracy of supplied parking rates and commuting schedules.
- Parkonomics is a classroom prototype, not an official SJSU parking advisory system.
- Final parking payment decisions remain the responsibility of the student.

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
