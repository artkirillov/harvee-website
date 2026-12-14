---
title: "Apple Watch HRV Monitor | Harvee"
description: "Monitor Apple Watch HRV against your own baseline. Harvee shows the trend in samples your watch already saves. Not a good-or-bad score."
canonical_url: "https://harvee.app/hrv-monitor-apple-watch/"
image: "/images/harvee-hrv.webp"
image_alt: "A magnifying glass over heart rhythm notes"
permalink: /hrv-monitor-apple-watch/
axis: usecase
deep_dive_headline: "What to open, and which readings to leave alone"
objections_headline: "Questions about monitoring HRV"

problem_headline: "An HRV monitor for the Apple Watch you already wear"
problem_subheadline: "Health stores the samples. Harvee shows whether your own trend is steady, climbing, or sliding."
problem_body: |
  Heart Rate Variability in the Health app is a list of milliseconds. There is no legend for "fine."

  **Harvee is an HRV monitor for Apple Watch.** It reads the samples your watch saves while you are still, compares them with your own recent baseline, and shows the direction of the trend. It will not tell you that a number of milliseconds is good. It does not diagnose anything.

  What SDNN means, what is typical by age, and the five trend shapes are explained in the posts linked below. This page is the monitoring routine.

profile_bullets:
  - "HRV showed up in Health and you want a way to follow it without a spreadsheet"
  - "You have compared your milliseconds with a friend's and the comparison did not help"
  - "You want a personal range before you decide a low day means anything"
  - "You will wear the watch through sleep and quiet parts of the day"

profile_exclusions:
  - "You want a chest-strap morning protocol and lab-style RMSSD. That is a different workflow."
  - "You need a medical reading of your heart rhythm. Harvee is not a medical device."

solution_intro: "Harvee monitors the HRV Apple Health already holds, sets it against a 7-day and 4-week baseline, and keeps the trend in view so one sample cannot run the day."

screenshots:
  - "Today's HRV beside your 7-day and 4-week range"
  - "Direction over the month, once Patterns is unlocked"
  - "One plain-language note instead of a raw export"

features:
  - name: "A baseline built from your watch"
    description: "Harvee learns the range your Apple Watch actually records. It does not grade you against a population chart."
  - name: "Samples you do not have to start"
    description: "The watch records while you are still, including overnight. Harvee reads that history. There is no finger-on-the-camera ritual."
  - name: "A week before a verdict"
    description: "The first week of steady wear establishes context. The second week is when direction starts to mean something."
  - name: "Playbook when the word is new"
    description: "The Playbook tab explains the mechanism in plain language. Today stays the short read."

trigger: "Health showed 34 ms on a Wednesday. Against your last four weeks it was a low day inside a steady month, the morning after short sleep. Worth a note. Not a new identity."

testimonial_ids:
  - simpler-than-expected
  - best-hrv-app
  - good-tracker

objections:
  - question: "Is the number in Health RMSSD?"
    answer: "The Heart Rate Variability samples Apple Watch stores in Health are SDNN, from short recordings while you are still. That is not RMSSD, and a short sample is not a 24-hour recording. On Series 12 and Ultra 4, Apple also shows Recovery HRV. Harvee's App Store listing says Harvee calculates RMSSD from Apple Watch heartbeat data, and uses Apple's Recovery HRV on those two models. It does not turn the Health SDNN sample into the other metric."
  - question: "Is 40 ms a bad HRV?"
    answer: "Not as a standalone fact. Healthy ranges are wide, and they depend on age, sex, and how long the recording was. Compare the sample with your own recent range. A chart of strangers answers a different question."
  - question: "How long until the baseline is useful?"
    answer: "Wear the watch consistently, including sleep, for about a week so Harvee has context. The following week is when a climb or a slide is easier to see. One night is not a baseline."
  - question: "Do I have to sit and measure every morning?"
    answer: "No. Apple Watch records while you are still. Overnight wear is the most reliable way to keep the series complete. Checking the app hourly makes the number louder without making it clearer."
  - question: "Where does my data go?"
    answer: "Harvee reads Apple Health on your iPhone and processes it on the device. There is no account, and the health data is not sent to a Harvee server."
  - question: "Will Harvee diagnose a heart problem?"
    answer: "No. Harvee is not a medical device and should not replace professional medical advice. If a reading worries you, or you have symptoms, ask a clinician."

