# Максим Самохвал

Київ · **Solution Architect & Database/SRE Lead** · 15+ років у корпоративному IT

Допомагаю компаніям розвʼязувати складні ERP-інтеграції, будувати контури консолідації даних та усувати критичні вузькі місця у високонавантажених базах даних і продакшен-інфраструктурі.

[LinkedIn](https://www.linkedin.com/in/maximsamokhval/) · [Telegram (@i_samokhval)](https://t.me/i_samokhval) · [Telegram-канал](https://t.me/+ZDmy_3OgSfswMDJi) · [maxim.samokhval@gmail.com](mailto:maxim.samokhval@gmail.com)

---

### Шлях і фокус

`Business Analyst` → `QA & Load Testing Lead` → `Head of Support` → `Head of R&D (COBIT 5, ATAM)` → `Solution Architect & Database/SRE Lead`

- **Архітектура та інтеграції:** асинхронні шини (**Python / AMQP / Outbox / Azure**), ідемпотентність, `DLX`/`DLQ`, багатосубʼєктна консолідація даних (**Medallion: Bronze / Silver / Gold**).
- **СУБД та SRE:** **MS SQL Server** (`Memory Clerks`, `PLE`, `TempDB`, `LPIM`/`IFI`, `RCSI`, `Query Store`, `Always On AG`), **PostgreSQL** (`autovacuum`, `pg_stat_statements`, `bloat`, `Patroni`, `PgBouncer`), PITR, **Windows Server / Linux** та хмарний FinOps/Right-Sizing.
- **Highload ERP та процеси:** кластери **1С:Підприємство** (`rphost`, `rac`, технологічний журнал), `ATAM`, `ADR`, `COBIT 5`, `Gitea + SonarQube` quality gates, міграції `Expand–Contract`, SLI/SLO та Error Budget.

### Практичні задачі, які вирішую в продакшені

- **Внутрішній OOM у MS SQL Server (`Error 701`) при вільній RAM ОС** — діагностика витоків `CACHESTORE_SQLCP` (`InUsePages`) через DMV і `Extended Events`, впровадження No-Restart Gate та незалежного алертингу.
- **Прихований хмарний Disk IOPS Throttling при «спокійному» CPU** — виявлення burst-лімітів і shaping сховищ через по-томний PerfMon та еталон `DiskSpd` (8 KB 75/25) із виправленням затримок без переплати за зайві vCPU.
- **Розвʼязка 10+ ERP-інтеграцій та фінансова консолідація** — перехід від крихких синхронних обмінів до асинхронної шини (`Python + AMQP + Outbox`) і тришарової архітектури `Medallion` без блокування OLTP-баз.
- **Системна інженерія замість «гасіння пожеж»** — запуск архітектурних `ATAM`-ревʼю й `ADR`, автоматичних quality gates і безпечних релізів без нічних відкатів.

### Як я працюю

- **Спочатку факти, потім рестарт** — локалізація першопричини за телеметрією, DMV та метриками до будь-яких інвазивних дій у продакшені.
- **Ізоляція відмов** — асинхронні межі, ідемпотентність, `DLQ` та міграції `Expand–Contract` замість крихкої звʼязності.
- **Прозорі компроміси** — явна фіксація архітектурних рішень (`ADR`/`ATAM`) і балансування надійності через SLI/SLO та Error Budget.

### Вибрані публічні репозиторії

- [HTTPtoAMQPBridgeMiddleware](https://github.com/maximsamokhval/HTTPtoAMQPBridgeMiddleware) — production-ready Python middleware для асинхронної інтеграції RabbitMQ (AMQP) з HTTP-сервісами (1С, ERP, legacy).
- [bsl-atlas](https://github.com/maximsamokhval/bsl-atlas) — MCP-сервер для 1С/BSL: векторний пошук, структурний індекс і граф викликів.
- [archiDocs](https://github.com/maximsamokhval/archiDocs) — довідник і матеріали для архітектурного опису систем.
- [audit-checklist](https://github.com/maximsamokhval/audit-checklist) — чеклісти, SQL/CLI-скрипти й runbook-и для аудиту та налаштування 1С, MS SQL, PostgreSQL, Windows і Linux.
- [Automation-Community](https://github.com/maximsamokhval/Automation-Community) — репозиторій спільноти інженерів автоматизації.

### Як можу допомогти

- **Second Opinion** — незалежний розбір телеметрії, конфігурацій або архітектури перед релізом чи масштабуванням.
- **DB & Infrastructure Audit / Triage** — глибокий аудит MS SQL Server, PostgreSQL, кластерів 1С, IOPS/сховищ, HA/DR та оптимізація хмарних ресурсів.
- **Архітектурний консалтинг** — проєктування інтеграційних контурів, `Medallion`-аналітики, `ATAM` / `COBIT 5` і `CI/CD`.

---

[maxim.samokhval@gmail.com](mailto:maxim.samokhval@gmail.com) · [Telegram (@i_samokhval)](https://t.me/i_samokhval) · [Telegram-канал](https://t.me/+ZDmy_3OgSfswMDJi) · [LinkedIn](https://www.linkedin.com/in/maximsamokhval/)
