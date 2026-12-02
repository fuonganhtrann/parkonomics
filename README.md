# Parkonomics

### Less time comparing parking. More time getting to class.

**AI for Social Good | BUS4 110A | Group 1**  
San José State University | Fall 2026

Parkonomics is an AI-powered parking planner that turns MySJSU class schedules into personalized weekly parking recommendations. It compares parking options to help SJSU students reduce commuting expenses.

_**Parkonomics is optimized for SJSU students only.**_

**Built with:** Python, Gemini API, Pydantic, ipywidgets, Google Colab, and GitHub.

## Problem

As SJSU students, we understand how frustrating campus parking can be. Besides finding an available parking spot, students also need to figure out which parking option makes the most financial sense for their schedules.

SJSU offers semester permits, limited-day permits, and hourly parking through ParkMobile. Students can also use nearby ParkSJ garages and street parking. However, comparing all these options can be confusing because each has different prices, restrictions, and conditions.

### Who Are We Helping?

Meet Jane, a fictional SJSU commuter student who works part-time and has a limited parking budget.

Jane attends classes four days a week. Some days involve several classes spread throughout the day, while others only require a short campus visit. Jane also takes hybrid and online classes, making it difficult to determine whether purchasing a semester permit is worth the cost.

Although parking information is publicly available, Jane has to visit multiple websites, understand different parking rules, and manually calculate the total semester cost.

We wanted to make this process easier by allowing students to use a class schedule they already have.

### Why Use AI?

A traditional spreadsheet or parking calculator could accurately compare parking prices. However, students would still need to organize their class schedules, calculate their parking hours, and enter the information manually.

Our approach uses AI to understand different schedule formats and explain the results in simple language. Python handles the actual calculations.

### Sustainable Development Goals

**Parkonomics supports two United Nations Sustainable Development Goals:**
- **SDG 10: Reduced Inequalities:** Helping students with different financial circumstances access parking information and identify more affordable options.
- **SDG 11: Sustainable Cities and Communities:** Helping students make better use of existing campus and city parking resources.

## AI Capability

### Lab 2: Structured Data Extraction

Lab 2 extracts class information; Python validates the data and calculates parking costs; Lab 1 communicates the results in natural language.

**Each meeting contains the following information:**
| Field | Description |
|---|---|
| Course | Course name or number |
| Days | Weekdays when the meeting occurs |
| Start | Class start time |
| End | Class end time |
| Building | Classroom building |
| Enrollment | Enrolled, waitlisted, or unknown |
| Mode | In person, online, or unclear |
| Campus | Main campus, off campus, or unknown |

We use Pydantic to check whether Gemini returns information in the required format. (Suggested by ChatGPT)

This capability is useful because MySJSU schedules can contain abbreviations, repeated labels, different time formats, online meetings, and multiple meeting patterns for the same course.

### Lab 1: Text Generation

We borrowed the `get_completion()` function from Lab 1, which originally generated responses to city service complaints.

We changed the instructions so Gemini generates a simple parking recommendation instead.

**The final recommendation includes only:**
- Recommended parking option
- Parking location and times for each weekday
- Estimated semester cost
- Estimated savings compared to daily payments

We intentionally kept the response short because students shouldn't have to read a long explanation to understand where to park.

### How Both Capabilities Work Together

Lab 2 helps us understand the student's schedule. Python validates that information and compares parking options. Lab 1 then explains the calculated results in natural language.

Throughout the project, we learned that AI is more useful for understanding and communicating information than for performing calculations that require exact answers.

### Code We Borrowed and Adapted

| Component | Source | What We Changed |
|---|---|---|
| Gemini API setup | Lab 2 | Retained the original connection process |
| `request_ai()` | Lab 2 | Retained the API request and retry helper |
| `get_completion()` | Lab 1 | Reused the text generation function |
| Structured data schema | Lab 2 | Changed complaint fields into class meeting fields |
| `extract_structured()` | Lab 2 | Adapted structured JSON extraction for schedules |
| `build_work_record()` | Lab 2 | Changed validation rules to check parking requirements |
| `draft_followup()` | Labs 1 and 2 | Changed the output into a parking recommendation |
| `run_workflow()` | Lab 2 | Connected the new parking workflow |
| AI critique and retesting | Lab 2 | Adapted the testing process for class schedules |
| `combine_meetings()` | New code | Added meeting-level validation and daily schedule calculations |
| `daily_options()` | New code | Added parking price calculations |
| `compare_plans()` | New code | Added semester parking strategy comparisons |
| Schedule input interface | New code | Added a text box and Submit Schedule button |

