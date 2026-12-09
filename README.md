> **Learning-Program-Management:** resources for self-guided learning about program management concepts and tools.

# Program Management and HR Track: running the team like a team

Back to [Home](https://github.com/Koolaupoko-FTC/Learning-Java/wiki/Home) · [Roadmap](https://github.com/Koolaupoko-FTC/Learning-Java/wiki/Roadmap) · [Learning Resources](https://github.com/Koolaupoko-FTC/Learning-Java/wiki/Learning-Resources) · Related: [Team Roster and Skills Matrix](https://github.com/Koolaupoko-FTC/Learning-Java/wiki/Team-Roster-and-Skills-Matrix)

📖 **Wiki:** [Program Management and HR Track in the team wiki](https://github.com/Koolaupoko-FTC/Learning-Java/wiki/Program-Management-and-HR-Track) · [Wiki home](https://github.com/Koolaupoko-FTC/Learning-Java/wiki)

> Draft v1. Built from the Roadmap outline (Tracks 4 and 5). Levels, units and drills are proposals. Adjust them after the first few meetings.

## Why this track exists
- The two veterans are buried in tech debt and graduate in ~18 months (**bus factor = 2**). Most of what keeps a team alive is organisation, not code: who's doing what, what's blocked, who learns from whom.
- FTC judging rewards it: the **15-page Engineering Portfolio** is built from the team's own log, plan and decisions.
- These are real-world skills (planning, running a meeting, giving feedback) that every student can practise, including those who never touch the code or CAD.

## Levels
| Level | Can do | Check-off |
|---|---|---|
| Apprentice | Keeps one card up to date on the board; gives a clear stand-up (did / doing / blocked); writes a log entry | Two meetings in a row with an up-to-date card and a log entry |
| Contributor | Breaks a subsystem into one-meeting tasks; runs stand-up; scribes a meeting; runs a retro | Ran stand-up and one retro; their task breakdown is used on the board |
| Owner | Plans a phase (milestones + dates); keeps the tech-debt budget visible; uses the parts/motor logs to plan replacements; owns a portfolio section; onboards a new student | A newcomer finishes the "first 3 meetings" checklist with them; their portfolio section is accepted |

## Units and drills
| Unit | Topic | What it looks like for teens | Drill (artifact) |
|---|---|---|---|
| 1 | Work breakdown | Robot → subsystems → tasks small enough to finish in one meeting | Break one subsystem into ≥ 8 cards, each with a "done when" line |
| 2 | Kanban board | GitHub Projects (or Trello): To Do / Doing / Review / Done; **one card per person in "Doing"** | Set up or tidy a column; move your own card for two meetings |
| 3 | Stand-up | 5 min at the start of each meeting: did / doing / blocked | Run stand-up for one meeting, on time |
| 4 | Tech-debt budget | ~20% of veteran time goes to paying down debt, and it shows on the board with a `tech-debt` label | Interview a veteran; turn three pieces of debt into cards |
| 5 | Documentation | A rotating scribe keeps a running log, later distilled into the **15-page Engineering Portfolio** | Scribe one meeting; draft one portfolio paragraph from the log |
| 6 | Retros | After each competition or milestone: keep / drop / try | Facilitate a 15-minute retro; post results to the log |
| 7 | Version control as teamwork | Branches + pull requests for code; Versions + Branches in Onshape. Same idea, taught together | Review one pull request or Onshape branch with a kind, specific comment |
| 8 | Parts, hours and motor health | Every major part has an ID label; the team logs when it was bought, where it's installed, and how many hours it has run. Motors get tested and matched | Label 5 parts, log them, and run the motor health test ([drill 3.7](https://github.com/Koolaupoko-FTC/Learning-Java/tree/main/drills/L3-structure-sensors#37-motor-health-test)) on the drivetrain |

## Parts, hours and motor health
**Why:** right now nobody can answer "how old is this motor?", "how many hours are on these wheels?" or "why does the robot pull left?". A simple log answers all three, gives the portfolio real engineering data, and turns "it feels slow" into a measured decision.

**What to track** (templates in [`templates/`](templates/)):
| Log | One row per | Who fills it in | Template |
|---|---|---|---|
| Parts inventory | physical part (motor, servo, wheel, gearbox, battery, hub) | whoever unpacks the order | [`parts-inventory.csv`](templates/parts-inventory.csv) |
| Deployment log | time a part is installed somewhere | whoever installs or removes it | [`deployment-log.csv`](templates/deployment-log.csv) |
| Usage log | meeting or event where the robot ran | the meeting scribe (unit 5) | [`usage-log.csv`](templates/usage-log.csv) |
| Motor test log | motor test run | the tester | [`motor-tests.csv`](templates/motor-tests.csv) |

**How it fits together**
1. **Label every major part** with an ID: `MOT-001` (motor), `SRV-` (servo), `WHL-` (wheel), `GBX-` (gearbox/gear set), `BAT-` (battery), `HUB-` (Control/Expansion Hub). Label maker or paint pen on the housing.
2. **Bought** → a row in the inventory (date, vendor, cost). This also feeds the portfolio's budget section.
3. **Installed / removed** → a row in the deployment log with a location code like `DT-FL` (drivetrain front-left), matching the CAD naming (`SUBSYSTEM-PartName`).
4. **Robot ran** → the scribe logs minutes of run time per meeting/event. Hours per part are *calculated* from the deployment and usage logs, so nobody has to track each part by hand (formula in the templates README).
5. **Motors tested** → every few weeks and before each competition, run the motor health test ([drill 3.7](https://github.com/Koolaupoko-FTC/Learning-Java/tree/main/drills/L3-structure-sensors#37-motor-health-test)) with the robot on blocks. Each test row records speed at 12 V and current draw.

**Using the motor data**
- **Trend:** a motor that gets slower or draws more current over time is wearing out. Suggested rule (**TBD**, tune with data): bench a motor whose speed is >10% below its first test, or >10% below the team median for that motor type.
- **Matching:** pair motors with the closest speeds on the same drivetrain side or mechanism (e.g. two lift motors), so the robot drives straighter and the lift stays level. The test OpMode suggests pairs automatically.
- **Honest limits:** a no-load test is a health check, not true power output. Owner extension: a load test (same weight, same spool, time the lift) to compare power under load.

**Learn more** (mentor-preview before assigning; view counts approximate)
| Mode | Resource | Level | Why |
|---|---|---|---|
| 🎬 | [Intro to Motors: Speed-Torque Curve](https://www.youtube.com/watch?v=lIy8C_yAZ3A), This is Automation (~18K views) | Apprentice | What "free speed", "stall torque" and "free current" mean, the numbers the motor test measures |
| 📖 | gm0 [Motor Guide](https://gm0.org/en/latest/docs/power-and-electronics/motor-guide/index.html) and [Choosing a Motor](https://gm0.org/en/latest/docs/power-and-electronics/motor-guide/choosing-motor.html) | Apprentice | The FTC motors the team actually uses, and how gear ratio trades speed for torque |
| 📖 | FTC Docs Tech Tips: [Battery Care, Charging, and Fuses](https://ftc-docs.firstinspires.org/en/latest/tech_tips/tech-tips/tech-tip-battery-care/tech-tip-battery-care.html) and [What Makes Battery Voltage Sag?](https://ftc-docs.firstinspires.org/en/latest/tech_tips/tech-tips/tech-tip-battery-voltage-sag/tech-tip-battery-voltage-sag.html) | Apprentice | Why batteries get `BAT-` labels too, and why the test corrects speed to 12 V |
| 🎮 | Spectrum 3847 [Motors and Power](https://spectrum3847.org/training/motors/), interactive course (~30 min, FRC examples) | Contributor | Torque, current, power and efficiency curves; what the battery can actually deliver |
| 📖 | FIRST Compendium [Motors](https://frcdoneright.github.io/FIRSTCompendium/motion/motors): table of free speed, free current and stall data from VEX dyno tests | Contributor | Shows that published specs come from *measured* tests, the same idea as our log, done with a dyno |
| 📖 | CTR Electronics [Motor Testing Lab: Testing Methodology](https://motors.ctr-electronics.com/dyno/) | Owner | How professionals test motors (torque sensor, regulated 12 V, braking load); a model for designing our own load test |
| 🎬 | [The DC motor speed-torque plane](https://www.youtube.com/watch?v=KmnztbTCvxM), Kevin Lynch, Northwestern Robotics | Owner | The motor equation behind the curve (algebra level) |
| 🔧 | Google Sheets help: [SUMIFS](https://support.google.com/docs/answer/3238496) | Contributor | The formula that turns the usage log into hours per part |
| 🔧 | [FIMS](https://fra-fims.vercel.app/), inventory app for robotics teams (labels, scanning, vendors) | Owner | An option if the spreadsheet outgrows itself. **Not evaluated**: check cost and data ownership first |

## HR (teen-sized)
| Topic | Practice |
|---|---|
| Roles and ownership | A skills matrix (who can do what, at what level) and named subsystem owners, plus a "sim owner". See [Team Roster and Skills Matrix](https://github.com/Koolaupoko-FTC/Learning-Java/wiki/Team-Roster-and-Skills-Matrix) |
| Onboarding | A written "first 3 meetings" checklist (below), so newcomers don't depend on a veteran's time |
| Succession | Each junior names and trains one successor before graduating; target bus factor ≥ 2 per subsystem |
| Feedback | Simple, kind, specific. Code and design reviews practise this every week |
| Conflict | Disagree about the design, not the person. Mentor is tie-breaker. Record decisions in the decision log |
| Recognition | Shout-outs at stand-up; credit in the portfolio |
| Youth protection | Mentors follow the FIRST Youth Protection Program rules |

## Templates

### Stand-up (5 min, everyone standing)
```
Name:
Did (since last meeting):
Doing (today, one card):
Blocked by:
```

### Retro (15 min)
| Keep (worked) | Drop (didn't work) | Try (next time) |
|---|---|---|
| | | |

Finish with one owner per "Try" item, added to the board as a card.

### Decision log entry
```
Date:
Decision:
Options considered:
Why we chose this:
Who decided:  (owner / team vote / mentor tie-break)
```

### "First 3 meetings" onboarding checklist
- [ ] **Meeting 1:** accounts (GitHub org invite, Onshape team), meet your buddy, read [Home](https://github.com/Koolaupoko-FTC/Learning-Java/wiki/Home) and [Roadmap](https://github.com/Koolaupoko-FTC/Learning-Java/wiki/Roadmap), pick a first track
- [ ] **Meeting 1:** first card on the board; first stand-up
- [ ] **Meeting 2:** first drill in your track ([Coding Drills](https://github.com/Koolaupoko-FTC/Learning-Java/wiki/Coding-Drills) L0 or the first [CAD Track](https://github.com/Koolaupoko-FTC/Learning-Java/wiki/CAD-Track) drill)
- [ ] **Meeting 2:** shadow the scribe for one meeting
- [ ] **Meeting 3:** finish the drill and get it checked off; add yourself to the skills matrix
- [ ] **Meeting 3:** say one thing to keep/drop/try about onboarding (it improves this list)

## Resources
| Mode | Resource |
|---|---|
| 📖 | gm0 *Being a Team → Team Organization* |
| 📖 | FIRST Resource Library: Team Management resources, FTC Mentor Manual |
| 📖 | **Engineering Portfolio Library** (community archive of award-winning portfolios) |
| 🎬 | REV Robotics YouTube: engineering portfolio videos; r/FTC "Portfolio Workshop" posts |
| 🔧 | Run the team's own Kanban board and stand-ups |

More in [Learning Resources](https://github.com/Koolaupoko-FTC/Learning-Java/wiki/Learning-Resources).

## TBD
- [ ] Pick where the logs live (one Google Sheet with four tabs is the default suggestion) and buy labels
- [ ] Label existing parts and run a first motor test to get baseline numbers
- [ ] Pick the board tool (GitHub Projects in the Koolaupoko-FTC org is the default suggestion)
- [ ] Skills-matrix template → [Team Roster and Skills Matrix](https://github.com/Koolaupoko-FTC/Learning-Java/wiki/Team-Roster-and-Skills-Matrix)
- [ ] Short teen-friendly videos on Kanban/Scrum, giving feedback, and running a retro
- [ ] Meeting cadence and length (affects the stand-up/retro timing above)
