# Android 14-Day Closed Testing Checklist (Google Play Production Access)

A practical checklist and Production Access preparation kit for indie Android developers navigating Google Play's mandatory **12 opted-in testers for 14 continuous days** closed testing policy (required for personal Play Console accounts created after November 2023).

- Full guide: [How to Pass Google Play's 12 Testers for 14 Days Requirement](https://testconnect.io/guides/google-play-12-testers-14-days)
- Free community hub (150 starter credits, native PackageManager verification): [TesterConnect](https://testconnect.io)

---

## Phase 1: Play Console & Google Group Setup

- [ ] **Create a public-to-join Google Group** (e.g. `your-app-testers@googlegroups.com`) with **Who can join group = Anyone on the web** so testers can opt in without manual Gmail whitelisting.
- [ ] **Attach the Google Group to your Closed Testing track** in Google Play Console -> Testing -> Closed testing -> Manage track -> Testers.
- [ ] **Verify country/region availability** (enable all countries or clearly state supported regions so testers are not blocked with `Item not found`).
- [ ] **Copy your 3 links**:
  1. Google Group URL: `https://groups.google.com/g/<group-name>`
  2. Web Opt-In URL: `https://play.google.com/apps/testing/<your.package.name>`
  3. Play Store URL: `https://play.google.com/store/apps/details?id=<your.package.name>`
- [ ] **Incognito sanity check**: Test the full flow with a secondary Gmail account before inviting testers.

## Phase 2: Recruit 15-20 Testers (Keep a Buffer Above 12)

- [ ] Aim for **15-20 opted-in testers** instead of stopping right at 12 so accidental uninstalls never break your continuous streak.
- [ ] Give every tester the exact **3-step sequential flow** (Google Group -> Web Opt-In -> Play Store Install) so nobody hits a 404.
- [ ] Optional: List your app free on [TesterConnect](https://testconnect.io/add) (150 free starter credits = 1 app listing immediately + PackageManager install verification + daily 14-day check-in reminders).

## Phase 3: Days 1-14 Continuous Engagement & Release Updates

- [ ] **Days 1-3**: Confirm all testers actually installed the app and completed initial onboarding without crashes or ANRs in Android Vitals.
- [ ] **Days 4-8**: Collect **Play Store private beta feedback** (at least 6-10 actionable notes covering UI/UX, device screen sizes, or feature polish).
- [ ] **Days 7-12**: Publish **at least one updated closed-testing release** (`versionCode` increment) addressing real tester feedback—Google reviews whether you actively iterated before production!
- [ ] **Days 12-14**: Ensure testers launch the latest update so recent session activity shows across the end of the 14-day window.

## Phase 4: Apply for Production Access

- [ ] Wait until Play Console unlocks the **Apply for production** button after 14 continuous days with 12+ opted-in testers.
- [ ] Fill out the questionnaire using concrete specifics from [`PLAY_CONSOLE_PRODUCTION_TEMPLATE.md`](./PLAY_CONSOLE_PRODUCTION_TEMPLATE.md).
- [ ] Rejected with "More testing required"? Read [Why Google Play Rejects Production Access (and How to Pass on Re-Review)](https://testconnect.io/guides/google-play-production-access-rejected).

---

## Free Tools & References

- [TesterConnect 14-Day Testing Hub](https://testconnect.io) (Web + [Android Companion App](https://play.google.com/store/apps/details?id=com.voltexity.testerconnect_mobile))
- [1-Click Reddit Closed Test Importer](https://testconnect.io/add)
- [Best Free Android Closed Testing Communities in 2026](https://testconnect.io/guides/free-android-closed-testing-communities)