## Workflow

### Step 1: Submit a Class Schedule

The student copies their class schedule from MySJSU and pastes it into the text box.

Students do not need to organize the schedule manually or edit the Python code.

**They can also adjust settings such as:**
- Semester length
- Parking budget
- Walking time
- Number of monthly parking passes
- Whether South Campus parking is acceptable
- Confirmed street parking information

The default semester length is 16 weeks, with a 15-minute walking buffer before and after classes.

### Step 2: Extract Individual Class Meetings

The notebook sends the schedule and extraction instructions to Gemini through the API.

Gemini identifies each individual meeting, including recurring, hybrid, online, and waitlisted meetings, and returns structured JSON data.

Instead of asking Gemini to calculate the first and last class times for each day, our final version asks it to extract each meeting separately.

### Step 3: Validate the Schedule

Python checks the extracted meetings before calculating parking costs.

**It excludes online and waitlisted meetings, then checks the remaining meetings for:**
- Missing or invalid class times
- Overlapping classes
- Unclear attendance requirements
- Off-campus meetings
- Required weekend meetings outside the current system's scope

Online classes with TBA meeting times do not require human review simply because their times are missing.

If required information is unclear, the system creates a human review record instead of providing a potentially incorrect parking plan.

### Step 4: Calculate Daily Parking Hours

Python groups the valid in-person meetings by weekday.

For each day, it identifies the earliest class start time and the latest class end time.

We assume that students leave their cars parked between classes. The system adds walking time before the first class and after the last class.

For example, if a student's first class starts at 9:00 AM and their last class ends at 2:45 PM, the default parking window is 8:45 AM to 3:00 PM.

### Step 5: Compare Parking Options

We collected parking prices from the official SJSU, ParkSJ, and City of San José websites.

| Parking Option | Price Used |
|---|---:|
| SJSU full semester permit | $228 |
| SJSU two-day/week permit | $181 |
| SJSU one-day/week permit | $102 |
| SJSU South Campus permit | $114 |
| SJSU ParkMobile | $2 per 30 minutes, up to $12 per day |
| SJSU evening parking | Up to $8 under applicable evening conditions |
| SJSU Park & Ride | Up to $6 per day |
| ParkSJ Fourth Street Garage | First 90 minutes free, then $1 per 12 minutes under normal rates |
| ParkSJ Fourth Street monthly pass | $125 per month |
| Street parking | Based on confirmed rates and restrictions |

Parking information was recorded on November 30, 2026. Spring 2027 permit prices are estimated using Fall 2026 rates.

**Python compares different strategies, including:**
- Paying for parking each day
- Purchasing a full semester permit
- Purchasing a one-day or two-day permit and paying separately on other days
- Purchasing monthly ParkSJ passes
- Using South Campus parking when enabled
- Using street parking when legal parking conditions are confirmed

The system selects the lowest estimated cost among the eligible strategies.

South Campus parking is optional because students may not want the additional shuttle travel. Street parking is excluded unless the student provides parking information.

### Step 6: Calculate Semester Cost and Savings

Python calculates the total estimated semester cost for every eligible parking strategy.

**Estimated semester cost = Permit or pass cost + Weekly additional parking costs × Number of weeks**

Savings are calculated separately:

**Estimated savings = Pay-as-you-go semester cost − Recommended semester cost**

If the student provides a budget, Python also calculates the remaining budget or shortfall.

These calculations happen locally in Python rather than through Gemini.

### Step 7: Generate a Parking Recommendation

The calculated parking plan is sent to Gemini through a second API call.

Gemini turns the results into a short, student-friendly recommendation without calculating new prices or inventing parking locations.

### Step 8: Human Review

The student reviews the recommendation and the extracted schedule before deciding which parking option to use.

The system does not purchase permits, reserve parking spaces, or make decisions on students' behalf.

### System Overview

Student Input → AI Schedule Extraction (Lab 2) → Python Validation → Daily Parking Hours → Parking Cost Comparison → AI Recommendation (Lab 1) → Student Review

If validation fails, the system requests human review
before continuing.

### What Happens Through the API?

