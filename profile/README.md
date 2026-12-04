# 👋 OpenBaofeng

**OpenBaofeng** curates forks of the classic Hadoop / Hive era tooling we still reference —
cluster and Hive / HBase admin consoles, ETL helpers, and cron scheduling for fleets of machines.

> This organization hosts **forks of upstream projects**. Original development happens in the
> upstream repositories linked below; the forks are kept here for reference and occasional patches.

---

## 🧰 Projects

| Project | What it does | Stack | Upstream |
| --- | --- | --- | --- |
| [CronHub](https://github.com/openbaofeng/CronHub) | Web console to schedule, monitor and control crontabs across many machines | HTML / Web | [machanic/CronHub](https://github.com/machanic/CronHub) |
| [CronHub_daemon](https://github.com/openbaofeng/CronHub_daemon) | Slave agent that executes CronHub instructions on each machine | Java | [machanic/CronHub_daemon](https://github.com/machanic/CronHub_daemon) |
| [easyhadoop](https://github.com/openbaofeng/easyhadoop) | Hadoop ecosystem management repository | PHP | [xianglei/easyhadoop](https://github.com/xianglei/easyhadoop) |
| [phpHiveAdmin](https://github.com/openbaofeng/phpHiveAdmin) | phpMyAdmin-style Hive administration and query tool | PHP | [xianglei/phpHiveAdmin](https://github.com/xianglei/phpHiveAdmin) |
| [phphbaseadmin](https://github.com/openbaofeng/phphbaseadmin) | HBase admin console over the Thrift interface (grants, table records) | PHP (CodeIgniter) + Python (CherryPy / Kazoo) | [hivefans/phphbaseadmin](https://github.com/hivefans/phphbaseadmin) |
| [ComETL](https://github.com/openbaofeng/ComETL) | A simple ETL tool for Hadoop users | Python | [zhuyeqing/ComETL](https://github.com/zhuyeqing/ComETL) |
| [happyetl](https://github.com/openbaofeng/happyetl) | MapReduce helpers that land analysis results in HDFS or databases | Python | [lilisong/happyetl](https://github.com/lilisong/happyetl) |

## 📝 Notes

- Only CronHub and its daemon saw activity after 2020; the remaining projects date from 2012–2016
  and are kept for reference.
- `phpHiveAdmin`'s PHP edition is deprecated upstream — a Python rewrite was planned.
- `happyetl` originated at [www.happyetl.net](http://www.happyetl.net).
- The PHP admin consoles target the Hadoop 0.2x / Hive 0.7 era; expect to adapt them for modern stacks.

## 🔗 Links

- Organisation: [github.com/openbaofeng](https://github.com/openbaofeng)
- Upstream authors: [machanic](https://github.com/machanic) · [xianglei](https://github.com/xianglei) · [hivefans](https://github.com/hivefans) · [zhuyeqing](https://github.com/zhuyeqing) · [lilisong](https://github.com/lilisong)

---

*This organization profile is maintained in [.github](https://github.com/openbaofeng/.github) — feel free to open a PR to suggest updates.*
