---
title: "watchOS 27 HRV & Readiness with Harvee"
description: "watchOS 27 is current. Readiness and higher-frequency HRV need Series 12 or Ultra 4. Harvee reads Apple Health HRV on supported watches."
canonical_url: "https://harvee.app/watchos-27/"
image: "/images/harvee-watchos.webp"
image_alt: "Harvee exploring colorful app icons on a smartwatch"
permalink: /watchos-27/
axis: device
device_rank: 30
deep_dive_headline: "watchOS 27: new HRV features, only on the newest watches"

problem_headline: "watchOS 27 is current. The new HRV features depend on the watch."
problem_subheadline: "watchOS 27 is the current Apple Watch software, released September 14, 2026. Recovery HRV, HRV in Vitals, and the readiness score require Apple Watch Series 12 or Ultra 4. On older supported watches, Harvee still reads the HRV stored in Apple Health."
problem_body: |
  Apple shipped watchOS 27 on September 14, 2026. It needs iPhone 11 or later, or iPhone SE (2nd generation) or later, on iOS 27. The watch list is SE 3, Series 9, Series 10, Series 11, Series 12, Ultra 2, Ultra 3, and Ultra 4. Series 8, the original Ultra, and earlier SE models are not on that list.

  The HRV change inside this release is hardware-specific. On Series 12 and Ultra 4, Apple measures HRV as often as every five minutes, up to 24 times more often, and splits it into Recovery HRV and overall HRV. Recovery HRV shows in the Heart Rate app, is sampled while you are still, and joins overnight Vitals against your baseline. Readiness, a 0–10 score from activity, vitals, and sleep score, is on those two watches only.

  Updating a Series 10, Series 11, or Ultra 3 to watchOS 27 does not add that sensor. Those watches keep the heart data they already collect. [watchOS 11](/watchos-11/) remains the page for Vitals and Training Load as they first appeared. Sleep score arrived in between, with watchOS 26 in September 2025.

profile_bullets:
  - "You updated to watchOS 27 and want to know which HRV features you actually received"
  - "You wear Series 12 or Ultra 4 and want readiness and Harvee in the right roles"
  - "You wear an older watch that can run watchOS 27 and want to know Harvee still applies"
  - "You are comparing this release with watchOS 11 and do not want the two generations blurred"

profile_exclusions:
  - "Your watch cannot run watchOS 27. Harvee still supports Apple Watch Series 4 or later on the software that watch can run."
  - "You want a medical reading of readiness. Apple says it should not be your only guide, and Harvee is not a medical device."

solution_intro: "Harvee reads HRV from Apple Health on watches that run watchOS 27. On Series 12 and Ultra 4, that history is denser. On earlier watches, the software update does not change the sensor, and the baseline still matters."

screenshots:
  - "HRV trends after a watchOS 27 update"
  - "Stress context beside Apple's readiness score, on watches that have it"
  - "A month of Patterns when the daily score keeps resetting"

features:
  - name: "Honest about which watch got the new HRV"
    description: "Recovery HRV and readiness are Series 12 and Ultra 4 features. Harvee does not pretend a software update added them to older hardware."
  - name: "The arc around a daily score"
    description: "Where readiness exists, it covers today. Harvee keeps the multi-week HRV pattern that a single 0–10 cannot."
  - name: "Still useful on Series 9 through Ultra 3"
    description: "Those models can run watchOS 27 and still save HRV to Apple Health. Harvee reads that data the same way."
  - name: "A baseline you do not have to restart from zero"
    description: "Keep wearing the watch after the update. New samples settle into your existing history instead of a one-night verdict."

trigger: "You updated overnight, opened Vitals, and expected Recovery HRV because the release notes were full of it. Your Series 11 does not show it. Harvee still had the HRV Apple Health had been storing. The sensor story and the software story were different, and the trend was in the second one."

objections:
  - question: "Which watches can install watchOS 27?"
    answer: "Apple's list is SE 3, Series 9, Series 10, Series 11, Series 12, Ultra 2, Ultra 3, and Ultra 4, paired with iPhone 11 or later or iPhone SE (2nd generation) or later on iOS 27. Not every feature is on every model or in every region."
  - question: "Does watchOS 27 add Recovery HRV to my current watch?"
    answer: "Only on Apple Watch Series 12 and Ultra 4. Apple samples that Recovery HRV while you are still, and also shows HRV in Vitals on those models, including a daytime view. Series 9, 10, 11, SE 3, Ultra 2, and Ultra 3 on watchOS 27 do not gain that hardware."
  - question: "What is readiness, and does Harvee use it?"
    answer: "Readiness is Apple's score from 0 to 10 on Series 12 and Ultra 4, ages 13 and older. It uses recent activity, vitals compared with your baseline, and sleep score. The labels are Recover (0–1), Pace Yourself (2–4), Ready (5–7), and Go For It (8–10). You need sleep with that watch on at least 7 of the past 49 nights. Harvee does not replace the score. Harvee reads HRV history in Apple Health."
  - question: "I updated and my charts look different. Is the data broken?"
    answer: "A major watchOS update can change what gets sampled or how it is displayed. Keep Harvee updated, re-grant Health access if iPhone asks, and wear the watch to sleep for another week before you judge the baseline. One odd night after an update is a weak clue."
  - question: "What happened to the watchOS 11 features?"
    answer: "Vitals and Training Load started on watchOS 11, and that guide is still here. Sleep score came with watchOS 26. watchOS 27 adds the Series 12 and Ultra 4 HRV and readiness features, plus broader changes such as Workout Buddy that can run without your iPhone nearby. They stack. They are not the same feature."

