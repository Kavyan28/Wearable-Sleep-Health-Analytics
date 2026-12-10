<div align="center">

# 🌙 The Night Run
### What wearable data can, and can't, tell us about sleep health

**A digital-health analytics project turning nearly 2,000 days and nights of wearable data into sleep insights for wearable companies, everyday users and elite athletes**

[![Live website](https://img.shields.io/badge/Live_website-wearables--sleep.vercel.app-8EDB3F?style=for-the-badge&logo=vercel&logoColor=white)](https://wearables-sleep.vercel.app)
[![Tableau dashboards](https://img.shields.io/badge/Tableau-12_dashboards-2978BE?style=for-the-badge&logo=tableau&logoColor=white)](https://public.tableau.com/views/BA777_Team10_12_Dashboards/Q1SleepTiming)
[![Notebook](https://img.shields.io/badge/Open_in-Colab-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=white)](https://colab.research.google.com/drive/1VR7vRtTpmSsN9LEm0d0A1THrryEKPNkM)

![BigQuery](https://img.shields.io/badge/Google_BigQuery-SQL-4285F4?logo=googlebigquery&logoColor=white)
![Python](https://img.shields.io/badge/Python-Jupyter-3776AB?logo=python&logoColor=white)
![Tableau](https://img.shields.io/badge/Tableau_Public-Dashboards-E97627?logo=tableau&logoColor=white)
![HTML/JS](https://img.shields.io/badge/Website-HTML%20%7C%20CSS%20%7C%20JS-46C6E5)

**BA777 · Boston University Questrom School of Business · Team 10**
Kavya · Emily · Melis · Kaiser · Vicky

<img src="images/website-hero.png" alt="The Night Run website landing page" width="100%">

</div>

---

## Table of contents
1. [Why sleep, why now](#why-sleep-why-now)
2. [At a glance](#at-a-glance)
3. [Key findings](#key-findings)
4. [Who this helps](#who-this-helps)
5. [The website](#the-website-the-night-run)
6. [Data and pipeline](#data-and-pipeline)
7. [Research questions](#research-questions-and-answers)
8. [Recommendations](#recommendations)
9. [Limitations](#limitations)
10. [Repository structure](#repository-structure)
11. [Reproduce the analysis](#reproduce-the-analysis)
12. [References](#references)

---

## Why sleep, why now

Sleep is one of the pillars of health. It shapes recovery, mood, focus and long-term health, and millions of people now track it every night on a wearable. Collecting the data is the easy part. The harder question for health-tech companies is **which signals are actually linked to sleep** and are worth turning into features, and which ones only look meaningful.

We set out to answer that. We cleaned and modeled two public wearable datasets, compared each person with **their own usual nights** so the results aren't just differences between people, and turned the findings into:

- 📊 **12 interactive Tableau dashboards**
- 🌐 **An interactive website**, *The Night Run*, that tells the story as a night-time run with checkpoints, live dashboards and a sleep simulator
- ✅ **A short list of features**, each rated *Build*, *Test* or *Don't build*

---

## At a glance

| | Everyday Fitbit users | Elite female footballers |
|---|:---:|:---:|
| **People** | 35 | 21 |
| **Data collected** | 2 months (2016) | 17 nights each |
| **Valid records** | 1,687 user-days | 302 nights |
| **Device** | Fitbit consumer tracker | Research-grade wrist sensor |
| **Average sleep** | 434 min (7h 14m) | 496 min (8h 16m) |
| **Nights reaching 7+ hours** | 56% | 85% |

<img src="images/groups.png" alt="Average sleep and share of 7+ hour nights by group" width="100%">

> The two devices define a night differently, so we compare the groups on **sleep length only**. Every other result compares people with themselves.

---

## Key findings

<img src="images/effects.png" alt="Within-person effects on sleep: match day -72 min, caffeine -52 min, workouts +9 min" width="100%">

| # | Finding | The number |
|:-:|---|---|
| 1 | 🏟️ **Big days cost sleep.** Match days were the largest effect we found. | **−72 min** of sleep, and sleep quality rated 0.57 points lower |
| 2 | ☕ **The amount of caffeine matters more than the timing.** Higher-than-usual caffeine days (217 mg vs. a usual 118 mg) cut sleep. | **−52 min**; 13 of 17 athletes slept less |
| 3 | 🌙 **Enough sleep isn't the same as good timing.** Athletes sleep over 8 hours, but late. | Average bedtime **23:17**; **37%** of nights start after midnight |
| 4 | 📝 **One morning question is enough.** After a short night, only self-rated sleep quality dropped; fatigue, soreness and grip strength barely moved. | **16 of 21** athletes rated their sleep lower |
| 5 | 🏃 **Harder workouts barely change sleep** for everyday users. | **+9 min**, no change in sleep efficiency |
| 6 | 📱 **Screen time showed no clear link** to broken-up sleep, the opposite of what we expected. | Results varied from athlete to athlete |

<img src="images/consistency.png" alt="Share of people for whom each effect held" width="100%">

> **Our rule for "build it":** a habit has to change sleep by at least **30 minutes** on average *and* move sleep in the same direction for at least **two-thirds of people**. Caffeine passes. Workouts don't.

---

## Who this helps

| Audience | How they can use it |
|---|---|
| 🏢 **Wearable and health-tech companies** | Decide which sleep features to build next, based on effect size and consistency instead of guesswork |
| 🙋 **Everyday users and patients** | Learn which daily habits actually move their sleep, like caffeine and late bedtimes, and which don't |
| ⚽ **Athletes and sports-medicine staff** | Plan recovery around match days, keep track of caffeine, and use one quick morning check-in instead of a long survey |
| 🔬 **Researchers and clinicians** | Reuse the cleaned BigQuery tables, data dictionary and within-person method as a template for wearable sleep studies |

---

## The website: *The Night Run*

**👉 [wearables-sleep.vercel.app](https://wearables-sleep.vercel.app)**

The website tells the story as a night-time run. As you scroll, a runner moves along a route, and each checkpoint is one finding with its live Tableau dashboard.

| Feature | What it does |
|---|---|
| ❤️ **Live ECG hero** | A heartbeat that reacts to your cursor; the 56 dots in the background are the 56 people in the data |
| 🕐 **24-hour sleep clock** | Hover around the clock to explore an average athlete night |
| 🗂️ **Interactive data model** | Click any of the 16 tables to trace its joins across the Fitbit and REST studies |
| 🗺️ **Scroll-driven route** | Five checkpoints, five findings, each with key numbers |
| 📊 **Embedded dashboards** | All five core Tableau dashboards run live inside the page |
| 🎛️ **Sleep simulator** | Set caffeine, type of day, workout and bedtime, and see the predicted night plus personal tips. Anything we didn't test is labeled *untested* |

<table>
<tr>
<td width="50%"><img src="images/website-erd.png" alt="Interactive data model"><p align="center"><sub>Interactive data model</sub></p></td>
<td width="50%"><img src="images/website-simulator.png" alt="Sleep simulator"><p align="center"><sub>"Build tomorrow night" sleep simulator</sub></p></td>
</tr>
</table>

---

## Data and pipeline

```mermaid
flowchart LR
    A["📦 Raw data<br/>52 CSV files<br/>~90 MB from Zenodo"] --> B["☁️ Google Cloud Storage"]
    B --> C["🧹 BigQuery SQL<br/>cleaning and validation"]
    C --> D["🗄️ 16 cleaned tables<br/>Fitbit + REST"]
    D --> E["🔍 9 research questions<br/>within-person analysis"]
    E --> F["📊 12 Tableau<br/>dashboards"]
    E --> G["📓 Jupyter / Colab<br/>notebook"]
    F --> H["🌐 The Night Run<br/>website"]
```

### Datasets

| Dataset | Who | What's inside | Source |
|---|---|---|---|
| **Crowd-sourced Fitbit data** (Furberg et al., 2016) | 35 everyday users, Mar–May 2016 | Daily activity, minute-level sleep, METs, heart rate, weight | [Zenodo 53894](https://zenodo.org/records/53894) · CC BY 4.0 |
| **REST** (Boeker et al., 2025) | 21 elite female footballers | Wrist-sensor sleep, morning surveys (sleep quality, fatigue, soreness, readiness), caffeine, screen time, grip strength, match days | [Zenodo 16937033](https://zenodo.org/records/16937033) · CC BY 4.0 |

### Data quality work

| Issue | What we did |
|---|---|
| Two Fitbit exports overlap on 4/12/2016 | Removed the partial day before stacking, so no day is counted twice |
| Most users had no daily rows before April | **Rebuilt 593 user-days** from hourly and minute-level data, flagged as rebuilt |
| Days the device wasn't worn (0 steps or 24h sedentary) | **Flagged 279 days (14%)** instead of deleting them |
| Dates stored as text | Parsed to real dates and times; every value converted |
| Caffeine logged as cups of coffee, tea, cola and espresso | Converted to **milligrams** so days can be compared |
| Screen time left blank on 158 nights | Kept as its own "None" group instead of guessing |
| ~1 million 30-second sensor readings | Rebuilt the timestamp for every reading |

---

## Research questions and answers

| Q | Question | Answer |
|:-:|---|---|
| Q1 | When do athletes sleep? | Bed at 23:17, up at 09:18; 37% of nights start after midnight |
| Q2 | Does caffeine *timing* affect sleep? | Not clearly. Evening caffeine pushed bedtime about 23 min later, but didn't shorten sleep |
| Q3 | Do athletes sleep more than everyday users? | Yes, about 1 hour more (496 vs. 434 min) |
| Q4 | Does self-rated sleep predict next-morning readiness? | Barely: a 0.01-point difference once sleep length is held equal |
| Q5 | Does screen time break up sleep? | No clear link, and the trend went the other way |
| Q6 | Do harder workouts buy more sleep? | About +9 min, with no change in efficiency |
| Q7 | Does caffeine *amount* affect sleep? | Yes: −52 min on higher-than-usual days; 13 of 17 athletes |
| Q8 | Do match days cut sleep? | Yes: −72 min, and sleep quality −0.57 |
| Q9 | Do more active minutes or calories change sleep? | Less than 5 min |

---

## Recommendations

| Feature | Verdict | Why |
|---|:-:|---|
| ☕ **Personal caffeine alert** that compares today's intake with the user's own usual level | 🟢 **Build / A-B test** | Large effect (−52 min) and consistent (76% of athletes) |
| 📅 **Schedule-aware sleep plan** for games, travel and deadlines | 🟢 **Build / A-B test** | Largest effect found (−72 min) |
| 🌙 **Bedtime consistency tracking** for people who already sleep enough | 🟡 **Test** | Duration isn't the problem; timing is |
| 📝 **One-question morning check-in** ("How well did you sleep?") | 🟡 **Test** | The one survey item that moved after a short night |
| 🏃 **"Work out more to sleep more" messaging** | 🔴 **Don't build** | Effect is only +9 min and inconsistent |
| 📱 **Screen-time sleep warnings** | 🔴 **Not yet** | No clear link; needs data on *when* screens are used |

---

## Limitations

- **Small samples.** 35 Fitbit users and 21 athletes; these are patterns to test, not proof.
- **Different devices.** Fitbit and the research sensor define sleep differently, so the groups are compared on sleep length only.
- **Specific populations.** The Fitbit data is from 2016 with unknown demographics, and REST covers only elite female athletes.
- **Observational data.** The results show associations, not cause and effect.

**Next steps:** run A/B tests of the caffeine alert and the schedule-aware plan, collect exact timing of caffeine and screen use, and repeat the analysis on a larger and more recent sample.

---

## Repository structure

```
📦 wearable-sleep-health-analytics
 ┣ 📓 A10_Wearable_Data_And_Sleep.ipynb   ← full analysis: data cleaning, SQL, 9 research questions
 ┣ 📂 images                              ← charts and website screenshots used in this README
 ┗ 📄 README.md
```

---

## Reproduce the analysis

1. Download both datasets from Zenodo ([Fitbit](https://zenodo.org/records/53894), [REST](https://zenodo.org/records/16937033)).
2. Upload the CSV files to a Google Cloud Storage bucket.
3. Create a BigQuery dataset named `athlete_health_data`.
4. Open the notebook in Google Colab, replace the project ID in the `%%bigquery` cells with your own, and run all cells.

---

## References

- Boeker, M., et al. (2025). *REST: Exploring sleep patterns and influencing factors in elite female football athletes* [Data set]. Simula Research Laboratory; Zenodo. https://doi.org/10.5281/zenodo.16937033
- Furberg, R., Brinton, J., Keating, M., & Ortiz, A. (2016). *Crowd-sourced Fitbit datasets 03.12.2016–05.12.2016* [Data set]. RTI International; Zenodo. https://doi.org/10.5281/zenodo.53894
- Drake, C., Roehrs, T., Shambroom, J., & Roth, T. (2013). Caffeine effects on sleep taken 0, 3, or 6 hours before going to bed. *Journal of Clinical Sleep Medicine, 9*(11), 1195–1200. https://doi.org/10.5664/jcsm.3170
- Chang, A.-M., Aeschbach, D., Duffy, J. F., & Czeisler, C. A. (2015). Evening use of light-emitting eReaders negatively affects sleep, circadian timing, and next-morning alertness. *PNAS, 112*(4), 1232–1237. https://doi.org/10.1073/pnas.1418490112
- Driller, M. W., Mah, C. D., & Halson, S. L. (2018). Development of the athlete sleep behavior questionnaire. *Sleep Science, 11*(1), 37–44. https://doi.org/10.5935/1984-0063.20180009

The full reference list and a generative AI disclosure are in the notebook (Sections 7 and 8).

---

<div align="center">
<sub>Built by Team 10 · BA777 Business Analytics Toolbox · Boston University Questrom School of Business · Fall 2026</sub>
</div>
