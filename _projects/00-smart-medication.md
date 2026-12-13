---
layout: page
title: Medication Management for Patients and Caregivers
description: The WeChat Mini Program turns prescription photos into draft plans and lets patients share confirmed dose records with family members. Mediary for Android schedules reminders directly on the phone.
importance: -1
selected: true
category: connected-health
github: https://github.com/XINGYI-PU/mediary-miniprogram
---

**2026–Present · Independent project**

## WeChat Mini Program

**Public release** · [GitHub repository]({{ page.github }})

- Tencent Cloud OCR extracts the text from a prescription photo. A large language model organizes it into a draft medication plan.
- The patient must confirm each dose, how often to take it, and when to receive reminders before saving the plan.
- Authorized family members have read-only access to confirmed dose records.

## Mediary for Android

{% assign android = site.projects | where: 'parent_project', page.url | first %}

**Preview** · [GitHub repository]({{ android.github }}) · [Android details]({{ android.url | relative_url }})

- I built the Android app with React Native and Expo to work around WeChat's notification limits. It schedules up to 64 local reminders over a rolling seven-day window.
- I verified reminder delivery after rebooting a physical device and tested how the app handles lost save confirmations.
- Guest records stay on the device. Supabase Auth and PostgreSQL row-level security keep signed-in users' records separate.
