# Parkonomics

*Less time comparing parking. More time getting to class.*

**AI for Social Good | BUS4 110A | Group 1**  
San José State University | Fall 2026

Parkonomics turns a MySJSU class schedule into a simple weekly parking plan. Students can paste their schedule into a text box and compare estimated parking costs without doing the math themselves.

_**Parkonomics is currently made for SJSU students only.**_

## Problem

For SJSU commuter students, parking can be a regular financial burden. Students have to compare campus permits, hourly parking, city garages, and street parking to figure out which option fits their schedule and budget.

Jane, a fictional SJSU student who works part-time, attends classes four days a week. Some days require more than six hours of parking, while others only require a short visit. Jane wants to know whether a semester permit or paying each day would cost less.

The information already exists on parking websites, but comparing it takes time. A spreadsheet could calculate the same costs, but students would have to organize their schedules and enter the details manually. Parkonomics uses AI to read the schedule and explain the results, while Python handles the calculations.

**United Nations Sustainable Development Goals:**
**SDG 10: Reduced Inequalities**
<img width="1536" height="1536" alt="image" src="https://github.com/user-attachments/assets/2ed5629b-9b6a-43ad-8056-3d57361758eb" />
**SDG 11: Sustainable Cities and Communities**
<img width="2048" height="2048" alt="image" src="https://github.com/user-attachments/assets/8a42e6b7-dcd4-412d-a9f9-a94344791f8e" />

Our project supports these UNDP goals by making parking information easier to access and helping students make more informed spending decisions.

## AI Capability

We borrowed and adapted code from two class labs:

| Capability | Source | How we use it |
|---|---|---|
| Structured data extraction | Lab 2 | Read MySJSU schedules and organize weekdays, class times, buildings, and review flags into a fixed format. |
| Text generation | Lab 1 | Turn the calculated parking plan into a short, student-friendly recommendation. |
| Validation and calculations | Python; adapted Lab 2 workflow and new parking logic | Check the extracted data, calculate parking hours, compare prices, and calculate savings. |

Lab 2's `request_ai()`, `extract_structured()`, schema and work-record pattern form the foundation of our workflow. Lab 1's `get_completion()` generates the final recommendation. We changed the original 311 scenario, prompts, schema and review rules to fit campus parking.

We combined these capabilities because AI can interpret copied tables and different schedule formats, while Python can calculate costs consistently. Gemini's interpretation of a schedule is not automatically a verified fact: students still need to check the extracted times and final recommendation.

## Workflow

**MySJSU schedule → Gemini extraction → Python validation → Parking cost comparison → Gemini recommendation → Student review**

1. The student pastes a schedule into the text box and clicks **Submit Schedule**. No schedule code needs to be edited.
2. Gemini extracts the earliest and latest in-person class times and building names for each weekday. Clearly online classes are ignored.
3. Python checks the data format, time ranges and review flags. Missing or unclear in-person meeting times are sent for human review.
4. Python adds a default 15-minute walking buffer before and after classes and compares the eligible parking strategies. We assume the car stays parked between classes.
5. Python calculates the lowest estimated cost and savings against the cheapest pay-as-you-go strategy. Gemini receives the calculated plan and writes a short recommendation.
6. The student checks the result and makes the final parking decision. Nothing is purchased or reserved automatically.

### API boundary

The pasted schedule, extraction prompt and schema are sent to Google's Gemini API. Gemini returns structured JSON, which is validated with Pydantic. Parking rates, settings, cost comparisons and review logic stay in Colab. A second API call sends the calculated plan and writing instructions to Gemini for the recommendation. The API key is stored in Colab Secrets and is not displayed.

### Parking options

| Option | How it is considered |
|---|---|
| SJSU commuter permits | Full-semester, one-day/week and two-day/week permits, including combinations with daily parking. |
| SJSU ParkMobile | Hourly, daily and evening rates. |
| SJSU South Campus | Permit and Park & Ride options when the student enables shuttle travel. |
| ParkSJ Fourth Street Garage | Short-term parking, including the normal 90-minute free period, and monthly passes. |
| Street parking | Only when the student supplies a confirmed legal parking window, rate and time limit. |

The notebook uses stored rates rather than live website scraping. The example uses Fall 2026 permit prices as estimates for Spring 2027; the semester label does not automatically update prices. South Campus and street parking are disabled in the saved main example, so its results do not establish that these options would be more expensive.

