# Four Autumn diagnostics and their Unit Check-ins, in one update

**For:** Gerry · **Takes:** about 20 minutes · **Prepared:** 29 November 2026

## What changes
The four Autumn Half-Term 2 units now each have a diagnostic expedition and a Unit Check-in, built from the same template as the Spring ones:

| Unit | Diagnostic | Unit Check-in |
|---|---|---|
| Circle Theorems (Intermediate) | The Clock Tower · `?page=clocktower` | Return to the Clock Tower · `?page=return-clocktower` |
| Equations, Inequalities and Simultaneous Relationships (Intermediate) | The Railway Junction · `?page=railwayjunction` | Return to the Railway Junction · `?page=return-railwayjunction` |
| Quadratics (Foundations) | The Skate Park · `?page=skatepark` | Return to the Skate Park · `?page=return-skatepark` |
| Constructions, Loci and Bearings (Foundations) | The Surveyor's Camp · `?page=surveyorscamp` | Return to the Surveyor's Camp · `?page=return-surveyorscamp` |

Each has the Scratchpad and the calculator, saves to the learner record exactly as the others do, and appears in the passport and the educator dashboard. The two Intermediate check-ins end with the optional Exam Corner. Nothing else in the service changes: Passport and Educator stay as they are.

## Steps
1. Open the **NEO Maths results service** script project, signed in to your NEO account.
2. **Add the eight new pages.** For each file in the table: click **+ ▸ HTML** next to **Files** and type the name exactly as shown (no `.html`). Then open its link in a new tab, copy all of it (⌘A, then ⌘C), click the new file in the project, select everything (⌘A), paste (⌘V) and save (⌘S).

| File in the project | Copy from |
|---|---|
| ClockTower | https://raw.githubusercontent.com/nudgeeducation/neo-maths/main/scripts/results/ClockTower.html |
| ClockTowerReturn | https://raw.githubusercontent.com/nudgeeducation/neo-maths/main/scripts/results/ClockTowerReturn.html |
| RailwayJunction | https://raw.githubusercontent.com/nudgeeducation/neo-maths/main/scripts/results/RailwayJunction.html |
| RailwayJunctionReturn | https://raw.githubusercontent.com/nudgeeducation/neo-maths/main/scripts/results/RailwayJunctionReturn.html |
| SkatePark | https://raw.githubusercontent.com/nudgeeducation/neo-maths/main/scripts/results/SkatePark.html |
| SkateParkReturn | https://raw.githubusercontent.com/nudgeeducation/neo-maths/main/scripts/results/SkateParkReturn.html |
| SurveyorsCamp | https://raw.githubusercontent.com/nudgeeducation/neo-maths/main/scripts/results/SurveyorsCamp.html |
| SurveyorsCampReturn | https://raw.githubusercontent.com/nudgeeducation/neo-maths/main/scripts/results/SurveyorsCampReturn.html |

3. **Update Code.gs** (so the four new diagnostics and check-ins are listed): open https://raw.githubusercontent.com/nudgeeducation/neo-maths/main/scripts/results/Code.gs, copy all of it, click **Code.gs** in the project, select everything, paste and save.
4. **Deploy:** Deploy ▸ Manage deployments ▸ the pencil icon ▸ Version: New version ▸ Deploy. The web address stays the same.
5. **Check one diagnostic:** open the address ending **?page=clocktower**, step inside and look at the first lock: a clock face with a red line across it. The bottom of the floor plan should say "Clock Tower v0.1".
6. **Check one check-in:** open the address ending **?page=return-skatepark** and walk through it. At the end, the floor plan should say **Saved to your learner record ✓**, and the educator dashboard (**?page=educator**) should show it under *Unit Check-ins* for Quadratics. If you test with your own account, confirm and then **Clear** any label, or delete your test rows from the CheckIns and Labels tabs.

## For learners
The Classroom update for Kirstin (folder 07, *Classroom Posts Instructions*) now includes these four units too: each gets a "Start here" post and a "Unit Check-in" post, in the same single run. Kirstin's install should come after this one, so that the links in the posts already work.