| Sent to Gemini | Processed Locally in Python |
|---|---|
| Student's class schedule | Schedule input interface |
| Extraction instructions and schema | Validation and conflict detection |
| Calculated parking results | Daily parking windows |
| Recommendation instructions | Parking price comparisons |
| Requests for test suggestions | Semester costs and savings |

Keeping the calculations local gives us more control over the results and avoids unnecessary API requests.

### Prototype Demonstration

**For our final demonstration, we tested a fictional schedule containing:**
- Multiple recurring classes
- Four hybrid classes
- Back-to-back classes
- Long gaps between classes
- An evening class
- Fully online classes with and without meeting times
- Waitlisted weekday and weekend classes
- Different weekday abbreviations and classroom buildings

This was more challenging than a normal schedule because the system needed to separate individual meeting types and determine which ones actually required parking.

### Final Demonstration Output

**Recommendation:** SJSU full semester parking permit.

| Day | Parking Location | Parking Time |
|---|---|---|
| Monday | SJSU main-campus parking | 8:45 AM – 3:00 PM |
| Tuesday | SJSU main-campus parking | 10:45 AM – 12:05 PM |
| Wednesday | SJSU main-campus parking | 8:45 AM – 6:00 PM |
| Thursday | SJSU main-campus parking | 1:45 PM – 9:00 PM |
| Friday | No parking needed | — |

**Estimated semester cost:** $228

**Estimated savings compared to daily payments:** $348

We compared the extracted class meetings and daily parking windows with the original fictional schedule and confirmed that the final demonstration included the correct in-person class times.

### Parking Strategy Comparison

| Strategy | Estimated Semester Cost |
|---|---:|
| SJSU full semester permit | $228 |
| Lowest-cost two-day permit combination | $373 |
| Lowest-cost one-day permit combination | $486 |
| ParkSJ monthly passes | $500 |
| Pay as you go | $576 |

Although Tuesday's short visit qualifies for ParkSJ's free parking period under normal rates, the full semester permit has the lowest estimated overall cost.

These estimates exclude special-event prices and additional transaction fees.

### Screenshots

**Student input interface**
<img width="1512" height="982" alt="Screenshot 2026-12-01 at 4 00 19 PM" src="https://github.com/user-attachments/assets/0db31e26-788d-4a70-a004-9f187a8e6e6b" />

**Structured schedule extraction**
<img width="1512" height="982" alt="Screenshot 2026-12-01 at 4 07 56 PM" src="https://github.com/user-attachments/assets/2556e908-83c6-4ada-ac6d-a41aec8406bc" />

**Parking recommendation**
<img width="1512" height="982" alt="Screenshot 2026-12-01 at 4 09 20 PM" src="https://github.com/user-attachments/assets/6c9e33ca-759e-48ea-b64d-11bf429807aa" />

**Testing results**
<img width="1512" height="982" alt="Screenshot 2026-12-01 at 4 10 33 PM" src="https://github.com/user-attachments/assets/f1909dd9-7529-43d1-b6bf-11b9a759fbbf" />

## Edge Case Test

### AI Critique

Our prompt asked Gemini to provide three challenging schedules, explain potential failures, and identify possible harm. Gemini suggested unclear hybrid meeting times, waitlisted classes with multiple meeting patterns, and unclear campus locations.

Based on these suggestions, we focused on separating required in-person meetings from online and waitlisted meetings while detecting genuinely invalid schedules.

### Development Summary

| Problem | Revision | What We Learned |
|---|---|---|
| Students had to calculate their schedules manually | Accepted copied MySJSU schedules | AI can simplify information entry |
| Students had to edit code | Added a text box and submit button | Usability matters as much as functionality |
| Limited parking choices | Added more providers and permit combinations | The cheapest option depends on the full schedule |
| Online classes triggered review | Clarified attendance rules | Extra caution can create unnecessary barriers |
| AI explained savings incorrectly | Moved savings calculation to Python | Exact calculations should use deterministic rules |
| Gemini missed recurring classes | Extracted individual meetings | Valid JSON does not guarantee accurate information |
| Overlapping classes were difficult to detect | Added Python conflict detection | Individual records make validation easier |
| Waitlisted classes affected recommendations | Added Python enrollment filtering | Enrollment status must be checked before calculating costs |
| Gemini created incorrect test inputs | Added test input review | AI-generated tests also need validation |
| API requests occasionally failed | Used retries and batched test generation | External services can affect reliability |
| Recommendations were too lengthy | Simplified the final prompt | Useful outputs should be easy to understand |
| Fixed test schedules limited testing flexibility | Generated test schedules based on student input | Testing should cover different input formats |
| AI-generated tests introduced unintended conflicts | Added review requirements and improved test generation instructions | Test inputs must also be checked for accuracy |