### Example result

The saved notebook uses a four-day schedule at Boccardo Business Center, a 16-week semester and a 15-minute walking buffer. Its final generated recommendation selects the SJSU full semester permit.

| Day | Parking location | Parking time |
|---|---|---|
| Monday | SJSU main campus | 10:15 AM – 4:30 PM |
| Tuesday | SJSU main campus | 11:45 AM – 1:30 PM |
| Wednesday | SJSU main campus | 10:15 AM – 4:30 PM |
| Thursday | SJSU main campus | 11:45 AM – 1:30 PM |
| Friday | No parking needed | — |

| Strategy | Estimated semester cost |
|---|---:|
| Full semester permit | $228 |
| Two-day permit (Monday and Wednesday) + pay as you go | $245 |
| One-day permit (Monday or Wednesday) + pay as you go | $358 |
| Pay as you go | $448 |
| ParkSJ monthly passes | $500 |

**Estimated semester cost: $228**  
**Estimated savings vs. pay-as-you-go parking: $220**

These are classroom estimates from the saved execution, not guaranteed current prices. The example has no specified student budget.

### Screenshots

<!-- Upload screenshots of the submitted schedule, calculated plan and actual recommendation, then add image links here. Example: ![Parking recommendation](screenshots/recommendation.png) -->

See Sections 2 and 7 of [the notebook](Parkonomics_G1.ipynb) for the input interface and saved recommendation and calculation outputs.

## Edge Case Test

We asked Gemini to suggest difficult schedules and explain the possible harm. Its suggestions included out-of-order classes, online meetings that students might attend on campus, and TBA classes with mandatory in-person attendance.

We set our expected outcomes before testing. Our hybrid example addresses the same mandatory in-person TBA risk identified by Gemini, using a different fictional schedule from the latest critique's exact example.

| Test | Expected behavior | Before revision | After revision |
|---|---|---|---|
| Normal schedule | Create a parking plan | Passed | Passed |
| Missing class end time | Human review | Passed | Passed |
| End time before start time | Human review | Passed | Passed |
| Online class with TBA | Ignore online class and create plan | Passed | Passed |
| Ambiguous hybrid class | Human review | Passed | Passed |

All five tests matched their expected review or draft status in the latest saved run. This does not mean every possible schedule will be handled correctly.

### Hybrid classes and unclear meeting times

Our hybrid test includes an online class with mandatory in-person presentations on Wednesdays but no confirmed time. Ignoring the entire class could leave the student without enough parking time. In both runs, the system requested human review instead of guessing the presentation time.

The revised prompt explicitly rejects end times earlier than or equal to start times, flags unclear AM/PM information, and clarifies that TBA is only a problem when in-person attendance is required. Since the original prompt also passed these five tests, the latest revision reinforced the rules rather than demonstrating a new improvement in the pass rate.

### Online class example

A fictional student with one 75-minute in-person class on Mondays and Wednesdays and an online TBA class received a draft plan using ParkSJ Fourth Street Garage. With the walking buffer, each visit lasts 105 minutes, costing an estimated $2 per visit. The total was $64 for 16 weeks, with $0 savings against pay-as-you-go because that was already the selected strategy.

### Testing reflection and revisions

Throughout the project, we made several changes to make Parkonomics easier to use and more reliable.

- **Project scope:** We moved from a basic parking calculator to a weekly parking planner based on MySJSU schedules.
- **Schedule extraction:** We updated the prompt to understand copied tables, abbreviated weekdays, different time formats and classes listed out of order.
- **Online and hybrid classes:** We clarified that online classes with TBA times should not cause unnecessary review. Required in-person hybrid meetings must be considered or flagged if unclear.
- **Validation:** We added rules for missing or invalid times and use human review when the information is not sufficient.
- **Parking duration:** We added walking time before and after class and assume continuous parking between classes.
- **Parking options:** We expanded beyond campus permits to include ParkMobile, ParkSJ, South Campus and confirmed street parking, and added mixed permit and daily-payment strategies.
- **Savings calculation:** During development, Gemini could misinterpret the savings even when the parking costs were correct. We moved the savings calculation to Python and told Gemini to use that value. The latest main example correctly reports $220 in savings.
- **User input:** Originally, students had to edit Python code to paste their schedule. We added a multiline text box and Submit Schedule button so students can enter their schedules without modifying code.
- **Final recommendation:** We removed unnecessary explanations and kept the parking option, weekly times and locations, semester cost and savings.
- **Semester pricing:** We added a semester label and identified Spring 2027 permit prices as estimates until verified.

