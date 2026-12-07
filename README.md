<h1 align="center">Привіт 👋, я Максим Самохвал</h1>
<p align="center">
  <strong>Solution Architect · Database &amp; SRE Lead</strong><br />
  MS SQL Server · PostgreSQL · Highload ERP (1С:Підприємство) · Python / AMQP / Azure · Medallion
</p>

<p align="center">
  <a href="https://maximsamokhval.github.io/audit-checklist/"><img src="https://img.shields.io/badge/CoreAudit-Docs-1f6feb?style=for-the-badge&logo=readthedocs&logoColor=white" alt="CoreAudit Docs" /></a>
  <a href="https://maximsamokhval.github.io/audit-checklist/en/"><img src="https://img.shields.io/badge/English-Overview-2ea44f?style=for-the-badge" alt="English Overview" /></a>
  <a href="https://www.linkedin.com/in/maximsamokhval/"><img src="https://img.shields.io/badge/LinkedIn-Profile-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://t.me/i_samokhval"><img src="https://img.shields.io/badge/Telegram-@i__samokhval-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram" /></a>
  <a href="https://t.me/+ZDmy_3OgSfswMDJi"><img src="https://img.shields.io/badge/Telegram-Channel-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram Channel" /></a>
  <a href="mailto:maxim.samokhval@gmail.com"><img src="https://img.shields.io/badge/Email-Contact-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

---

## Про мене

**15+ років у корпоративному IT.** Пройшов повний інженерний шлях у продуктах і корпоративних системах:

> `Business Analyst` → `QA & Load Testing Lead` → `Head of Support` → `Head of R&D (COBIT 5, ATAM)` → `Solution Architect & Database/SRE Lead`

Спеціалізуюся на архітектурі корпоративних рішень, розвʼязці складних ERP-інтеграцій, побудові контурів консолідації даних і забезпеченні надійності високонавантажених баз даних та production-інфраструктури.

## Ключові напрямки експертизи

- **Enterprise Solution Architecture** — розвʼязка синхронних монолітів, асинхронні інтеграційні шини (**Python / AMQP / Outbox / Azure**), гарантії ідемпотентності, `DLX`/`DLQ`, багатосубʼєктна консолідація даних (**Medallion: Bronze / Silver / Gold**).
- **Database & SRE (MS SQL Server · PostgreSQL)** — глибока діагностика памʼяті й OOM (`Error 701`, `Memory Clerks`, `PLE`, `LOB_DATA`, `TempDB`), налаштування `LPIM`/`IFI`, `MAXDOP`/`CTFP`, `RCSI`, `Query Store`; тюнінг PostgreSQL (`autovacuum`, `pg_stat_statements`, `bloat`, `PgBouncer`), HA/DR (`Always On AG`, `Patroni`, PITR).
- **Highload ERP (1С:Підприємство) та інфраструктура** — аудит кластера (`ragent`/`rmngr`/`rphost`, CLI `rac`), технологічний журнал (`logcfg.xml`), аудит коду, запитів і RLS, IOPS forensics та Cloud/RAM Right-Sizing (`Windows Server`, `Linux`, `DiskSpd`, `fio`).
- **Engineering Governance та CI/CD** — впровадження `COBIT 5`, архітектурних ревʼю `ATAM` та `ADR`, конвеєрів `Gitea + SonarQube` quality gates, безпечних міграцій (`Expand–Contract`), моделей SLI/SLO та Error Budget.

## Флагманський проєкт — [CoreAudit: 1С · СУБД](https://github.com/maximsamokhval/audit-checklist)

Відкритий польовий стандарт для аудиту, SRE та налаштування production-середовищ **1С:Підприємство**, **MS SQL Server**, **PostgreSQL**, **Windows Server** і **Linux** ([сайт документації](https://maximsamokhval.github.io/audit-checklist/) · [English Executive Summary](https://maximsamokhval.github.io/audit-checklist/en/)):

- Інтерактивний [30-хвилинний експрес-аудит](https://maximsamokhval.github.io/audit-checklist/checklists/express-audit/) з паспортом системи та автоматичним знеособленням IP/хостів при експорті у Markdown.
- Покрокові [аварійні runbook-и](https://maximsamokhval.github.io/audit-checklist/checklists/incident-triage/) (OOM `Error 701`, lock-шторми, зависання `rphost`, переповнення `T-Log`/`TempDB`, аварії PostgreSQL).
- Перевірені read-only SQL/CLI-скрипти та [знеособлені кейси продакшену](https://maximsamokhval.github.io/audit-checklist/cases/).

## Інші публічні репозиторії

| Репозиторій | Опис |
| --- | --- |
| [audit-checklist](https://github.com/maximsamokhval/audit-checklist) | **CoreAudit** — інтерактивні чеклісти, runbook-и та довідник з аудиту й тюнінгу 1С, MS SQL, PostgreSQL, Windows і Linux |
| [HTTPtoAMQPBridgeMiddleware](https://github.com/maximsamokhval/HTTPtoAMQPBridgeMiddleware) | Production-ready Python middleware для інтеграції RabbitMQ (AMQP) з HTTP-сервісами (1С, ERP, legacy-системи) |
| [bsl-atlas](https://github.com/maximsamokhval/bsl-atlas) | MCP-сервер для 1С/BSL: векторний пошук, структурний індекс і граф викликів |
| [archiDocs](https://github.com/maximsamokhval/archiDocs) | Довідник та матеріали для архітектурного опису систем |
| [Automation-Community](https://github.com/maximsamokhval/Automation-Community) | Репозиторій спільноти автоматизаторів |

## Аудит та Second Opinion

Допомагаю командам вийти з режиму «гасіння пожеж» і провести незалежну перевірку перед релізом чи масштабуванням ([детальніше](https://maximsamokhval.github.io/audit-checklist/about/)):

- **Express Second Opinion** — розбір знеособленого `.md`-звіту [CoreAudit](https://maximsamokhval.github.io/audit-checklist/checklists/express-audit/) із пріоритетами виправлень.
- **Глибокий DB / Infrastructure Audit & Triage** — MS SQL Server, PostgreSQL, кластер 1С, IOPS/сховища, HA/DR та оптимізація хмарних ресурсів.
- **Архітектурне ревʼю** — оцінка інтеграційних контурів, data-архітектури (`Medallion`), `ATAM` / `COBIT 5` і `CI/CD`-пайплайнів.

## Контакти

- **Ділова пошта:** [maxim.samokhval@gmail.com](mailto:maxim.samokhval@gmail.com)
- **Telegram (особистий):** [@i_samokhval](https://t.me/i_samokhval)
- **Telegram-канал (інженерія, архітектура, SRE):** [Підписатися на канал](https://t.me/+ZDmy_3OgSfswMDJi)
- **LinkedIn:** [linkedin.com/in/maximsamokhval](https://www.linkedin.com/in/maximsamokhval/)
- **English Executive Summary:** [Solution Architecture &amp; DB SRE (`/en/`)](https://maximsamokhval.github.io/audit-checklist/en/)
