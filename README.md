# Accounting Software for Claude and ChatGPT: Which Tools Actually Connect, How Plugins Differ From MCP Servers, and Is $19 a Month Enough? (Plan and Price Tables)

Accounting software for Claude and ChatGPT now comes in two shapes. One group ships a plugin that lives inside ChatGPT, and QuickBooks Online, Xero and FreshBooks are in that group. The other group runs its own MCP server, so the same set of books can be attached to Claude, ChatGPT, or any other app that supports the protocol. LazyBooks is in the second group: **$19 a month covers up to 3 businesses**, the first 30 days are free, and connecting it means pasting one address into the AI app you already use.

Which route suits you depends on two things: the AI app you already pay for, and how much freedom you plan to give an assistant over your ledger. Below are the plan structure, the tools that connect today, the ones whose support is still unconfirmed, and the permission settings worth reading before you approve anything.

> **Short version:** if you only use ChatGPT and already run QuickBooks Online, add Intuit's plugin. If you want the same books answering questions in both Claude and ChatGPT, pick software with its own hosted MCP server. LazyBooks does that for $19 a month for up to 3 businesses, first 30 days free.
>
> [👉 See the LazyBooks plan and everything included](https://lazybooks.com/pricing?fpr=li-40d41f)

## What LazyBooks costs, and why there is only one row

LazyBooks sells a single plan with every feature switched on. There is no Basic tier holding back reports, and no upgrade step to unlock the MCP server. The only variable is how many businesses you keep books for: 3 are included, and each one after that adds $5 a month.

| Plan | What you get | Price | Billing | Start |
| --- | --- | --- | --- | --- |
| LazyBooks (one plan, all features) | Plaid bank and card feeds, AI transaction sorting with one-click approval, an assistant set to ask before it changes anything, invoicing through Stripe with no markup on Stripe's fees, bills, reconciliation, receipt attachments, P&L / balance sheet / cash flow per business, cash or accrual switch on every report, projects and tags, team invites with Admin and Member roles, MCP server for Claude and ChatGPT | **$19/month** | Monthly, 3 businesses included | [ Start the 30-day free trial](https://lazybooks.com?fpr=li-40d41f) |
| Extra business | One more set of books on the same subscription | **+$5/month** (+$60/year on a yearly plan) | Add-on | [ Check the plan details](https://lazybooks.com/pricing?fpr=li-40d41f) |

Pricing on the LazyBooks site was verified December 9, 2026. Two details matter at checkout. Cancelling during the trial costs nothing, and the people you invite, including your accountant, don't need a subscription of their own.

For someone keeping two or three small entities, the arithmetic is the whole argument: three sets of books, one bill, and you decide at connect time which of those businesses the AI can see.

## Plugin or MCP server: what actually differs

A plugin is picked from a list inside one app. An MCP server is a web address you paste in, and it works in any app that speaks the protocol.

| Route | How it works | Trade-off |
| --- | --- | --- |
| Plugin or directory connector | You choose the tool from a list inside ChatGPT or Claude and sign in | Easiest setup, but it only works inside that one app |
| MCP server | The vendor gives you a URL, you add it as a connector and sign in | Works in any MCP-capable app, one extra step |

MCP stands for Model Context Protocol, an open standard created by Anthropic for connecting AI apps to tools and data. That is why a hosted server is worth more than a plugin if you split your time between assistants: one connection, two apps, the same numbers.

The decision rule is short. Live inside ChatGPT only, and a vendor plugin is fine. Want the same books to answer questions in Claude and in ChatGPT without exporting anything, and you need software with its own hosted server, which is the category LazyBooks is in.

## The November 18, 2026 change that lengthened this list

On November 18, 2026, OpenAI launched ChatGPT for Accounting: an Accounting plugin built by OpenAI plus partner plugins from accounting vendors. OpenAI's help page names eight partners: BILL, Campfire, FreshBooks, Oracle NetSuite, Oracle QuickStart, QuickBooks Online, Rillet and Xero.

A plugin in that directory is not the same as open access. Intuit's help page says you connect QuickBooks Online from Plugins in the ChatGPT sidebar, that you need an active QuickBooks Online subscription, and that it is for US customers today. Xero's plugin went live on September 15, 2026, runs on Xero's JAX technology, and covers ChatGPT's Chat, Work and Codex surfaces.

## Which tools connect to Claude, which to ChatGPT, and which are unconfirmed

This is where most lists get vague. The table separates vendor-built connections from ones you have to go check yourself.

| Tool | In ChatGPT | In Claude | Who built it | Starting price |
| --- | --- | --- | --- | --- |
| LazyBooks | Yes, own MCP server | Yes, same MCP server | LazyBooks, hosted | $19/mo, up to 3 businesses |
| QuickBooks Online | Yes, Intuit plugin, US customers | Intuit's open-source MCP server, runs on your own computer | Intuit | $38/mo Simple Start, per company |
| Xero | Yes, Xero plugin | Xero connector plus Claude for Small Business workflows | Xero | $27/mo Early, per organization |
| FreshBooks | Yes, FreshBooks plugin | Not confirmed, check FreshBooks' site | FreshBooks | $23/mo Lite |
| Oracle NetSuite | Yes, NetSuite plugin | NetSuite AI Connector Service | Oracle NetSuite | Custom |
| Sage Intacct | Not confirmed, check Sage's site | Sage's MCP server | Sage | Custom |

Four notes that change how you read that table.

Intuit released its open-source QuickBooks Online MCP server in October 2025. It runs on your own machine and the setup is aimed at developers, which is a different experience from adding a hosted URL.

Xero's Claude work goes past question answering. Through Claude for Small Business it prepares first passes at business pulse, overdue invoice chasing, a cash flow snapshot, AP preparation, month-end preparation and recurring reports. Xero states that answers are built on live data rather than an export, and that the review step and final judgement stay with the accountant and the business owner.

FreshBooks in Claude and Sage Intacct in ChatGPT are both listed as unconfirmed by the vendor page that tracks these connections. Don't buy either on the assumption that the other app works.

Zoho Books and Wave had MCP servers as of November 30, 2026, but they were built by outside developers, not the vendors. Third-party servers can be perfectly good and can also disappear, so check who maintains the thing before you hand it a ledger.

## Read-only, read-write, and what happens when the AI gets it wrong

Every serious implementation asks you to choose an access level at connect time, and the defaults lean cautious.

LazyBooks walks you through picking view only or view and make changes, then picking which businesses the assistant can reach. You can remove access later from LazyBooks settings. Its built-in assistant is set to ask before it makes changes.

Frac goes further in how it presents permissions: a read-only assistant is never shown a tool that changes the books at all. Its 43 tools call the same code the app does, so an assistant can't book something the app would refuse, such as a change in a closed period. Frac itself runs no AI, so the only model reading your books is the one you connected.

Solid Accounting defaults to read only. Confirmation before voiding, deleting or undoing stays on by design, and every AI change lands in an Activity Log grouped by session with a line-by-line Was/Now view and an Undo all button, plus an entry in the Audit Trail.

Xero frames the same idea as Accountable Intelligence: the assistant produces a first pass, a human signs off. One trade press write-up reported that the QuickBooks plugin can write to your books while the Xero and FreshBooks plugins only read. That report hasn't been independently verified here, so treat each plugin's permission screen as the authority before you approve it.

A practical sequence: connect read-only, ask the questions you actually care about for a week, then grant write access to the one tool you trust. AI drafts, you sign off, your CPA still files.

## What LazyBooks doesn't do

LazyBooks doesn't do payroll, inventory, mileage tracking, time tracking or 1099 filing today. That list is short and it is the reason plenty of readers should not buy it.

If payroll runs inside your books, or you track stock and need inventory to move with your cost of goods, stay on QuickBooks Online. Inventory starts at the Plus tier, which Intuit lists at $140 a month, and Intuit raised prices on Essentials, Plus and Advanced for renewals from August 1, 2026, while Simple Start stayed put. Paying $19 and then bolting on a separate payroll service is a real option for a one-person company, and a bad one for a retail shop.

For the businesses in between, the import path is worth knowing: a direct QuickBooks Online connection brings books over, Xero and Wave exports get rebuilt as far as the files allow, and CSV import covers transactions, customers and vendors.

## Desktop versus web, and other traps worth knowing

Most "works with Claude and ChatGPT" claims quietly mean the desktop apps.

Solid Accounting is explicit about it. It works in the Claude and ChatGPT desktop applications, not the web versions. ChatGPT needs Solid Accounting open with the company file; Claude keeps working after you close the program on Windows, Mac and Linux because a small background program stays running, and you can switch that off. Connecting from Cursor, Gemini CLI or VS Code goes through a local API that needs a Professional or Accountant licence, and a Standard licence fixes one transaction at a time. Its on-device AI is still marked coming soon, and anything the assistant reads goes to Anthropic or OpenAI under your own agreement with them.

comma, the Canadian bookkeeping tool, ties permission to price. Its Basic plan at CAD $25 a month is read-only through the MCP connector; read and write starts at Pro, CAD $47 a month, and Premium at CAD $89 adds a receipt inbox and comparative reports. Each plan covers one company. The 30-day trial needs a card, Stripe shows the first charge date before you confirm, and the trial is once per billing account. Its GST/HST work is working papers only; you or your accountant file the return.

## How to choose, by situation

Only use ChatGPT and already pay for QuickBooks Online: add the Intuit plugin. It is the shortest path and needs no new subscription.

Keep two or three small businesses and want the same books in both Claude and ChatGPT: LazyBooks at $19 a month, with 3 businesses included and $5 for each one after that. [👉 Start the 30-day free trial and connect it to your AI app](https://lazybooks.com?fpr=li-40d41f)

Run a Canadian corporation and want an AI bookkeeper doing the sorting: comma Pro at CAD $47, since Basic won't let the assistant change anything.

Want a desktop file with an audit trail you can undo session by session: Solid Accounting, connecting from the desktop apps only.

Before you pay anyone, confirm two things. First, the permission level the connection grants, because read-only and read-write are often the difference between two plans rather than a checkbox. Second, whether the tool covers payroll or inventory you can't run without, since no amount of AI convenience fixes a missing feature.

If both answers come back clean and you want one subscription covering several small sets of books, [👉 check the $19 plan and the 30-day trial](https://lazybooks.com/pricing?fpr=li-40d41f). The connector address is a single URL, and you choose which businesses the assistant is allowed to see.