uniqueness_body: |
  Most HRV apps answer "what is my number?" Harvee answers "what has my number been doing, compared with me?"

  That is a smaller claim, and it is the one the samples can support. The monitor is the trend. The millisecond is just the latest word.

risk_reversal_body: |
  Wear Apple Watch to sleep for two weeks with the free Today tab. Do not judge the monitor on night one.

  If the trend still feels like noise after that, delete the app. The watch keeps its own history either way. Subscriptions, if you try Harvee+ for the longer Patterns charts, are billed by Apple.

final_cta_line: "Follow your HRV trend. Leave the league table alone."

related_posts:
  - "what-your-wearable-s-hrv-number-actually-means"
  - "how-to-interpret-apple-watch-heart-rate-variability"
  - "normal-hrv-by-age"
  - "how-to-read-between-the-beats-understanding-hrv-patterns"
short_answer: "Harvee follows the HRV samples Apple Watch stores in Health and compares them with your own baseline. Those Health samples are SDNN from short recordings while you are still. Harvee does not turn that into a medical score."
last_modified_at: 2026-11-30
---

## The sample Apple Watch actually saves

In Health, Heart Rate Variability is SDNN: the standard deviation of the intervals between normal beats, in milliseconds. Apple Watch calculates it from short recordings taken while you are still, including during sleep, and writes those samples automatically ([Apple Developer Documentation](https://developer.apple.com/documentation/healthkit/hkquantitytypeidentifier/heartratevariabilitysdnn), [Apple, 2024](https://www.apple.com/health/pdf/Heart_Rate_Calorimetry_Activity_on_Apple_Watch_November_2024.pdf)).

A short SDNN is not interchangeable with a 24-hour recording, and it is not RMSSD. Recording length, age, and sex all move the number ([Shaffer and Ginsberg, 2017](https://pmc.ncbi.nlm.nih.gov/articles/PMC5624990/)). The full split between the metrics, and why a friend's 80 ms is not a target, is in [what your wearable's HRV number means](/blog/what-your-wearable-s-hrv-number-actually-means). Age charts, and why they backfire, are in [normal HRV by age](/blog/normal-hrv-by-age).

On Apple Watch Series 12 and Ultra 4, Apple also shows Recovery HRV and samples more often. That hardware has its own guides: [Series 12](/apple-watch-series-12/) and [watchOS 27](/watchos-27/). Keep Recovery HRV as its own series. This routine is for any supported watch that writes HRV into Apple Health.

## How to monitor it with Harvee

1. Wear the watch overnight, and through parts of the day when you are actually still. Missed nights are holes in the series, not a low score.
2. Allow Harvee to read Apple Health. There is no account to create.
3. Open Today for one read against your 7-day and 4-week baseline. That is the monitor. Patterns, on Harvee+, is the longer chart when you want the month.
4. Ask one question: steady, climbing, or sliding? A single low sample after short sleep is context. A slide that lasts through the next week is the finding.
5. Use Playbook if the abbreviation is new. Then go back to Today. The point of a monitor is that you do not have to re-learn the physiology every morning.

The five shapes a trend can take — climb, sudden drop, slow decline, swings, unexpected spike — are walked through in [how to read between the beats](/blog/how-to-read-between-the-beats-understanding-hrv-patterns). This page does not re-teach them.

## What to ignore on purpose

Ignore a comparison with someone else's HRV. Ignore a single sample taken after you moved, after alcohol, or after a hard session, until you have seen whether the next nights rejoin your range. Ignore the urge to check it every hour. [How to interpret Apple Watch HRV](/blog/how-to-interpret-apple-watch-heart-rate-variability) is the longer explanation of why the number moves. The monitoring habit is smaller than that post: wear the watch, read the trend, change one thing only when the week agrees.

If you want the stress framing rather than the metric, the routine for that is [stress tracking on Apple Watch](/stress-tracking-apple-watch/).

Harvee is not a medical device and should not replace professional medical advice. A reading that worries you belongs with a clinician, not with a tighter refresh of the chart.