uniqueness_body: |
  watchOS 27 is a split release. The software is current for a long list of watches. The new HRV frequency and the readiness score are a property of two of them.

  Harvee was built for the data your watch actually stores. The model decides how dense that HRV is. The app decides whether you can see the pattern.

risk_reversal_body: |
  Update iPhone first, then the watch. Wear it to sleep for a week before you decide the new software helped. On Series 12 or Ultra 4, give Apple the seven nights it asks for before you judge readiness, and use Harvee's free Today tab for the longer HRV read.

  If your watch cannot take watchOS 27, you can ignore this page and keep using Harvee on Series 4 or later.

final_cta_line: "watchOS 27 is current. Harvee reads the HRV your watch actually has."

related_posts:
  - "hrv-alerts-helpful-nudge-or-false-alarm"
  - "the-problem-with-recovery-scores"
short_answer: "watchOS 27 is current Apple Watch software for SE 3, Series 9 and later, and Ultra 2 and later. Higher-frequency HRV, Recovery HRV, and readiness run only on Series 12 and Ultra 4. On the other watches, Harvee still reads the HRV Apple Health already stores."
fact_box:
  heading: "On watchOS 27"
  source: "Apple Newsroom, September 9, 2026 (https://www.apple.com/newsroom/2026/09/apple-advances-health-and-fitness-capabilities-using-apple-intelligence/), Apple Support heart rate (https://support.apple.com/en-us/120277) and Vitals (https://support.apple.com/en-us/120142), and what's new in watchOS 27 (https://support.apple.com/guide/watch/whats-new-in-watchos-27-apdb93ea3872/watchos). watchOS requirement: https://support.apple.com/en-us/118490. Harvee features: https://apps.apple.com/us/app/id6746194884. Checked November 30, 2026."
  items:
    - label: "HRV measurement"
      text: "watchOS 27 adds higher-frequency HRV, Recovery HRV in the Heart Rate app, HRV in Vitals, and the Readiness app only on Apple Watch Series 12 and Ultra 4. Other models that can install watchOS 27 do not gain that sensor system. On those watches Apple has not stated a new HRV sampling interval."
    - label: "Harvee features"
      text: "On a watch running watchOS 27 and watchOS 10 or later, Harvee's daily stress view, HRV trend, sleep view, and breathing sessions work. Harvee+ adds 7-day and 28-day stress maps. Harvee uses Apple's Recovery HRV only on Series 12 and Ultra 4."
    - label: "watchOS"
      text: "watchOS 27 runs on Apple Watch SE 3, Series 9 and later, and Ultra 2 and later. Installing it requires iPhone 11 or later, or iPhone SE (2nd generation) or later, with iOS 27."
last_modified_at: 2026-11-30
---

## What changed for HRV, readiness, and recovery

watchOS 27, available September 14, 2026, is the release that carries Apple's 2026 heart features. Those features are listed in the same breath as [Series 12](/apple-watch-series-12/) and [Ultra 4](/apple-watch-ultra-4/), because they depend on the Health Sensing System in those watches.

Apple's description, condensed from the September 9, 2026 health announcement and the current support articles:

- Heart rate on those two watches can be measured as often as every five seconds during the day, from green LEDs, including while you move. Infrared LEDs are used in a sleep schedule.
- HRV can be measured as often as every five minutes, up to 24 times more often. It is sampled while you are still.
- Recovery HRV is for daily signs of stress and recovery. Overall HRV is for a broader picture, including cardiovascular health. Higher variability is generally associated with better overall recovery.
- Overnight Vitals on those watches includes Recovery HRV against your baseline. HRV replaces sleep duration in that Vitals list. Daytime Vitals shows resting heart rate and HRV.
- Readiness turns recent activity, training load, vitals, and sleep score into a 0–10 score with four labels: Recover, Pace Yourself, Ready, and Go For It. It updates through the day. It needs a baseline from at least 7 nights of sleep in the last 49. Apple says it does not account for every health factor and should not be the only reason you decide exercise is safe.

Vitals, Apple notes, is for wellness and is not for medical use.

### What did not move to every watch

[Series 11](/apple-watch-series-11/), [Ultra 3](/apple-watch-ultra-3/), Series 9, Series 10, Ultra 2, and [SE 3](/apple-watch-se-3/) can all run watchOS 27. They do not grow the new heart sensor by installing it. Their overnight Vitals view stays heart rate, respiratory rate, blood oxygen where that sensor and region allow it, wrist temperature on models that have it, and sleep duration.

Sleep score is older than this release. It came with watchOS 26 and looks at duration, consistency, awakenings, and stages. [watchOS 11](/watchos-11/) is where Vitals and Training Load first showed up. Training Load is still the exercise account. HRV is still the autonomic one. Harvee reads the second.

### Other watchOS 27 changes, briefly

Workout Buddy can now coach you from the watch without the iPhone in range, in English and Spanish, using more of your fitness data. That is motivational audio, not an HRV analysis. Siri AI is a separate Apple Intelligence feature, in beta, with its own language and region limits. Neither one changes what Harvee reads.

### After you update

Update the iPhone to iOS 27 before the watch. When Health permissions are requested again, allow Harvee. Wear the watch snug, with sleep tracking on. On Series 12 and Ultra 4, leave Continuous Measurements on if you want the all-day green-LED heart rate; the control is Settings, then Heart.

Then wait for a week of nights. A software update is a messy night to draw a conclusion from. The direction over the following days is the signal.

Harvee is not a medical device and should not replace professional medical advice.
