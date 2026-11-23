
# F3 Achievements: What's Already Live

Nov 23, 2026 · @John

## Summary

Achievements are already live in production in the F3 Nation Slack bot. Twelve nation-wide achievements, based on the old WeaselBot list, are awarded automatically every day to members of every region. Only pilot regions can see the settings screen and turn on announcements, so most regions never see the awards.

This page summarizes what I found in the public code and the public de-identified copy of the production database. The goal is to confirm my understanding before I offer to build on it. Corrections are welcome.

## Achievements defined in production

Production has 12 achievements. All are nation-wide (no region), auto-awarded, active, and were created on Feb 11, 2026. No region-specific achievements exist yet.

| ID | Achievement | Rule | Counts | Period |
| --- | --- | --- | --- | --- |
| 17 | The Priest | 25 posts | QSource only | Lifetime |
| 18 | The Monk | 4 posts | QSource only | Month |
| 19 | Leader of Men | Q 4 times | 1st F events | Month |
| 20 | The Boss | Q 6 times | 1st F events | Month |
| 21 | Be the Hammer, Not the Nail | Q 6 times | 1st F events | Week |
| 22 | El Presidente | Q 20 times | 1st F events | Year |
| 23 | 6 Pack | 6 posts | 1st F events | Week |
| 24 | El Quatro | 25 posts | 1st F events | Year |
| 25 | Golden Boy | 50 posts | 1st F events | Year |
| 26 | Centurion | 100 posts | 1st F events | Year |
| 27 | Karate Kid | 150 posts | 1st F events | Year |
| 28 | Crazy Person | 200 posts | 1st F events | Year |

Two WeaselBot achievements aren't defined: Cadre (Q at 7 different AOs in a month) and Holding Down the Fort (50 posts at one AO). The Priest is lifetime here, where WeaselBot counted it per year.

## How it works today

The award job runs for everyone, while the settings and announcements are limited to the pilot.

1. **Daily award job.** The bot's hourly job (`scripts/hourly_runner.py`) calls `scripts/award_achievements.py`, which does its work once a day at 9 AM Central (`ACHIEVEMENT_AWARD_HOUR_CST`).
2. **Who gets awarded.** The job checks every active auto-award achievement against attendance. A nation-wide achievement counts members of every region. A region-specific one counts only members whose home region matches.
3. **No duplicates.** Each award is saved once per member, achievement and period. A rerun adds nothing.
4. **Announcements.** The bot posts only for regions that turned on achievement posting. A region can post each award, post a daily summary, or send DMs only, in a channel it picks. Posting is off unless a region turns it on.
5. **Pilot gating.** The Achievement Settings button in `/f3-nation-settings` and the screen for creating achievements show only for org IDs in `ACHIEVEMENTS_ALPHA_TESTING_ORG_IDS`. So in practice only pilot regions can turn announcements on.
6. **Manual awards.** `/tag-achievement` lets an admin award an achievement by hand.

The feature shipped as a "dark release" in the old standalone bot repo around May 2026 and came over with the bot's move into `F3-Nation/f3-nation` (PR #425, July 2026). Fixes landed as recently as November (#1602, #1638).

## Possible gaps and bugs

These come from reading the code, not from running it.

- **QSource filter is ignored.** The award job skips event-type and event-tag filters (see the comment in `_apply_filters`). The Priest and The Monk probably count every post, not just QSource. The 1st F filter on the other 10 does work.
- **Silent awards.** Members of non-pilot regions are probably earning awards that nobody announces.
- **Pilot list in the example config.** `.env.cloud-run.example` lists org 1 (F3 Nation) and 49629 (The Swarm). The Swarm is an AO, not a region, so it would never match. The real production value may differ.
- **Missing achievements.** Cadre and Holding Down the Fort aren't defined.

## Related planned work

The maintainers plan to move the bot's achievement writes into the F3 API. Users wouldn't notice any change. No achievement code for this has been written yet.

| Item | What it does | Status (Nov 23, 2026) |
| --- | --- | --- |
| [#1498](https://github.com/F3-Nation/f3-nation/issues/1498) | Epic: the bot writes shared F3 data only through the API | Open |
| [#1654](https://github.com/F3-Nation/f3-nation/issues/1654) | Achievement definitions through the API | Open, unassigned |
| [#1655](https://github.com/F3-Nation/f3-nation/issues/1655) | Manual awards through the API | Open, unassigned |
| [#1656](https://github.com/F3-Nation/f3-nation/issues/1656) | Automatic awards decided and saved by the API | Open, unassigned |
| [PR #1773](https://github.com/F3-Nation/f3-nation/pull/1773) | Test that fails when the bot adds a new direct write to a shared table | Open |

Per #1498, Slack-only data stays with the bot: Slack and region settings, plus the bot's own record of what it posted (the `slackbot` schema).

## Questions and what I could build

Questions:

- Is the summary above correct?
- Which regions are in the pilot today, and is it open to more?
- Who owns achievements, and how should new work fit the API plan in #1498?

What I could offer to build on what's there, if no one else is already working on it:

- Add Cadre and Holding Down the Fort.
- Fix the QSource filter for The Priest and The Monk.
- Support a private channel, so a region can review awards before sharing.

## Sources

- [award\_achievements.py](https://github.com/F3-Nation/f3-nation/blob/main/apps/slackbot/scripts/award_achievements.py): the daily award job and filters
- [achievements.py](https://github.com/F3-Nation/f3-nation/blob/main/apps/slackbot/features/achievements.py): settings screens, pilot gating, manual awards
- [hourly\_runner.py](https://github.com/F3-Nation/f3-nation/blob/main/apps/slackbot/scripts/hourly_runner.py): where the award job is called
- [constants.py](https://github.com/F3-Nation/f3-nation/blob/main/apps/slackbot/utilities/constants.py): award hour and pilot list setting
- [Slack bot CHANGELOG](https://github.com/F3-Nation/f3-nation/blob/main/apps/slackbot/CHANGELOG.md): the dark release entry
- [Public dev snapshot](https://storage.googleapis.com/f3-public-images/dev-snapshots/f3-dev-snapshot.tar): de-identified production copy, exported Nov 9, 2026 (achievement definitions; the awards table isn't included)
- [Epic #1498](https://github.com/F3-Nation/f3-nation/issues/1498) and [PR #1773](https://github.com/F3-Nation/f3-nation/pull/1773)
