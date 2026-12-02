# Parkonomics

### Less time comparing parking. More time getting to class.

**AI for Social Good | BUS4 110A | Group 1**  
San José State University | Fall 2026

Parkonomics is an AI-powered parking planner that turns a student's MySJSU class schedule into a personalized weekly parking recommendation. It compares different parking options around SJSU to help students save money and make more informed commuting decisions.

_**Parkonomics is optimized for SJSU students only.**_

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

AI isn't necessary to calculate parking costs, but it makes the system easier to use.

### Sustainable Development Goals

**Parkonomics supports two United Nations Sustainable Development Goals:**
- **SDG 10: Reduced Inequalities:** Helping students with different financial circumstances access parking information and identify more affordable options.
- **SDG 11: Sustainable Cities and Communities:** Helping students make better use of existing campus and city parking resources.

Our project focuses on improving access to information and reducing unnecessary parking expenses.

## AI Capability

### Lab 2: Structured Data Extraction

We borrowed the structured extraction approach from Lab 2, which originally converted city service complaints into organized data.

Instead of extracting information about city complaints, Parkonomics extracts individual class meetings from a student's schedule.

Each meeting contains the following information:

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

**01. Student Input**  
↓ Paste MySJSU class schedule

**02. AI Data Extraction (Lab 2)**  
↓ Extract individual class meetings, days, times, and locations

**03. Python Validation**  
↓ Exclude online and waitlisted meetings  
↓ Check missing information and scheduling conflicts  
↓ Request human review if necessary

**04. Parking Schedule**  
↓ Combine in-person class meetings  
↓ Calculate daily parking hours and walking buffers

**05. Parking Cost Comparison**  
↓ Compare eligible parking options  
↓ Calculate semester costs and savings  
↓ Select the most affordable strategy

**06. AI Text Generation (Lab 1)**  
↓ Generate a simple, personalized parking recommendation

**07. Student Review**  
✓ Review the parking schedule  
✓ Confirm prices and restrictions  
✓ Make the final parking decision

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

The full semester permit was the least expensive option among the strategies evaluated with the demonstration settings.

Although Tuesday's short visit could qualify for ParkSJ's free parking period at normal rates, the full semester permit was still cheaper when you consider the entire weekly schedule.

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

We used AI to challenge our own system rather than assuming it would work correctly for every class schedule.

We asked Gemini to suggest fictional schedules that might cause incorrect extraction, unnecessary human review, or an expensive parking recommendation.

### AI Critique

Our prompt asked Gemini to review the parking tool, suggest three difficult schedules, provide the exact inputs, and explain the possible harm.

**Gemini identified several risks, including:**
- Hybrid classes with invalid or unclear meeting times
- Waitlisted classes with multiple meeting patterns
- Hybrid classes with unclear campus locations

These suggestions helped us consider situations we might not have considered ourselves.

We decided to focus on whether the system could correctly separate enrolled in-person meetings from online and waitlisted meetings, while still identifying genuinely invalid schedules.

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

The complex recurring schedule test was supposed to add a valid recurring class without creating scheduling conflicts.

**However, Gemini generated the following new class:**
- **SCI 101-02:** Tuesday, Thursday, and Friday, 2:00 PM – 3:00 PM

The original schedule already contained:

- **COMM 100W-02:** Thursday, 2:00 PM – 3:15 PM

These classes overlap on Thursday.

The test expected a parking recommendation, but Python correctly detected the conflict and returned `HUMAN_REVIEW`.

We kept the reported failure because the expected result and actual result did not match. However, after investigating the input, we found that the failure came from the test generation process rather than incorrect conflict detection.

This was an important finding because a failed test does not always mean the system itself is wrong. Sometimes the test input or expected result needs investigation.

In future testing, we would correct the generated schedule before re-evaluating it, while preserving the original results.

### Testing Reflection

Throughout this project, we learned that improving an AI-enabled system involves more than writing better prompts.

Some problems could be addressed through clearer instructions, while others required changing the system design.

Our biggest improvement was moving schedule validation and calculations into Python. This made the workflow easier to understand, test, and debug.

We also learned that passing a status test does not necessarily mean every detail is correct. A system might successfully generate a recommendation while missing an important class.

For this reason, we added a separate review of the extracted meetings and daily class windows.

Our final demonstration correctly processed a complex schedule containing recurring, hybrid, online, and waitlisted classes. However, our limited test results do not establish that the system will work correctly for every possible student schedule.

## Oversight and Tradeoff

### Main Ethical Risk

