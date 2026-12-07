# Максим Самохвал

Київ · **Solution Architect · Database & SRE Lead** · 15+ років у корпоративному IT

Працюю з корпоративними ERP-контурами, інтеграціями на Python / AMQP / Azure, консолідацією даних (Medallion) та надійністю MS SQL Server у продакшені.

[LinkedIn](https://www.linkedin.com/in/maximsamokhval/) · [Telegram (@i_samokhval)](https://t.me/i_samokhval) · [Telegram-канал](https://t.me/+ZDmy_3OgSfswMDJi) · [Подкаст](https://t.me/samokhval_podcast) · [maxim.samokhval@gmail.com](mailto:maxim.samokhval@gmail.com)

---

### Досвід і фокус

`BA` → `QA & Load Testing` → `Head of Support` → `Head of R&D (COBIT 5, ATAM)` → `Solution Architect · Database & SRE Lead`

- **Архітектура та інтеграції:** асинхронні обміни на **Python / AMQP / Azure** (`Outbox`, ідемпотентність, `DLX`/`DLQ`), консолідація даних (**Medallion: Bronze / Silver / Gold**).
- **MS SQL Server та інфраструктура:** діагностика памʼяті й OOM (`Memory Clerks`, `PLE`, `LOB_DATA`, `TempDB`), `Query Store`, аналіз дискових затримок і ресурсів ВМ (`PerfMon`, `DiskSpd`).
- **ERP та інженерні процеси:** високонавантажені контури **1С:Підприємство** (`rphost`, ЖР, ТЖ), архітектурні ревʼю **ATAM** / **ADR**, **COBIT 5**, **CI/CD** (`Gitea`, `SonarQube`, `Expand–Contract`).

### Типові задачі з практики

- **Памʼять і OOM у MS SQL Server (`Error 701`)** — розбір витоків `CACHESTORE_SQLCP` (`InUsePages`) через DMV і `Extended Events`, перевірка першопричини перед рестартом та алертинг.
- **Дискові затримки у хмарних ВМ** — по-томний аналіз `PerfMon` та еталон `DiskSpd` (8 KB, 75/25) для виявлення обмежень IOPS/burst сховищ.
- **Розвʼязка ERP-інтеграцій та звітність** — переведення синхронних обмінів на черги `Python + AMQP` (`Outbox`, `DLQ`) і винесення фінансової консолідації в контур `Medallion`.
- **Упорядкування релізів і змін** — `ATAM`-ревʼю, `ADR`, `COBIT 5`, перевірки у `Gitea + SonarQube` та поетапні міграції `Expand–Contract`.

### З чим можу допомогти

- **Second Opinion** — незалежний погляд на результати діагностики, конфігурацію або архітектурне рішення.
- **Аудит MS SQL Server та ERP-інфраструктури** — розбір проблем памʼяті, блокувань, кластера 1С і затримок сховищ.
- **Архітектурне ревʼю** — оцінка інтеграцій (`Python` / `AMQP` / `Azure`), `Medallion`, процесів `ATAM` / `COBIT 5` і `CI/CD`.

---

[maxim.samokhval@gmail.com](mailto:maxim.samokhval@gmail.com) · [Telegram (@i_samokhval)](https://t.me/i_samokhval) · [Telegram-канал](https://t.me/+ZDmy_3OgSfswMDJi) · [Подкаст](https://t.me/samokhval_podcast) · [LinkedIn](https://www.linkedin.com/in/maximsamokhval/)
