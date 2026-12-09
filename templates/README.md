# Parts and hours templates

[← Program Management and HR Track](../) · [Team wiki](https://github.com/Koolaupoko-FTC/Learning-Java/wiki/Program-Management-and-HR-Track)

Four logs that answer "how old is this part?", "how many hours are on it?" and "is this motor still healthy?". Each CSV has a header row plus example rows marked `example row: delete`.

| File | One row per | Filled in by |
|---|---|---|
| [`parts-inventory.csv`](parts-inventory.csv) | physical part, with its ID label | whoever unpacks the order |
| [`deployment-log.csv`](deployment-log.csv) | time a part is installed (leave `removed_date` blank while it's on the robot) | whoever installs/removes it |
| [`usage-log.csv`](usage-log.csv) | meeting or event where the robot ran | the meeting scribe |
| [`motor-tests.csv`](motor-tests.csv) | motor test run ([drill 3.7](https://github.com/Koolaupoko-FTC/Learning-Java/tree/main/drills/L3-structure-sensors#37-motor-health-test)) | the tester |

## Set up (Google Sheets, ~10 minutes)
1. Create one spreadsheet, e.g. **Koolaupoko FTC Parts Log**, in the team's shared drive.
2. For each CSV: **File → Import → Upload**, choose *Insert new sheet(s)*. Rename the tabs **Inventory**, **Deployments**, **Usage**, **MotorTests**.
3. Format the date columns as dates (Format → Number → Date). Use `YYYY-MM-DD` when typing.

## Hours on each part (calculated, not hand-tracked)
On the **Deployments** tab, add a column `hours` (column H) and put this in `H2`, then fill down:
```
=SUMIFS(Usage!D:D, Usage!B:B, D2, Usage!A:A, ">="&B2, Usage!A:A, "<="&IF(C2="", TODAY(), C2)) / 60
```
It adds up the robot's run minutes while that part was installed on that robot.

On the **Inventory** tab, add `total_hours` (column L) and put this in `L2`:
```
=SUMIF(Deployments!A:A, A2, Deployments!H:H)
```

## Motor trends
- On **MotorTests**, filter by `motor_id` and chart `rpm_at_12v` and `free_amps` over `date`.
- Compare each motor with **its own first test** and with **the median of the same motor_type**. Suggested rule (TBD, tune with data): bench a motor that's >10% slower than either.
- Matching: sort the latest tests by `rpm_at_12v`; neighbours are the best pairs.

## Location codes
Match the CAD naming (`SUBSYSTEM-PartName`): `DT-FL`, `DT-FR`, `DT-BL`, `DT-BR` (drivetrain corners), `LIFT-L`, `LIFT-R`, `INTAKE`, `CLAW`, etc. Add new ones to this list as the robot changes.
