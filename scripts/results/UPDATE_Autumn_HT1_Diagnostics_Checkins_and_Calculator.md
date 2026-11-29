# Four Autumn HT1 diagnostics and check-ins, and the new calculator keys, in one update

**For:** Gerry · **Takes:** about 45 minutes (most of it is copying and pasting) · **Prepared:** 29 November 2026

## What changes
**Four more units now have a diagnostic and a Unit Check-in**, so every Autumn and Spring unit for Years 9 and 10 is covered:

| Unit | Diagnostic | Unit Check-in |
|---|---|---|
| Straight Lines and Connected Representations (Intermediate) | The Cable Car Station · `?page=cablecar` | Return to the Cable Car Station · `?page=return-cablecar` |
| Introduction to Trigonometry (Intermediate) | The Climbing Centre · `?page=climbingcentre` | Return to the Climbing Centre · `?page=return-climbingcentre` |
| 2D and 3D Shapes (Foundations) | The Packaging Factory · `?page=packagingfactory` | Return to the Packaging Factory · `?page=return-packagingfactory` |
| Accuracy, Powers and Scale, and Pythagorean Theorem (Foundations, shared) | The Science Museum · `?page=sciencemuseum` | Return to the Science Museum · `?page=return-sciencemuseum` |

**The calculator has a new top row: π, x², xʸ and ×10ⁿ.** The lessons already have it. This update gives it to every diagnostic and check-in as well, which is why the existing pages are replaced too. Nothing else about them changes: answers are saved exactly as before, and the calculator still rests in the same locks.

## Steps
1. Open the **NEO Maths results service** script project, signed in to your NEO account.
2. **Add the eight new pages.** For each one: click **+ ▸ HTML** next to **Files** and type the name exactly as shown (no `.html`). Open its link in a new tab, copy all of it (⌘A, then ⌘C), click the new file in the project, select everything (⌘A), paste (⌘V) and save (⌘S).

| File in the project | Copy from |
|---|---|
| CableCar | https://raw.githubusercontent.com/nudgeeducation/neo-maths/main/scripts/results/CableCar.html |
| ClimbingCentre | https://raw.githubusercontent.com/nudgeeducation/neo-maths/main/scripts/results/ClimbingCentre.html |
| PackagingFactory | https://raw.githubusercontent.com/nudgeeducation/neo-maths/main/scripts/results/PackagingFactory.html |
| ScienceMuseum | https://raw.githubusercontent.com/nudgeeducation/neo-maths/main/scripts/results/ScienceMuseum.html |
| CableCarReturn | https://raw.githubusercontent.com/nudgeeducation/neo-maths/main/scripts/results/CableCarReturn.html |
| ClimbingCentreReturn | https://raw.githubusercontent.com/nudgeeducation/neo-maths/main/scripts/results/ClimbingCentreReturn.html |
| PackagingFactoryReturn | https://raw.githubusercontent.com/nudgeeducation/neo-maths/main/scripts/results/PackagingFactoryReturn.html |
| ScienceMuseumReturn | https://raw.githubusercontent.com/nudgeeducation/neo-maths/main/scripts/results/ScienceMuseumReturn.html |

3. **Replace the twenty-four existing pages** in the same way (they are already in the project: click each, select everything, paste the new version, save). This gives them the new calculator keys.

