---
layout: page
title: Mediary for Android
description: An Android preview that schedules up to 64 local medication reminders over a rolling seven-day window. I verified that reminders still arrived after a phone restart.
importance: 0
category: connected-health
github: https://github.com/XINGYI-PU/mediary-android
---

**2026–Present · Independent project · Android preview**

## Overview

I built Mediary in React Native and Expo as the Android version of my [medication management project]({{ '/projects/00-smart-medication/' | relative_url }}). Scheduling reminders on the phone let me work around WeChat's notification limits.

## Reminders and data storage

- The app schedules up to 64 local reminders over a rolling seven-day window. I verified reminder delivery after rebooting a physical Android device.
- Guest records stay on the device. For signed-in users, I used Supabase Auth and PostgreSQL row-level security to keep account data separate.
- I tested whether one account could access another account's records and what happened when the app retried a save after losing the confirmation.

**Technologies:** React Native, Expo, Supabase Auth, and PostgreSQL.

[View source code and documentation on GitHub]({{ page.github }}).
