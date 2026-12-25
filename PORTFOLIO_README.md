# QazTrap · Project notes

[Portfolio home](README.md) · [Certificates](CERTIFICATES.md) · [Contact](https://t.me/asiqpai)

I build accounting tools in Kazakhstan and experiment with graph analysis, music software and web applications. These are some of the decisions behind the projects.

## STOLDOM

**Accounting workspace for Kazakhstan · JavaScript, Node.js, Express, 1C**

[Website](https://stoldom.site/) · [Repository](https://github.com/QazTrap/stolichny-dom-)

### Reviewing a bank statement

Banks export statements in different layouts. A file can contain several worksheets, and the date in the heading can refer to when the bank generated the report. The accountant needs the date of each transaction.

STOLDOM lets me check the column mapping before I work through the rows. I can then filter receipts and payments, inspect the original bank description alongside the counterparty and cash flow category, and see which entries still need attention. I can export a review spreadsheet or prepare data for 1C.

### Reusing company details

The company directory supplies the details for invoices and agreements. I choose the customer and the service provider separately. When I switch from a service agreement to a termination agreement, the original contract number and date carry over. The signing date and termination date stay separate.

The document editor supports Word export and A4 printing. For electronic invoice reconciliation, the website opens a companion service on the accountant’s computer.

### Other tools I use alongside STOLDOM

- **Saldo** is a Chrome extension for identifying companies in local account statements. It associates a company ID with a name, signatory and bank accounts. I can choose the account to print and transfer the directory between computers using a local backup.
- **DSB Pro Payroll** is an external 1C processing tool for reviewing monthly payroll. It compares tax, pension, social insurance and net pay amounts so I can investigate discrepancies by employee.

## QazLedger AI

**Accounting prototype · 1C Accounting for Kazakhstan, Node.js, Express, OpenAI API**

[Accounting workflow](https://github.com/QazTrap/qazledger-ai-moneygraph#accounting-workflow)

An outgoing bank transfer can be a payment to a supplier or a move between the company’s own accounts. Posting both the same way would distort the books.

The prototype suggests a classification and explains the choice. The accountant reviews the suggestion and selects the transactions to send to 1C. The integration checks for duplicates and creates **unposted drafts**. The accountant verifies and posts them in 1C.

## QazLedger MoneyGraph

**Transaction network analysis · Python, pandas, NetworkX, Parquet**

[Repository](https://github.com/QazTrap/qazledger-ai-moneygraph) · [Run instructions and results](https://github.com/QazTrap/qazledger-ai-moneygraph/blob/main/PIPELINE_README.md)

For the HackAlem AI challenge, I built a tool to help an anti-money laundering analyst decide where to start reviewing a network of transfers.

The pipeline builds a directed graph, measures incoming and outgoing flows, computes PageRank and betweenness centrality, and detects communities with Louvain. It assigns each node one of six roles.

| Role | Pattern to inspect |
| --- | --- |
| Consolidator | Funds arriving from multiple sources |
| Distributor | Funds moving out to multiple recipients |
| Transit | Funds passing through the node |
| Terminal | A point where the observed flow ends |
| Coordinator | A node connecting parts of the network |
| Peripheral | Limited involvement in the observed network |

The viewer lets an analyst search by graph ID, inspect adjacent transfers and read the evidence behind a role. The role score describes the assigned role. The priority score ranks nodes for review and does not estimate the probability of fraud.

The [documented local run](https://github.com/QazTrap/qazledger-ai-moneygraph/blob/main/PIPELINE_README.md) produced 2,248 node records, 91 communities and 20 priority results in about four seconds. The viewer loaded 3,119 edges. Runtime depends on the dataset and hardware. The challenge data is excluded from the repository.

## Asiqpai

**Music and creator tools · Telegram Mini App, JavaScript, TON**

[Open the music app](https://app.asiqpai.site/) · [Telegram bot](https://t.me/asiqpai_bot) · [Source](https://github.com/QazTrap/asiqpai)

As a music producer, I wanted listeners to be able to browse tracks and instrumentals inside Telegram. The app combines a music library and player with a submission flow for artists. It also supports a TON wallet connection.

The vocal studio beta breaks the recording process into four steps. Choose a beat, add a voice recording, adjust processing and listen to the result.

## Асықпай

**Silver coin catalogue and auctions · Kazakhstan**

[Open the collector site](https://asiqpai.site/) · [Source](https://github.com/QazTrap/asiqpai-site)

Collectors can browse silver coins, inspect individual issues and prepare auction listings. A calculator uses the alloy weight and fineness to estimate the value of the silver in a coin. Collectors can compare that figure with a seller’s asking price.

## ASIQ LIVE

**Private web chat**

I use this project to test small-group interactions across desktop and mobile browsers. It brings message replies, reactions, media sharing and online presence into a shared chat. A multiplayer card table includes its own chat so players can talk during a game.

[Back to the portfolio](README.md)
