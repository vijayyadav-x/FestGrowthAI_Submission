# FestGrowth AI — RISA Labs Growth APM Assignment
**Candidate:** Yadav Vijay Kapil | **Challenge A:** Attendee Growth | **City:** Bengaluru

## Run the working demo
Requires Python 3.10+; no third-party Python packages are necessary. Extract the ZIP, open a terminal in the FestGrowthAI folder and run `python app.py` (Windows: `py app.py` if needed). Open http://localhost:8000. Stop the server with Ctrl+C. The app creates `workspace.sqlite` from `source.sqlite` on first launch; edits survive restarts. Keep `source.sqlite` and the original workbook unchanged. To reset the demo, stop the server and delete only `workspace.sqlite`.

### Enable the optional Gemini-powered analyst
Create your own Gemini API key in Google AI Studio (https://aistudio.google.com/apikey). Never commit or share the key. In Windows PowerShell:
```powershell
$env:GEMINI_API_KEY="YOUR_KEY"
python app.py
```
On macOS/Linux: `export GEMINI_API_KEY='YOUR_KEY'` before running. Default model is `gemini-2.5-flash`; override with `GEMINI_MODEL` if needed. The app works without a key with a limited, data-driven local analytical copilot. The Gemini integration requires internet access and a valid API key; it has not been live-tested here. It receives aggregate snapshot context and can request read-only SQL calculations. Do not put sensitive information in tasks, notes or questions.

## Strategy and research
Source: original supplied `Attendee Dataset.xlsx` (included), historical CampusFest 2025. No external population research was conducted. Bengaluru was selected as a planning assumption because of college/student networks and potential campus club access; the audience sizes, venue capacity, future channel conversion rates, team allocation and experiment thresholds are hypotheses to validate, not measured Bengaluru facts. Assume eight weeks, two-day event, ₹300,000 maximum marketing spend, 3,200 unique external visitor capacity, 1,800 concurrent capacity pending venue approval.

### Historical calculation (as of 20 April 2025)
Deduplicate stable person IDs, registration IDs, daily activity IDs, and check-in event IDs; filter external people; attendance requires admitted + verified check-in and counts each person once. Registered visitors use registration campaign attribution; identified people use first campaign. Reported reach sums daily platform figures and is **not unique**. Walk-ins are verified external attendees without a registration in the selected snapshot. Latest effective registration status gives confirmed counts. Raw workbook is retained for testing; imported tables are in SQLite.

- Identified: 3,625 / 3,600; registrations: 2,800 / 3,200; verified visitors: 2,050 / 2,200; spend: ₹274,000 / ₹300,000.
- Registered visitors 1,925 + unregistered 125 = 2,050. Show rate = 1,925 / 2,800 = 68.75%; conversion = 2,800 / 3,625 = 77.24%; blended CPA = ₹274,000 / 2,050 = ₹133.66.
- Campaign historical registered visitor CPA: referrals ₹19,000/275 = ₹69.09; organic ₹14,000/195 = ₹71.79; partnerships ₹31,000/385 = ₹80.52; community ₹16,000/165 = ₹96.97; ambassadors ₹42,000/390 = ₹107.69; paid ₹93,000/340 = ₹273.53; creators ₹59,000/175 = ₹337.14.
- Paid + creator spend ₹152,000 (55.5% of spend) for 515 registered visitors (26.8% of attributed registered visitors). Attribution is not causal lift.

### Future funnel (planning model, non-overlapping audience allocations)
| Route | Reach | Registration rate | Registrations | Show rate | Visitors | Budget |
|---|---:|---:|---:|---:|---:|---:|
| Ambassadors | 12000 | 7% | 840 | 75% | 630 | 70000 |
| Partnerships | 8000 | 10% | 800 | 85% | 680 | 65000 |
| Referrals | 6000 | 10% | 600 | 78% | 468 | 45000 |
| Owned discovery | 10000 | 5% | 500 | 80% | 400 | 45000 |
| Paid high intent | 40000 | 1.5% | 600 | 60% | 360 | 75000 |
| Total | 76000 | 4.39% | 3340 | 76.0% | 2538 | 300000 |
Plus 100 walk-ins = 2,638 unique visitors, +28.68% over historical; budget/visitor ₹113.72. Stretch registrations +20% on all routes except partnerships +15%; revised show rates 80/88/82/84/65% in table order. Expected registered visitors 3,178.4 plus 100 walk-ins = 3,278.4; cap at 3,200 (+56.10% historical). Stretch assumes improved efficiency within the same budget, not guaranteed. Base route CPA is budget/attributed registered visitors; paid is a spending ceiling pending a ₹15k pilot. Prevent overlap via unique IDs, exclusive cohort assignments and referral-code dedup. Net attributed contributions vs matched historical routes: +240, +295, +193, +40 (organic + community), −155 (paid + creators) = +613. Walk-ins −25; overall +588.

### Prioritization
Weighted ordinal judgment: 50% projected cost efficiency, 30% historical evidence/confidence, 20% feasibility. Five-point scoring is a decision aid, not a measured outcome. Partnerships (5,5,4 = 4.8); referrals (5,5,4 = 4.8); ambassadors (4,4,3 = 3.8); owned discovery (4,3,4 = 3.7); paid (1,2,3 = 1.7). Tie broken by projected visitor volume. Score efficiency based on approximate cost/visitor bands (≤₹100:5; ₹101–125:4; ₹126–150:3; ₹151–200:2; >₹200:1). Historical confidence and feasibility are qualitative; lower confidence for paid due to proposed narrower targeting, owned due to combined routes. See strategy PDF for experiment gates and execution plan. Protect capacity and consent; use randomized holdouts wherever feasible to measure incremental lift.

## Demo walkthrough
1. Open Overview and select 2025-04-20 for final historical results. Move the date to 2025-04-01 to see a pre-event snapshot; actual attendance is zero before event, and projection is illustrative.
2. Open campaign view; compare referrals and creator partners. Review spend, show rates and cost per visitor.
3. Ask analyst: `Which campaign should we scale?` Then `Compare Student Referrals and Creator Partners`. Ask `What is the gender distribution?` to verify that missing evidence is acknowledged.
4. Ask `Create a task for Student Referrals`; review proposed task, adjust owner/deadline if needed, and confirm. Open Tasks and change status.
5. Open data controls and save a simulated adjustment on 2025-04-20 for Student Referrals: +100 identified, +70 registered, +50 attended, ₹5,000 spend. Overview should update to 3,725 identified, 2,870 registered, 2,100 visitors and ₹279,000 spend. Referral CPA becomes ₹24,000/325 = ₹73.85. Ask analyst again, then restart to verify persistence. Reset afterward if desired.

## Implementation, testing and limitations
Python standard library HTTP server, SQLite, HTML/CSS/JavaScript, optional Gemini API. No dependency installation or build step. AI-assisted implementation and strategy drafting; candidate should run and verify before submitting. Historical data and simulated adjustments are distinct; the latter represent additional disjoint cohorts, not edits to raw rows. Campaign plan budgets are editable management allocations, not actual spend. Target changes and simulated adjustments update the selected date's metrics. Historical pre-event projection uses a fixed 68.75% registered show-rate assumption plus 100 walk-ins; it is not a trained predictive model and uses historical final outcomes as a planning assumption. General dashboard decision labels use simple generic CPA/show-rate rules and are not identical to all five future experiment gates in the PDF. No authentication, multi-user permissions, production hosting, real-time integrations, or causal measurement. Local fallback supports common analytics intents, limited follow-ups and task suggestions; it cannot handle arbitrary questions. Gemini is optional and unverified with a live API key; model-generated SQL and conclusions need review. There is no model training/fine-tuning: the analyst is grounded using live aggregate data and SQL. External public deployment needs authentication/security review and persistent storage; do not publicly publish the workbook without permission. For submission, provide a screen-recorded local demo or deploy privately with persistent storage. `localhost` alone is not an accessible reviewer link.
