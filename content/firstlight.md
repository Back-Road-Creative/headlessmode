---
title: "firstlight — a morning verdict from your own sleep and heart rate"
description: "A Google Apps Script that reads an Android phone's daily Health Connect export and emails a REST, EASY or GO verdict, with the rule that decided it."
date: 2026-12-08
draft: false
tags: ["open-source", "health", "health-connect", "google-apps-script", "sleep"]
---

firstlight emails you each morning with one of three verdicts: REST, EASY or GO. It reads the daily export that an Android phone's Health Connect writes to Google Drive. It compares last night's sleeping heart rate and sleep with your previous 30 nights and names the rule that fired. It runs as a Google Apps Script in your own Google account and calls no outside service.

---

## What the email contains

The verdict is in the subject line, so the inbox list alone gives the answer. The email itself reads top to bottom:

- **A coloured band** with the verdict (GO green, EASY amber, REST red), a few words on why and the date, then one line on what to do today.
- **Three tiles.** Sleeping heart rate against your usual, hours asleep with deep and REM time, and sleep debt over three nights, each with a coloured dot and one word.
- **The last 7 nights.** Heart rate and a sleep bar for each night, so a one-night blip and a trend look different. Letters under a night are your tags.
- **Tonight's target** time to be asleep by.
- **Red flags** when tagged or unexplained nights pile up, when your sleeping heart rate has crept up for weeks, or when its night-time dip stays small. Each names its dates, and a tap on a date opens a page to tag what caused it.
- **Yellow alerts** when heart-rate data has stopped arriving, or the watch covered only part of the night. A partly covered night can't give REST.
- **Notes** on what changed: possible reasons in your data for a raised night, how many days since you were sick and whether your heart rate is back to normal, a long time awake in bed, and a verdict that data arriving late revised.
- **Buttons.** How you feel (Good, OK, Rough) and what was behind the night (Sick, Alcohol, Late meal, Stress, Travel). A tap opens a confirmation page in your Google account; nothing is recorded until you confirm.
- **Details** for reference: time in bed, wake-ups, naps, blood oxygen, how much of the night the watch covered, the night-time heart-rate dip, daytime resting heart rate, steps and the app that counted them, active calories, distance and the rule that fired. Distance and calories appear only when they come from an app that counted most of your steps. None of the details change the verdict.

<img src="/img/firstlight/email.png" alt="A sample firstlight morning email: a red REST band, three tiles for heart rate, sleep and sleep debt, the last 7 nights, tonight's bedtime target, a red flag with a date to tag, the tag buttons and the details list, including heart-rate coverage and night-time dip" width="800" height="2392" loading="lazy">

## Weekly summary

On Monday mornings (the day is a setting) a second email covers the past 7 nights against the 7 before: how many mornings were GO, EASY and REST, averages for sleep, heart rate, steps and activity, your usual bedtime and wake time, weight, what each tag did to your heart rate over 90 days, and how your mornings felt against the verdicts. That last table is the check on whether the thresholds suit you.

It also covers activity: effort minutes against the WHO's 150 to 300 a week, worked out from heart rate (set your age, or a measured maximum heart rate, to turn them on), and whether hard days or late workouts showed up in your nights. The first summary of each month checks how often the verdicts matched how you felt. A last section shows how the exports are doing: how many arrived, how old the data was, and how close the file is to Google's size limit. A link opens a 90-day summary page, set out for showing a doctor.

<img src="/img/firstlight/weekly.png" alt="A sample firstlight weekly summary: counts of GO, EASY and REST mornings, a strip of the week's nights, averages against last week, sleep habits, activity, body, what 90 days of tags show and how mornings felt against the verdict" width="800" height="2670" loading="lazy">

Both samples are drawn from the repository's synthetic test data.

## How the verdict is reached

Your normal is the median sleeping heart rate of your previous 30 nights. Nights tagged Sick or Alcohol are left out of it. Your spread is how much that number usually moves from night to night, held between 4 and 6 bpm. Two spreads above normal is strained, one and a half is elevated.

REST needs a strained night plus a second signal: a raised night before it, blood oxygen 2 points below your usual, a very broken night, or a Sick tag. A strained night alone, an elevated night, under six hours asleep or four hours of sleep debt gives EASY. Anything else is GO. The previous day's activity is shown but never lowers the verdict.

Tags are counted as well as excluded. A red flag appears after three Alcohol nights in a week or two separate Sick bouts in a month. It also appears when more than a third of recent nights are excluded, or after three untagged spikes in two weeks.

## Determinism and privacy

The same export and the same tags produce the same email, word for word: the script does not read the clock and has no random element. The export is opened by a read-only SQLite reader written in plain JavaScript, because Apps Script has no SQLite support. Your data stays in your Google account; the script sends its email only to you, and records button taps and a one-line log of each morning in a sheet in your Drive. The log adds notes, such as a revised verdict, but never changes a verdict.

An export counts as new only when the data inside it is new. Drive sometimes marks an old export file as changed; firstlight reads what is in the file, so that sends nothing, and when there are several export files it uses the one with the newest data.

## Requirements

- An Android phone whose Health Connect offers **Scheduled export** to Google Drive. Without it, the data cannot reach the script automatically.
- A watch or ring whose app writes sleep and heart rate to Health Connect.
- A Google account. Apps Script's free quotas cover one email a day.

Setup takes about 10 minutes: turn on the daily export, paste three files into a new Apps Script project, deploy the web app that serves the buttons, and run `setup`. Setup emails a checklist of what it found, then your first briefing. Updates replace `Code.gs`; your settings stay in `Config.gs`, and new settings are optional. The steps are in the [setup guide](https://github.com/Back-Road-Creative/firstlight/blob/main/docs/SETUP.md).

## Limits

- Health Connect exports from most apps do not include heart rate variability, skin temperature or breathing rate, which rings and bands use for early illness warnings. firstlight works from sleeping heart rate, sleep stages, blood oxygen and steps.
- The export arrives once a day. If last night's sleep is not in it yet, you get a "no verdict yet" email that says why: data has stopped reaching Health Connect, the sleep has not been written yet, or the watch was not worn. You get at most one a day, and the briefing follows when the next export brings the night.
- The default thresholds were tuned on one person's two months of data. The tags and the "How do you feel?" answers let you check them against your own.
- The export keeps all history, and Google may refuse files near 50 MB. The email warns at 40 MB.
- It compares you with your own history. It is not medical advice and not a medical device.

## Source

[firstlight on GitHub](https://github.com/Back-Road-Creative/firstlight) (MIT). The tests run on a synthetic export, generated from a fixed seed, so no one's health data is in the repository.

## Documentation

{{< system-docs name="firstlight" >}}
