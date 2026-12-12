# Health summary: last 7 days

## About this file

This file is part of an AI data pack of 2 files: this summary and WishGenie-AI-pack-20261212-7d-2-daily.csv (daily values per metric).
The data dictionary for both files is the last section of this file.
This is a summary of the person's Apple Health data, exported by Wish Genie at their request.
It is suited for: a short summary of trends, comparison with the previous period ("Change"), and spotting days outside this person's usual range.
Days without data are missing, not zero.
It is not suited for diagnosis or treatment advice; anything concerning is for a doctor.

- Format: Wish Genie summary v3
- Exported by Wish Genie: 2026-12-12 09:00 (Asia/Taipei, UTC+08:00)
- Period: 2026-12-05 to 2026-12-11 (7 complete days; today is not included)
- Compared with: 2026-11-28 to 2026-12-04
- Data: Apple Health on this iPhone, including Apple Watch and other devices that write to Health. Daily totals: Steps, Active energy. Daily averages: Heart rate, Resting heart rate. Each daily average is the mean of all readings that day; the lowest and highest readings follow in parentheses. Sleep is time asleep per night, counted on the date you woke up. Change compares the daily average with the previous 7 days.
- Heart rate note: Apple Watch measures heart rate much more often during workouts, so a higher daily average on a workout day usually reflects exercise, not a change at rest. Read it together with the lowest and highest readings and resting heart rate.

## Overview

| Metric | Unit | Daily average | Previous 7 days | Change | Lowest day | Highest day | Days with data | Readings per day |
|---|---|---|---|---|---|---|---|---|
| Steps | steps | 8213 | 8284 | -0.9% | 4987 (2026-12-09) | 12408 (2026-12-06) | 7/7 | — |
| Active energy | kcal | 490 | 498 | -1.7% | 301 (2026-12-09) | 702 (2026-12-06) | 7/7 | — |
| Heart rate | bpm | 75.6 | 75.3 | +0.4% | 71.0 (2026-12-10) | 80.0 (2026-12-09) | 7/7 | 414 |
| Resting heart rate | bpm | 58.4 | 58.4 | 0.0% | 56.0 (2026-12-06) | 61.0 (2026-12-09) | 7/7 | 1 |
| Sleep (time asleep) | h m | 6h 47m | 6h 50m | -0.5% | 6h 2m (2026-12-09) | 7h 35m (2026-12-06) | 7/7 | — |

## Daily values

| Date | Steps | Active energy | Heart rate | Resting heart rate | Sleep (time asleep) |
|---|---|---|---|---|---|
| 2026-12-05 | 5893 | 377 | 79.0 (57.0–149.0) | 58.0 (58.0–58.0) | 6h 11m |
| 2026-12-06 | 12408 | 702 | 72.0 (50.0–120.0) | 56.0 (56.0–56.0) | 7h 35m |
| 2026-12-07 | 7650 | 455 | 76.0 (54.0–137.0) | 58.0 (58.0–58.0) | 6h 41m |
| 2026-12-08 | 9312 | 560 | 73.0 (51.0–128.0) | 59.0 (59.0–59.0) | 7h 10m |
| 2026-12-09 | 4987 | 301 | 80.0 (58.0–119.0) | 61.0 (61.0–61.0) | 6h 2m |
| 2026-12-10 | 11034 | 645 | 71.0 (49.0–141.0) | 57.0 (57.0–57.0) | 7h 25m |
| 2026-12-11 | 6210 | 388 | 78.0 (56.0–126.0) | 60.0 (60.0–60.0) | 6h 28m |

## Sleep stages (average per night)

| Stage | Average |
|---|---|
| Deep | 1h 5m |
| Core | 4h 13m |
| REM | 1h 30m |
| Awake | 0h 20m |

## Data dictionary

This section describes both files in this pack. The detail file, WishGenie-AI-pack-20261212-7d-2-daily.csv, has one row per metric per day. It covers the same period as this summary, 2026-12-05 to 2026-12-11, and does not include the comparison period.

| Column | Meaning |
|---|---|
| type | Metric key; the metrics are listed in the table below |
| start | Start of the day, local time with the UTC offset; included |
| end | End of the day, local time with the UTC offset; not included |
| unit | Unit of the values in the row |
| sum | Total for the day: summed metrics and workout minutes |
| avg | Mean of all readings during the day |
| min | Lowest reading during the day |
| max | Highest reading during the day |
| count | Number of readings; for workouts, number of sessions |
| asleep | Minutes asleep: REM, core, deep and unspecified combined, with overlaps counted once |
| inBed | Minutes in bed |
| awake | Minutes awake |
| rem | Minutes of REM sleep |
| core | Minutes of core sleep |
| deep | Minutes of deep sleep |
| unspecified | Minutes asleep with no stage recorded |
| rings_* | Activity rings: rings_move_kcal, rings_move_goal_kcal, rings_exercise_min, rings_exercise_goal_min, rings_stand_h, rings_stand_goal_h, rings_paused (each ring's value and goal, and whether rings were paused that day) |

Times in start and end are local time in Asia/Taipei with the UTC offset, the same time zone as this summary. The offset can change within the file when daylight saving time starts or ends.

| type | Name | Unit | Value |
|---|---|---|---|
| stepCount | Steps | count | sum: total for the day |
| activeEnergy | Active energy | kcal | sum: total for the day |
| heartRate | Heart rate | count/min | avg, min, max, count: mean, lowest and highest reading, and number of readings |
| restingHeartRate | Resting heart rate | count/min | avg, min, max, count: mean, lowest and highest reading, and number of readings |
| sleepAnalysis | Sleep (time asleep) | min | asleep and the stage columns, in minutes; each night is counted on the date of waking up |

A metric with no row on a day had no data that day; it is not zero. An empty cell means the column does not apply to that metric.

Numbers in the detail file are rounded: sums with unit count to whole numbers; other values to 1 decimal place (2 for speeds in m/s, step and stride lengths in m, and valence).

Source: Apple Health on this iPhone, including Apple Watch and other devices that write to Health.

Not a medical record. Talk to a doctor before making health decisions.
