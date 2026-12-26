# Prince Anirah

I've run Dynamics 365 Finance & Operations for 5+ years: environments, releases, security, integrations, and the SQL Server databases behind them.

I've worked on an ERP from several sides:

- **Moving to a new system.** I worked on a company's move from Infor to Dynamics 365: the environments, the code going in, and the months of support after go-live.
- **Orders coming in.** I set up and managed EDI with Home Depot, Lowe's, Tractor Supply and Do it Best, from bringing on a new trading partner to the daily flow of purchase orders, confirmations, ship notices and invoices.
- **The database underneath.** I'm a SQL Server DBA: performance, backups, high availability and recovery. I've also had younger DBAs reporting to me.
- **Reports going out.** I was a BI and reporting analyst in healthcare, building executive dashboards in Sisense and Power BI.

So I know where an order enters, where it lives, and what the CFO sees at the end.

I look at an ERP the way a DBA looks at a database. Someone has to keep it healthy, decide what changes and when, know what it costs, and make sure an update never lands on top of month-end close. That is the work I care about.

### Projects

| Project | The question it answers |
|---|---|
| [Data migration lab](https://github.com/princeanirah/d365-data-migration-lab) | How do you prove nothing got lost when you move to a new system? |
| [ERP operating plan](https://github.com/princeanirah/erp-operating-plan) | How do you keep changing an ERP without getting in the way of the people closing the books? |
| [ERP budget and partners](https://github.com/princeanirah/erp-budget-and-partners) | What does it cost to run an ERP, and who decides on each contract before it renews? |
| [Moving from Infor to Dynamics 365](https://github.com/princeanirah/infor-to-dynamics-365) | How do you move a company onto a new ERP without stopping the trucks? |
| [ERP integrations](https://github.com/princeanirah/erp-integrations) | How do you find out something broke before your customer calls? |
| [ERP access and audit](https://github.com/princeanirah/erp-access-and-audit) | Who can get into the system, who said yes, and can you prove it? |
| [TFVC to Git](https://github.com/princeanirah/tfvc-to-git) | How do you move your ERP's code to a new home without losing a change? |

Every project in this list is a real process that companies go through. I work through each one on my own, with a made-up company and made-up data, so nothing comes from an employer or a client.

### From my own work

| Guide | The question it answers |
|---|---|
| [D365 service updates](https://github.com/princeanirah/d365-service-updates) | How do you take a Microsoft update without your users noticing? |
| [Upgrading SQL Server in place](https://github.com/princeanirah/sql-server-upgrade) | How do you upgrade a database server in one night, and know you can still get back? |

These two come from my own experience. No employer is named, and none of their data is in here.

### How I think an ERP should be run

- **Releases follow the finance calendar.** Nothing goes in during month-end, quarter-end or year-end close unless something is broken and finance agrees.
- **Start with the business problem.** When finance asks for a change, check whether standard setup already covers it before anyone writes code.
- **We find a failed order before the customer does.** Every EDI error raises an alert and has a name next to it.
- **Every license has an owner and a reason.** Review them before the renewal, while there is still time to change the number.
- **Access has an end date.** Partners get what the job needs, and it comes off when the job is done.
- **Vendors work to a scope, a date and a named person on our side.**

I decide what gets built, I test it, and I stand behind it. AI tools like Claude help me draft scripts and documents. The decisions and the troubleshooting are mine.
