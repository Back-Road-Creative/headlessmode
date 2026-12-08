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

- **Verdict and rule.** The rule is printed, for example "under 6.0 h asleep" or "heart rate at least 2x your usual spread above normal, with a second signal".
- **Recovery.** Last night's sleeping heart rate, your normal, and the values at which it counts as raised and strained.
- **Sleep.** Time asleep and time in bed, net sleep debt over three nights, how much your bedtime varied this week, and a time to be asleep by tonight.
- **Notes.** Yesterday's steps against your usual, a time zone change in the last five days, and your normal moving by 3 bpm or more in a month.
- **Buttons.** How you feel (Good, OK, Rough) and what was behind the night (Sick, Alcohol, Late meal, Stress, Travel). A tap opens a confirmation page in your Google account; nothing is recorded until you confirm.

## How the verdict is reached

Your normal is the median sleeping heart rate of your previous 30 nights. Nights tagged Sick or Alcohol are left out of it. Your spread is how much that number usually moves from night to night, held between 4 and 6 bpm. Two spreads above normal is strained, one and a half is elevated.

REST needs a strained night plus a second signal: a raised night before it, blood oxygen 2 points below your usual, a very broken night, or a Sick tag. A strained night alone, an elevated night, under six hours asleep or four hours of sleep debt gives EASY. Anything else is GO. The previous day's activity is shown but never lowers the verdict.

Tags are counted as well as excluded. A red flag goes at the top of the email after three Alcohol nights in a week or two separate Sick bouts in a month. It also appears when more than a third of recent nights are excluded, or after three untagged spikes in two weeks.

## Determinism and privacy

The same export and the same tags produce the same email, word for word: the script does not read the clock and has no random element. The export is opened by a read-only SQLite reader written in plain JavaScript, because Apps Script has no SQLite support. Your data stays in your Google account; the script sends one email, to you, and records button taps in a sheet in your Drive.

## Requirements

- An Android phone whose Health Connect offers **Scheduled export** to Google Drive. Without it, the data cannot reach the script automatically.
- A watch or ring whose app writes sleep and heart rate to Health Connect.
- A Google account. Apps Script's free quotas cover one email a day.

Setup takes about 15 minutes: turn on the daily export, paste two files into a new Apps Script project, run `setup`, and deploy the web app that serves the buttons. The steps are in the [setup guide](https://github.com/Back-Road-Creative/firstlight/blob/main/docs/SETUP.md).

## Limits

- Health Connect exports from most apps do not include heart rate variability, skin temperature or breathing rate, which rings and bands use for early illness warnings. firstlight works from sleeping heart rate, sleep stages, blood oxygen and steps.
- The export arrives once a day. If you sleep past it, that morning gets a "no verdict" email.
- The default thresholds were tuned on one person's two months of data. The tags and the "How do you feel?" answers let you check them against your own.
- The export keeps all history, and Google may refuse files near 50 MB. The email warns at 40 MB.
- It compares you with your own history. It is not medical advice and not a medical device.

## Source

[firstlight on GitHub](https://github.com/Back-Road-Creative/firstlight) (MIT). The tests run on a synthetic export, generated from a fixed seed, so no one's health data is in the repository.

## Documentation

{{< system-docs name="firstlight" >}}
