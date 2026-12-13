---
layout: page
title: Medication Management for Patients and Caregivers
description: A publicly released WeChat Mini Program that turns prescription photos into draft medication plans and lets patients share confirmed dose records with family members.
importance: -1
category: connected-health
github: https://github.com/XINGYI-PU/mediary-miniprogram
---

**2026–Present · Independent project · WeChat Mini Program · Public release**

## Overview

I built a WeChat Mini Program to help patients set up medication reminders from a prescription photo. Patients review the plan before saving it and choose which family members can see their confirmed dose records.

## From prescription photo to medication plan

- Tencent Cloud OCR extracts the text from a prescription photo. A large language model organizes it into a draft medication plan.
- The patient must confirm each dose, how often to take it, and when to receive reminders before saving the plan.
- Authorized family members have read-only access to confirmed dose records.

WeChat limits how apps can send notifications. I built [Mediary for Android]({{ '/projects/mediary-android/' | relative_url }}) to schedule reminders directly on the phone.

**Technologies:** WeChat Mini Programs, Tencent Cloud OCR, and large language models.

[View source code and documentation on GitHub]({{ page.github }}).