### Independent Python Validation Tests

We created ten small synthetic meeting records to test the Python validation logic independently of Gemini.

These tests help us determine whether a problem comes from AI extraction or from our own processing code.

| Test | Expected Behavior | Result |
|---|---|---|
| Waitlisted weekend class | Ignore | Pass |
| Online class with TBA | Ignore | Pass |
| Overlapping classes | Detect conflict | Pass |
| Invalid time range | Request review | Pass |
| Missing class time | Request review | Pass |
| Unclear hybrid attendance | Request review | Pass |
| Off-campus meeting | Request review | Pass |
| Missing building | Allow time-based plan | Pass |
| Recurring meetings | Combine correctly | Pass |
| Back-to-back classes | Accept | Pass |

**Result: 10/10 passed.**

These tests confirm that our Python validation behaved as expected for the tested meeting records. They do not prove that Gemini will always extract every schedule correctly.

### Live Gemini Workflow Tests

We also tested the complete workflow using the submitted schedule and nine AI-generated variations.

| Test | Expected Behavior | Before Latest Revision | After Latest Revision |
|---|---|---|---|
| Normal schedule | Generate parking plan | Pass | Pass |
| Missing time | Human review | Pass | Pass |
| Invalid time range | Human review | Pass | Pass |
| Online class | Generate parking plan | Pass | Pass |
| Ambiguous hybrid class | Human review | Pass | Pass |
| Complex recurring schedule | Generate parking plan | Fail | Fail |
| Waitlisted class | Generate parking plan | Pass | Pass |
| Overlapping classes | Human review | Pass | Pass |
| Off-campus class | Human review | Pass | Pass |
| Missing building | Generate parking plan | Pass | Pass |

**Before the latest revision:** 9/10 passed, 1 failed, 0 unresolved API or parsing errors.
**After the latest revision:** 9/10 passed, 1 failed, 0 unresolved API or parsing errors.

### Investigating the Remaining Failed Test

The complex recurring schedule test was supposed to contain a valid schedule. However, Gemini generated a class that conflicted with an existing Thursday meeting.

| Class | Thursday Meeting |
|---|---|
| SCI 101-02 | 2:00 PM – 3:00 PM |
| COMM 100W-02 | 2:00 PM – 3:15 PM |

The test expected a parking recommendation, but Python correctly detected the overlap and returned `HUMAN_REVIEW`.

We kept the failed result because the expected and actual outcomes did not match. However, the issue came from the generated test input, not Python's conflict detection.

This taught us that AI-generated test inputs also need human review before they can be used to evaluate a system.

### Testing Reflection

Our biggest takeaway was that improving an AI system requires more than writing better prompts. Some problems required us to redesign how we processed information.

Moving schedule validation and calculations to Python gave us more control over the results. We also learned that successfully generating a recommendation does not necessarily mean every extracted detail is correct.

Our final demonstration processed a complex schedule correctly, but our limited tests cannot guarantee accuracy for every student schedule. Human review remains an important part of the system.

## Oversight and Tradeoff

### Main Ethical Risk

The biggest ethical risk in our project is giving students incorrect parking recommendations that cause unnecessary expenses or parking violations.

For example, if Gemini misses an afternoon class, the system might recommend short-term parking even though the student needs to remain on campus for several hours.

If the system incorrectly includes a waitlisted class, the student might purchase a more expensive permit than necessary.

These mistakes could have a greater financial impact on students with limited budgets or students who depend on their cars to attend classes.

### Human Oversight

The system uses structured data validation, Python-based calculations, and human review for unclear or conflicting schedules. Students can inspect extracted meetings before relying on the recommendation. Students make the final parking decision and are responsible for confirming current prices, restrictions, and availability.

### Data Privacy

Our project uses fictional schedules and public parking information.

Since the schedule is sent through an external AI API, students should remove personal information before submitting it.

We store the Gemini API key in Colab Secrets instead of including it directly in the code.

We also review our notebook outputs and screenshots before publishing them to GitHub.

### Tradeoffs of Using AI

