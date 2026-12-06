# Google Play Production Access Questionnaire Template

When you finish your 14-day closed test and click **Apply for production** in Google Play Console, avoid vague one-line answers. Customize the structured responses below with the actual numbers and fixes from your closed test.

---

## 1. About Your Closed Test

**How did you recruit testers and run engagement during the 14-day closed test?**

> Testers were recruited from Android developer testing communities (including r/AndroidClosedTesting and [TesterConnect](https://testconnect.io)), enrolled via our closed-testing Google Group and Google Play web opt-in link. We aimed above the 12-tester minimum so continuous participation held throughout all 14 consecutive days, with testers opening the app across multiple days to test core workflows and leave Play Store beta feedback.

## 2. Feedback Summary & Engagement

**Summarize the testing feedback you received during closed testing:**

> Across real Android devices (different screen sizes, Android versions, and light/dark system themes), closed testers exercised every primary flow and reported concrete observations such as [list 2-3 specific items, e.g.: button spacing on compact phones, clearer onboarding instructions before granting permission, loading indicator feedback on slow networks]. All crash reports and Android Vitals logs were checked continuously throughout the 14 days.

## 3. Changes Made Before Applying for Production

**What changes did you make based on tester feedback before applying for production?**

> Based on closed tester feedback, we shipped updated closed-test release builds (`versionCode` [X -> Y]) resolving [list exact fixes: layout constraints on <360dp viewports, clearer empty-state UX, input validation edge cases, and latency optimizations]. Final builds were verified again by testers during the closing days of the 14-day window with zero perceived crashes or ANRs.
