
# FestGrowth AI

## RISA Labs — Growth APM Assignment

**Candidate:** Yadav Vijay Kapil  
**Institute:** IIT (BHU) Varanasi  
**Challenge:** Attendee Growth  
**Selected City:** Bengaluru  

## 1. Project Overview

FestGrowth AI is an AI-powered growth analytics and campaign management platform designed to maximize college festival attendance within a limited marketing budget.

The platform helps growth teams monitor performance, identify bottlenecks, prioritize campaigns, manage execution and make data-driven decisions using an integrated AI copilot.

## 2. Live Application

https://festgrowth-ai.onrender.com

## 3. Problem Statement

Maximize the number of verified external festival attendees while operating under a marketing budget of INR 300,000.

The objective is to optimize actual attendance rather than simply increasing impressions or registrations.

## 4. Why Bengaluru?

Bengaluru was selected because of its potential college networks, student communities, campus clubs and digitally connected young audience.

The proposed audience sizes and acquisition assumptions are planning hypotheses and require validation through campaign experiments. No independent city-level population research was conducted.

## 5. Historical Dataset Analysis

Source: Provided Attendee Dataset.xlsx.

Historical results as of April 20, 2025:

| Metric | Actual | Target |
|---|---:|---:|
| Identified external people | 3,625 | 3,600 |
| Registrations | 2,800 | 3,200 |
| Verified external visitors | 2,050 | 2,200 |
| Marketing spend | INR 274,000 | INR 300,000 |

Additional findings:

- Registered visitors: 1,925
- Unregistered walk-in visitors: 125
- Registration conversion rate: 77.24%
- Registered attendee show rate: 68.75%
- Overall cost per attendee: INR 133.66
- Remaining marketing budget: INR 26,000
- Attendance shortfall: 150 visitors

Historical records are deduplicated using identifiers. Only verified and admitted external visitors are counted as attendees.

Reported platform reach is not treated as unique audience reach.

## 6. Campaign Performance

| Campaign | Spend (INR) | Registered visitors | CPA (INR) |
|---|---:|---:|---:|
| Student Referrals | 19,000 | 275 | 69.09 |
| Organic Search | 14,000 | 195 | 71.79 |
| College Partnerships | 31,000 | 385 | 80.52 |
| Community Groups | 16,000 | 165 | 96.97 |
| Campus Ambassadors | 42,000 | 390 | 107.69 |
| Paid Social | 93,000 | 340 | 273.53 |
| Creator Partners | 59,000 | 175 | 337.14 |

Paid Social and Creator Partners accounted for approximately 55.5% of historical marketing expenditure but only 26.8% of campaign-attributed registered visitors.

This indicates an opportunity to test budget reallocation toward more cost-efficient acquisition channels.

Campaign attribution does not establish causality.

## 7. Growth Strategy

### Proposed Growth Targets

- Historical attendance: 2,050
- Base target: 2,638
- Stretch target: 3,200
- Base growth: 28.68%
- Stretch growth: 56.10%
- Marketing budget: INR 300,000
- Execution timeline: 8 weeks

### Quantitative Growth Model

| Strategy | Reach | Registrations | Expected visitors | Budget (INR) |
|---|---:|---:|---:|---:|
| Campus Ambassadors | 12,000 | 840 | 630 | 70,000 |
| College Partnerships | 8,000 | 800 | 680 | 65,000 |
| Student Referrals | 6,000 | 600 | 468 | 45,000 |
| Owned Discovery | 10,000 | 500 | 400 | 45,000 |
| Paid High-Intent Marketing | 40,000 | 600 | 360 | 75,000 |
| Total | 76,000 | 3,340 | 2,538 | 300,000 |

Expected walk-in visitors: 100.

Base attendance target:

2,538 + 100 = 2,638 visitors.

Expected cost per visitor:

300,000 / 2,638 = INR 113.72.

The stretch target assumes improved registration conversion and show rates within the same budget, capped at an assumed venue capacity of 3,200 unique external visitors.

These are planning estimates, not guaranteed outcomes.

## 8. Prioritization Framework

Campaigns are evaluated using a weighted scoring framework:

- Projected cost efficiency: 50%
- Historical evidence and confidence: 30%
- Execution feasibility: 20%

| Rank | Strategy | Score |
|---|---|---:|
| 1 | College Partnerships | 4.8 |
| 2 | Student Referrals | 4.8 |
| 3 | Campus Ambassadors | 3.8 |
| 4 | Owned Discovery | 3.7 |
| 5 | Paid High-Intent Marketing | 1.7 |

The tie between partnerships and referrals is resolved using projected visitor volume.

The recommended approach is to prioritize efficient channels and conduct small experiments before increasing investment in expensive acquisition channels.

Detailed experimentation thresholds are included in the three-slide strategy PDF.

## 9. Product Features

### Analytics Dashboard

- Historical date-based snapshots
- Registration and attendance funnel
- Targets versus actual performance
- Marketing budget monitoring
- Campaign-wise conversion rates
- Cost per attendee calculations
- Projected attendance
- Campaign recommendations

### Campaign Management

- Add and edit campaigns
- Assign campaign owners
- Update planned budgets
- Manage campaign status and deadlines
- Record simulated campaign results
- Automatically update dashboard metrics

### Task Management

- Create and assign tasks
- Track deadlines
- Update task status
- Save AI-generated action items after user confirmation
- Persist changes using SQLite

### AI Growth Copilot

The embedded AI assistant supports:

- Campaign performance comparison
- Growth bottleneck identification
- Budget allocation recommendations
- Attendance analysis
- Follow-up questions
- Missing information handling
- Task proposals with user confirmation

## 10. Technology Stack