| Benefit | Tradeoff |
|---|---|
| Students can paste unorganized schedules | AI may misinterpret unusual formats |
| AI generates understandable recommendations | It may incorrectly communicate calculated results |
| Python provides consistent validation | Its accuracy still depends on the extracted information |
| Human review reduces incorrect recommendations | It adds time and may interrupt valid requests |
| AI generates different test schedules | Generated tests can contain unintended errors |
| API requests simplify language processing | Service interruptions and usage limits affect reliability |
| Local parking prices make calculations efficient | The stored prices must be updated manually |

A traditional spreadsheet would be easier to control and would not require an AI service. However, it would require students to manually enter and organize their information.

### Limitations and Future Improvements

| Current Limitation | Future Improvement |
|---|---|
| No real-time parking availability | Integrate live parking availability |
| Manually stored prices and estimated Spring 2027 rates | Automatically update official parking prices |
| Special-event rates and transaction fees excluded | Include additional fees and pricing conditions |
| Fixed walking buffers | Calculate actual walking distances |
| Continuous parking between classes assumed | Support multiple parking sessions per day |
| Weekly schedules assumed to repeat | Support alternating and irregular schedules |
| Weekend and off-campus meetings unsupported | Expand supported locations and meeting days |
| AI may misinterpret or omit class meetings | Add more independent accuracy checks |
| AI-generated tests may contain errors | Automatically validate generated test inputs |
| API errors and usage limits | Improve error handling and reduce API calls |
| Text-only input | Support screenshots and PDF schedules |
| Colab-based interface | Develop a student-friendly website |

## How to Run Parkonomics

1. Download [Parkonomics_AI.ipynb](Parkonomics_AI.ipynb) and open it in Google Colab.
2. Obtain a Gemini API key from Google AI Studio and add it to Colab Secrets as `GEMINI_API_KEY`. Enable notebook access.
3. Run Section 1 to connect to Gemini.
4. Run Section 2, paste a nonidentifying class schedule, click Submit Schedule, and adjust the parking settings if needed.
5. Run Sections 3–7 and review the extracted meetings and parking recommendation.

### Running the Tests

1. Generate test schedules in Section 8.
2. Review and correct the generated inputs before setting `TEST_INPUTS_REVIEWED = True`.
3. Run the initial tests and Section 9 using the same inputs.
4. Compare results, investigate failures, and verify the extracted class times.

**Note:** Submit a schedule before running the recommendation cells. Never include your API key directly in the notebook.

## Repository Contents

| File | Description |
|---|---|
| README.md | Project documentation |
| Parkonomics_AI.ipynb | Working Colab prototype and saved testing results |
| Presentation.pdf | Final project presentation |
| screenshots/ | Prototype demonstrations and testing evidence |

## References

### Course Materials

- Lab 1: Text Generation with Gemini (Fall 2026). San José State University.
- Lab 2: Structured Data Extraction with Gemini (Fall 2026). San José State University.
- AI for Social Good Project Instructions (Fall 2026). San José State University.

### Parking Data Sources

Parking prices and policies were recorded on November 30, 2026.

- [SJSU Student Commuter Parking Permits](https://www.sjsu.edu/parking/permits/student-commuter.php)
- [SJSU Daily and Hourly Parking Permits](https://www.sjsu.edu/parking/permits/virtual-permits/daily-hourly.php)
- [ParkSJ Fourth Street Garage](https://parksj.org/fourth-street-garage/)
- [ParkSJ Parking Lots and Garages](https://parksj.org/parking-map/lots-and-garages-list/)
- [City of San José Parking Meter Rates](https://www.sanjoseca.gov/your-government/departments-offices/transportation/parking/parking-meters/parking-meter-rates)
- [City of San José Parking Regulations](https://www.sanjoseca.gov/your-government/departments-offices/transportation/parking/parking-compliance/parking-regulations)

### AI Assistance

We used ChatGPT to brainstorm ideas, adapt code from Labs 1 and 2, develop parking calculations, design the input interface, refine prompts, debug errors, and document. Gemini is used within the prototype for schedule extraction, recommendation generation, and edge-case testing.

We reviewed the generated code, independently tested Python's validation logic, and compared AI-generated results with the original schedules and calculated parking costs.

## Our Team

**BUS4 110A | Group 1 | Fall 2026**

- Anh Tran
- Oleg Harte
- Elvis Plecq
- Faith Wong
- Satvik Banakar
