# paper-digest-scheduler

Public scheduler helper for the private paper digest repository.

This repository contains **no personal data and no digest content**. Its only job is to dispatch the private workflow at the scheduled times, because GitHub scheduled workflows on private repositories have been delayed or skipped.

- Dispatch target: `yushuai513/jamming-paper-digest` → `.github/workflows/daily.yml`
- Duplicate protection lives in the private workflow (it skips when today's digest already completed).
- A daily heartbeat commit keeps GitHub's 60-day scheduled-workflow inactivity rule from disabling the schedule.