| Technology | Purpose |
|---|---|
| Python | Backend and analytics |
| SQLite | Persistent local database |
| HTML | Frontend structure |
| CSS | User interface styling |
| JavaScript | Frontend interactions |
| Gemini 3.1 Flash-Lite | AI-powered analysis |
| GitHub | Version control |
| Render | Web application deployment |

The backend uses Python standard libraries and does not require additional Python packages.

## 11. System Architecture

User Interface
    |
    v
Python HTTP Server
    |
    +-- Analytics Engine
    |
    +-- Campaign Management
    |
    +-- Task Management
    |
    +-- SQLite Database
    |
    +-- AI Growth Copilot
            |
            +-- Current Database Snapshot
            |
            +-- Gemini API
            |
            +-- Local Analytical Fallback

The original historical dataset remains separate from simulated campaign adjustments.

Dashboard metrics are calculated from the selected historical snapshot and saved adjustments.

## 12. AI Implementation

The chatbot uses a data-grounded approach rather than relying exclusively on general model knowledge.

The backend:

1. Retrieves the selected database snapshot.
2. Calculates current campaign and funnel metrics.
3. Supplies aggregate metrics and conversation context to Gemini.
4. Generates recommendations using available evidence.
5. Proposes trackable tasks when requested.
6. Saves tasks only after user confirmation.

Selected numerical questions are answered directly using Python calculations.

Arbitrary AI-generated SQL execution was removed to improve reliability and avoid invalid database queries.

The Gemini model has not been fine-tuned on the dataset. Instead, it receives current calculated application data as context.

If the Gemini API is unavailable, the application uses a limited local analytical fallback.

## 13. Installation and Setup

Requirements:

- Python 3.10 or later
- Web browser
- Internet access for Gemini API

Open the FestGrowthAI directory.

Run:

    python app.py

For Windows:

    py app.py

Open:

    http://localhost:8000

No additional dependency installation is required.

## 14. Enable Gemini AI

Create an API key at:

https://aistudio.google.com/apikey

In Windows PowerShell:

    $env:GEMINI_API_KEY = Read-Host "Enter API key"
    py app.py

Default model:

    gemini-3.1-flash-lite

The model can be overridden using the GEMINI_MODEL environment variable.

Never commit or publicly share API keys.

## 15. Testing and Validation

The following functionality was tested during development:

| Test | Result |
|---|---|
| Historical dashboard calculations | Passed |
| Campaign efficiency comparison | Passed |
| Gemini API integration | Passed |
| Missing information handling | Passed |
| AI task proposal | Passed |
| Task confirmation and saving | Passed |
| Dynamic dashboard updates | Passed |
| Dynamic numerical chatbot responses | Passed |
| Live website access | Passed |
| Live Gemini responses | Passed |
| Complex AI calculation accuracy | Requires continued validation |

### Dynamic Data Test

A simulated adjustment was added to Student Referrals:

- Additional identified people: 100
- Additional registrations: 80
- Additional visitors: 60
- Additional spend: INR 5,000

Expected and observed updated results:

| Metric | Before | After |
|---|---:|---:|
| Identified people | 3,625 | 3,725 |
| Registrations | 2,800 | 2,880 |
| Visitors | 2,050 | 2,110 |
| Marketing spend | 274,000 | 279,000 |
| Remaining budget | 26,000 | 21,000 |

The chatbot's direct numerical analysis also returned the updated attendance shortfall of 90 visitors.

This verifies that selected analytical responses use current application data instead of fixed historical values.

## 16. Example Chatbot Questions

- Which campaign is the most cost-efficient and why?
- Why did we miss our attendance target?
- Which campaigns should we scale?
- How should we allocate the remaining marketing budget?
- How many additional attendees can we expect from this allocation?
- What is the average age of festival attendees?
- Create a task to improve student referrals.
- What is our current total attendance, remaining marketing budget, and attendance target shortfall?

## 17. Deployment

The application is deployed using Render.

Configuration:

- Runtime: Python
- Root directory: FestGrowthAI
- Build command: python -m py_compile app.py
- Start command: python app.py

The Gemini API key is configured as a deployment environment variable.

Live application:

https://festgrowth-ai.onrender.com

## 18. Assumptions and Limitations

- Audience sizes and future conversion rates are planning assumptions.
- Venue capacity requires independent validation.
- Historical attribution does not establish incremental causal impact.
- Future attendance projections are estimates.
- Gemini may occasionally produce incorrect calculations.
- Prompt rules reduce but do not eliminate factual errors.
- Gemini availability depends on API limits and service reliability.
- Local fallback supports limited analytical question patterns.
- AI analysis primarily uses aggregate snapshot data.
- Render free hosting may reset SQLite changes during restarts or redeployment.
- Local SQLite storage supports persistent changes when the database file is retained.
- Authentication and role-based access control are not implemented.
- The application is a functional assignment prototype, not a production-ready system.

## 19. AI Tools and Development Process

ChatGPT was used to assist with strategy development, code generation, debugging and documentation.

Google Gemini was integrated as the application's AI reasoning layer.

The application was run locally, deployed using Render and tested through multiple campaign analysis, task creation and dynamic data scenarios.

## 20. Data Sources

- RISA Labs Growth APM Assignment
- Provided Attendee Dataset.xlsx
- Historical CampusFest 2025 campaign records
- Explicitly identified future planning assumptions

Additional documentation:

- https://ai.google.dev/gemini-api/docs
- https://render.com/docs
- https://docs.python.org/3/library/sqlite3.html

## Author

Yadav Vijay Kapil

Electronics Engineering  
IIT (BHU) Varanasi

RISA Labs Growth APM Assignment
