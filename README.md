# QazTrap

Independent developer based in Astana, Kazakhstan. I work in accounting and build tools for the tasks I repeat across client companies.

My main project is **[STOLDOM](https://stoldom.site/)**. It started with a recurring question when importing bank statements into 1C. Which transactions can I prepare in bulk, and which ones need a closer look?

[Project notes](PORTFOLIO_README.md) · [Learning and certificates](CERTIFICATES.md) · [Telegram](https://t.me/asiqpai)

## Selected projects

| Project | What I built | Status |
| --- | --- | --- |
| [STOLDOM](https://github.com/QazTrap/stolichny-dom-) | A browser workspace for reviewing bank statements, reconciling records and preparing documents for 1C | In active development |
| [QazLedger AI](https://github.com/QazTrap/qazledger-ai-moneygraph#accounting-workflow) | An accounting assistant that explains transaction classifications and creates unposted 1C drafts after review | Working prototype |
| [MoneyGraph](https://github.com/QazTrap/qazledger-ai-moneygraph/blob/main/PIPELINE_README.md) | A Python pipeline and interactive viewer for investigating transaction networks | HackAlem AI prototype |
| [Asiqpai](https://app.asiqpai.site/) | A Telegram Mini App for listening to music, submitting tracks and experimenting with vocals | Music app with a studio beta |
| [Асықпай](https://asiqpai.site/) | A silver coin catalogue, auction interface and calculator for collectors in Kazakhstan | Web project |

## A closer look at STOLDOM

A statement can contain several payments to the same counterparty. The name alone may tell me very little about which contract or 1C document belongs to each payment.

I built a review table that keeps the bank’s original payment description next to the proposed accounting fields. I can filter incomplete rows, check the counterparty, correct a match and export the reviewed entries. The browser parses the original statement locally.

The same company details can fill an invoice, a service agreement and a termination agreement. That saves me from typing the same bank account and company ID into several documents.

[Open STOLDOM](https://stoldom.site/) · [Browse the source](https://github.com/QazTrap/stolichny-dom-) · [Read the project notes](PORTFOLIO_README.md#stoldom)

## A result from MoneyGraph

On the HackAlem dataset, one local run processed **2,248 nodes and 3,119 directed edges**. The pipeline found 91 communities and produced a shortlist of 20 nodes for review. An analyst can select a node, inspect the evidence behind its ranking and trace incoming and outgoing transfers.

[Pipeline code](https://github.com/QazTrap/qazledger-ai-moneygraph/blob/main/pipeline/pipeline.py) · [Interactive viewer code](https://github.com/QazTrap/qazledger-ai-moneygraph/blob/main/pipeline/viewer.py)

## Learning and participation

- **Arizona State University** · Entrepreneurship Foundations, 2026 cohort. [View my course card](assets/asu-entrepreneurship-foundations-2026.png)
- **HackAlem AI** · Hackathon participant, October 2026. [View participation certificate (PDF)](assets/HackAlem-AI-Certificate.pdf)

## Contact

[GitHub · QazTrap](https://github.com/QazTrap) · [Telegram · @asiqpai](https://t.me/asiqpai)