| File in the project | Copy from |
|---|---|
| Observatory | https://raw.githubusercontent.com/nudgeeducation/neo-maths/main/scripts/results/Observatory.html |
| WalledGarden | https://raw.githubusercontent.com/nudgeeducation/neo-maths/main/scripts/results/WalledGarden.html |
| Workshop | https://raw.githubusercontent.com/nudgeeducation/neo-maths/main/scripts/results/Workshop.html |
| Lighthouse | https://raw.githubusercontent.com/nudgeeducation/neo-maths/main/scripts/results/Lighthouse.html |
| CountingHouse | https://raw.githubusercontent.com/nudgeeducation/neo-maths/main/scripts/results/CountingHouse.html |
| Studio | https://raw.githubusercontent.com/nudgeeducation/neo-maths/main/scripts/results/Studio.html |
| MarketHall | https://raw.githubusercontent.com/nudgeeducation/neo-maths/main/scripts/results/MarketHall.html |
| SortingOffice | https://raw.githubusercontent.com/nudgeeducation/neo-maths/main/scripts/results/SortingOffice.html |
| AnimationStudio | https://raw.githubusercontent.com/nudgeeducation/neo-maths/main/scripts/results/AnimationStudio.html |
| ClockTower | https://raw.githubusercontent.com/nudgeeducation/neo-maths/main/scripts/results/ClockTower.html |
| RailwayJunction | https://raw.githubusercontent.com/nudgeeducation/neo-maths/main/scripts/results/RailwayJunction.html |
| SkatePark | https://raw.githubusercontent.com/nudgeeducation/neo-maths/main/scripts/results/SkatePark.html |
| SurveyorsCamp | https://raw.githubusercontent.com/nudgeeducation/neo-maths/main/scripts/results/SurveyorsCamp.html |
| ObservatoryReturn | https://raw.githubusercontent.com/nudgeeducation/neo-maths/main/scripts/results/ObservatoryReturn.html |
| WalledGardenReturn | https://raw.githubusercontent.com/nudgeeducation/neo-maths/main/scripts/results/WalledGardenReturn.html |
| WorkshopReturn | https://raw.githubusercontent.com/nudgeeducation/neo-maths/main/scripts/results/WorkshopReturn.html |
| LighthouseReturn | https://raw.githubusercontent.com/nudgeeducation/neo-maths/main/scripts/results/LighthouseReturn.html |
| MarketHallReturn | https://raw.githubusercontent.com/nudgeeducation/neo-maths/main/scripts/results/MarketHallReturn.html |
| SortingOfficeReturn | https://raw.githubusercontent.com/nudgeeducation/neo-maths/main/scripts/results/SortingOfficeReturn.html |
| AnimationStudioReturn | https://raw.githubusercontent.com/nudgeeducation/neo-maths/main/scripts/results/AnimationStudioReturn.html |
| ClockTowerReturn | https://raw.githubusercontent.com/nudgeeducation/neo-maths/main/scripts/results/ClockTowerReturn.html |
| RailwayJunctionReturn | https://raw.githubusercontent.com/nudgeeducation/neo-maths/main/scripts/results/RailwayJunctionReturn.html |
| SkateParkReturn | https://raw.githubusercontent.com/nudgeeducation/neo-maths/main/scripts/results/SkateParkReturn.html |
| SurveyorsCampReturn | https://raw.githubusercontent.com/nudgeeducation/neo-maths/main/scripts/results/SurveyorsCampReturn.html |

4. **Update Code.gs:** open https://raw.githubusercontent.com/nudgeeducation/neo-maths/main/scripts/results/Code.gs, copy all of it, click **Code.gs** in the project, select everything, paste and save.
5. **Deploy:** Deploy ▸ Manage deployments ▸ the pencil icon ▸ Version: New version ▸ Deploy. The web address stays the same.
6. **Check the calculator:** open the address ending `?page=sciencemuseum`, step inside and go to the last gallery, the Bridge Gallery (use the side passages to move on quickly, or Flat view). Press **🧮 Calculator**: the top row should show **π, x², xʸ, ×10ⁿ**. Type **π × 5²** and press **=**: it should show **78.539816**.
7. **Check one check-in:** open the address ending `?page=return-cablecar` and walk through it. At the end it should say **Saved to your learner record ✓**, and the educator dashboard should list it under *Unit Check-ins* for Straight Lines. (Use the **Educator dashboard** button in the top bar.) If you test with your own account, confirm and then **Clear** any label.

## For learners
Kirstin's Classroom update (folder 07, *Classroom Posts Instructions*) now includes these four units too: one run adds 18 posts to the Foundation course and 16 to the Intermediate course. It should come after this install, so that the links in the posts already work.
