# 👋 OpenBaofeng

**OpenBaofeng** collects our long-running open-source tooling for the Hadoop / Hive era —
cluster management consoles, a Hive query front-end, ETL, and cron scheduling for fleets
of machines.

> Most of these projects date back to the Hadoop 0.x / Hive 0.7 era. They are kept for
> reference and are no longer under active development, except where noted.

---

## 🧰 Projects

| Project | What it does | Stack | Status |
| --- | --- | --- | --- |
| [CronHub](https://github.com/openbaofeng/CronHub) | Web console to schedule, monitor and control crontabs across many machines | Web app + slave daemon | Active |
| [easyhadoop](https://github.com/openbaofeng/easyhadoop) | Hadoop ecosystem management repository | PHP | Legacy |
| [phpHiveAdmin](https://github.com/openbaofeng/phpHiveAdmin) | phpMyAdmin-style Hive administration and query tool | PHP | Legacy |
| [ComETL](https://github.com/openbaofeng/ComETL) | A simple ETL tool for Hadoop users | Python | Legacy |

### Notes

- CronHub needs its slave agent: [CronHub_daemon](https://github.com/machanic/CronHub_daemon).
- `phpHiveAdmin`'s PHP edition is deprecated; a Python rewrite was planned.
- `easyhadoop` documents an older Hadoop ecosystem repository layout; `ComETL` keeps its
  usage documentation in the repository wiki.

## 🔗 Links

- Organisation: [github.com/openbaofeng](https://github.com/openbaofeng)

---

*This organization profile is maintained in [.github](https://github.com/openbaofeng/.github) — feel free to open a PR to suggest updates.*