Our biggest takeaway was that AI is useful for reading messy information and explaining results, but it does not need to do everything. Python gives us more control over validation and calculations without making unnecessary AI requests or continuously scraping websites. The saved run also encountered temporary API errors, which the lab's retry helper handled successfully.

## Oversight and Tradeoff

An incorrect recommendation could lead a student to buy an unnecessary permit, underestimate parking expenses or receive a parking citation. Students with limited budgets may be especially affected.

The system sends unclear schedules for human review instead of making a recommendation based on missing information. Python calculates prices and savings, while Gemini explains them. The student controls the final decision and should check the schedule, permit eligibility, posted restrictions and prices before parking or purchasing anything.

We use sample schedules and public parking information. Students should remove names, student IDs and other personal information before submitting schedules to Gemini. API keys must never be uploaded to GitHub.

| Benefit | Tradeoff |
|---|---|
| Easy schedule input | AI can misunderstand unusual schedules. |
| Clear parking recommendations | Generated text can misrepresent correct calculations. |
| Multiple parking options | Stored prices and rules need maintenance. |
| Human review | Extra clarification can take time or delay valid recommendations. |
| Free-tier API | Request limits and service errors can interrupt the workflow. |

### Limitations and future improvements

- No live parking availability, automatic price updates, event pricing or transaction fees.
- Spring 2027 permit rates are estimates; the semester label does not select a different rate table.
- Building names are extracted, but the planner does not rank garages by walking distance.
- A fixed walking buffer and repeating weekly schedule may not fit every student.
- Online meetings attended on campus, irregular hybrid meetings, waitlisted courses, weekend classes and schedules with no in-person classes need additional handling or review.
- The budget is an optional setting; the system minimizes estimated cost rather than guaranteeing affordability.
- Future versions could include verified term-specific rates, distance and shuttle estimates, live availability, more schedule tests and a standalone web interface.

## How to Run

1. Open [Parkonomics_G1.ipynb](Parkonomics_G1.ipynb) in [Google Colab](https://colab.research.google.com/).
2. Add your Gemini API key to Colab Secrets as `GEMINI_API_KEY` and enable notebook access. Use the free tier.
3. Run Section 1 to install packages and connect to Gemini.
4. Run Section 2, paste a schedule into the text box and click **Submit Schedule**. Wait for the confirmation before continuing.
5. Run Sections 3–7 to generate and check the recommendation.
6. Run Sections 8–9 to reproduce the critique, tests and retests. Results can vary across API calls.

## References

### Code sources

- Lab 1: Text Generation with Gemini (Fall 2026), SJSU.
- Lab 2: Structured Data Extraction with Gemini (Fall 2026), SJSU.

### Parking data sources

The notebook records November 30, 2026 as the date the parking prices were checked.

- [SJSU Student Commuter Parking Permits](https://www.sjsu.edu/parking/permits/student-commuter.php)
- [SJSU Daily and Hourly Parking Permits](https://www.sjsu.edu/parking/permits/virtual-permits/daily-hourly.php)
- [ParkSJ Fourth Street Garage](https://parksj.org/fourth-street-garage/)
- [ParkSJ Lots and Garages](https://parksj.org/parking-map/lots-and-garages-list/)
- [City of San José Parking Meter Rates](https://www.sanjoseca.gov/your-government/departments-offices/transportation/parking/parking-meters/parking-meter-rates)
- [City of San José Parking Regulations](https://www.sanjoseca.gov/your-government/departments-offices/transportation/parking/parking-compliance/parking-regulations)

### AI assistance

ChatGPT helped us adapt lab code, develop parking calculations, write prompts, design tests and prepare documentation. Gemini extracts schedules, generates parking recommendations and suggests edge cases. We checked the prototype by inspecting the saved structured outputs, comparing recommendations with Python calculations, and testing valid and invalid schedules.

## Team

**Group 1 | BUS4 110A | Fall 2026**

<!-- Add team member names here. -->

---

Parkonomics is a classroom prototype, not an official SJSU or ParkSJ parking service.

*Because getting to class shouldn't cost more than it needs to.*