The biggest ethical risk in our project is giving students incorrect parking recommendations that cause unnecessary expenses or parking violations.

For example, if Gemini misses an afternoon class, the system might recommend short-term parking even though the student needs to remain on campus for several hours.

If the system incorrectly includes a waitlisted class, the student might purchase a more expensive permit than necessary.

These mistakes could have a greater financial impact on students with limited budgets or students who depend on their cars to attend classes.

### Human Oversight

Parkonomics supports student decisions rather than replacing them.

**We added several safeguards:**
- Structured output validation using Pydantic
- Python-based schedule validation
- Human review for missing, conflicting, or unclear information
- Local calculations for parking costs and savings
- Instructions preventing Gemini from inventing prices
- Manual review of AI-generated test schedules
- Display of individual extracted meetings
- Student review of the final recommendation
- API key protection through Colab Secrets

The student is responsible for confirming that their schedule was extracted correctly and that the recommended parking option is available and appropriate.

The system does not automatically purchase a permit or direct a student to park in an unconfirmed location.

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

### Current Limitations

**Its current limitations include:**
- No real-time parking availability
- No automatic parking price updates
- Spring 2027 permit prices are estimates
- Additional transaction fees and special-event rates are not included
- Actual walking distances between parking facilities and classrooms are not calculated
- Students are assumed to remain parked between their first and last classes
- Weekly schedules are assumed to repeat throughout the semester
- Required weekend and off-campus meetings are outside the current system's scope
- Irregular hybrid schedules may require additional clarification
- Gemini may still omit or misinterpret individual meetings
- AI-generated recommendations require human review
- The free Gemini API may experience temporary errors or usage limits

### Future Improvements

**If we continue developing Parkonomics, we would like to add:**
- Automatic updates from official parking websites
- Real-time parking availability
- Walking distances and directions
- Support for screenshots and PDF class schedules
- Better support for irregular and alternating weekly schedules
- Recommendations based on walking distance, convenience, and accessibility
- More independent schedule accuracy tests
- Automatic validation of AI-generated test inputs
- A website or mobile-friendly interface

## Built With

| Technology | Purpose |
|---|---|
| Python | Validation, parking calculations, and cost comparisons |
| Google Gemini API | Schedule extraction, text generation, and AI critique |
| Pydantic | Structured data validation |
| ipywidgets | Interactive schedule input |
| Google Colab | Development and testing |
| JSON | Structured data exchange |
| GitHub | Project documentation and sharing |

## How to Run Parkonomics

1. Download [Parkonomics_AI.ipynb](Parkonomics_AI.ipynb).
2. Open the notebook in [Google Colab](https://colab.research.google.com/).
3. Obtain a free Gemini API key through [Google AI Studio](https://aistudio.google.com/).
4. Open Colab Secrets using the key icon in the sidebar.
5. Add the API key under `GEMINI_API_KEY`.
6. Enable notebook access for the secret.
7. Run the Gemini setup cells in Section 1.
8. Run the schedule input cell in Section 2.
9. Paste a fictional or nonidentifying class schedule into the text box.
10. Click **Submit Schedule**.
11. Adjust the semester length, parking budget, and other settings if needed.
12. Run Sections 3 through 7 to generate a parking recommendation.
13. Review the extracted meetings and parking calculations before using the recommendation.

### Running the Tests

1. Run the AI critique and test generation cells in Section 8.
2. Review every generated schedule to confirm that it tests the intended situation.
3. Correct any invalid generated test inputs before testing.
4. Set `TEST_INPUTS_REVIEWED = True` after completing the review.
5. Run the initial tests.
6. Run Section 9 using the same test inputs and revised extraction instructions.
7. Compare the results and investigate any failures or API errors.
8. Review the extracted meetings against the original schedule.

**WARNING:** Do not run the entire notebook before submitting a schedule through the input box.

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

ChatGPT was used to help us brainstorm the project, adapt code from Labs 1 and 2, develop parking calculations, design the input interface, improve prompts, investigate errors, and prepare documentation.

Google Gemini is used within the prototype to extract class meetings, generate parking recommendations, suggest edge cases, and create test schedules.

We reviewed the generated code and outputs, tested Python's validation logic, compared extracted schedules with the original inputs, and checked the calculated parking recommendations.

Throughout the project, we made decisions about which tasks should be handled by AI and which should be handled through traditional programming.

## Our Team

**BUS4 110A | Group 1 | Fall 2026**

- Anh Tran
- Oleg Harte
- Elvis Plecq
- Faith Wong
- Satvik Banakar

---
