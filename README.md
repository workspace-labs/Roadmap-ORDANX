# Roadmap · ORDANX

![Roadmap ORDANX: how WorkSpace Labs works, step by step. A shelf holding the meeting form, the workflow, the documents, the plan and the app.](media/roadmap-ordanx-hero.jpg)

**A store-keeping app for anyone who keeps a store:** a small shop, a workshop, an office supply room, a club or a home.

**It works both ways:** private on your own device, or online, so customers can see prices and order and suppliers can confirm orders.

> **The goal:** One idea, made to help everyone who keeps a store, wherever they are.

This repository shows **how WorkSpace Labs works**, step by step, on a real project. Every step leaves evidence here: the meeting notes, the workflows, the documents and the pictures, on the day they happened. The app's code is private.

Built by **Mohammad and his AI agents** at [WorkSpace Labs](https://github.com/workspace-labs).

---

## Where it is now

| | |
|---|---|
| **Version** | 0.1.0, the start of ORDANX for everyone |
| **Started from** | a private store app Mohammad built for himself |
| **Runs on today** | Mac · Samsung Android tablet |
| **Will run on** | iPhone · iPad · Android · Mac · Windows |
| **Languages** | English · Arabic |
| **Works** | Private and offline on your device: ready · Online: being built |

## How WorkSpace Labs works

Every stage follows the same road, and nothing moves to the next step without the client's yes:

1. **Client meetings:** the goal, the people, how the work runs today, then the needs. As many meetings as each stage needs.
2. **Workflow:** how the work runs today, A to Z, with the gaps found. Then how it will run after the change.
3. **Documents:** what we build and why, what it is built with, the look, the data, security and the build plan.
4. **Build:** an AI agent builds one small step at a time.
5. **Review:** a second AI agent reviews the work and tries to break it.
6. **The client tries it** with his own eyes, and only then is it installed.

The tools for each step are WorkSpace Labs' own skills, and most are public:

| Step | Skill |
|---|---|
| Workflows | [workflow-project](https://github.com/workspace-labs/workflow-project) |
| Meetings and documents | [project-docs](https://github.com/workspace-labs/project-docs) |
| Screens, step by step | [frameflow](https://github.com/workspace-labs/frameflow) |
| Every window described | [introflow](https://github.com/workspace-labs/introflow) |
| Trying to break it | [break-it](https://github.com/workspace-labs/break-it) |
| Checks before release | [checkflow](https://github.com/workspace-labs/checkflow) |

## The evidence, in order

| # | Date | Step | Evidence |
|---|---|---|---|
| 1 | 4 Dec 2026 | Client meetings 1 and 2: the goal, the people and today's work | [Meeting notes](evidence/01-client-meeting/meetings-1-and-2.md) |
| 2 | 4 Dec 2026 | Workflow: how a store works today, before ORDANX (3 parts, 4 gaps found) | [Workflow PDF](evidence/02-workflow-today/workflow-store-today.pdf) |
| 3 | 4 Dec 2026 | Client meeting 3: the needs and the new way. The filled meetings form, meetings 1 to 3 (7 pages) | [Meetings form PDF](evidence/03-client-meetings-form/client-meetings-form-1-to-3.pdf) |
| 4 | 5 Dec 2026 | The open questions from meeting 3, answered: what ORDANX will not do, where it runs, sign-in, payments and customers’ data | [Meetings form PDF, pages 6 and 7](evidence/03-client-meetings-form/client-meetings-form-1-to-3.pdf) |
| 5 | 16 Dec 2026 | Decision maps: every decision so far as cards, joined by lines that say how one led to the next. One map for the whole project, then one each for the meetings, the PRD, the store rules and the TRD (in progress) | [Overview](evidence/05-decision-maps/decision-map-0-overview.png) · [Meetings](evidence/05-decision-maps/decision-map-1-meetings.png) · [PRD](evidence/05-decision-maps/decision-map-2-prd.png) · [Store rules](evidence/05-decision-maps/decision-map-3-store-rules.png) · [TRD](evidence/05-decision-maps/decision-map-4-trd.png) · [All five (PDF)](evidence/05-decision-maps/decision-maps-all.pdf) |
| 6 | 16 Dec 2026 | App screen wireframes: the 11 screens release 1 needs, drawn in grey boxes, each named after the PRD line it serves and the check it must pass | [Page 1](evidence/06-app-screen-wireframes/app-screens-1.png) · [Page 2](evidence/06-app-screen-wireframes/app-screens-2.png) · [PDF](evidence/06-app-screen-wireframes/app-screens-wireframes.pdf) |

### How the decisions connect

Every card is a decision, and every line says why it led to the next. Dashed cards are still open.

![ORDANX decision map: the idea, what it does, how it is built and what that means for release 1](media/decision-map-overview.png)

### The screens of release 1, as wireframes

Grey boxes only: what is on each screen and where. The look comes later, from the design brief.

![ORDANX wireframes, page 1: Excel import, stock, alerts, reorder, supplier confirm, customer orders](evidence/06-app-screen-wireframes/app-screens-1.png)

![ORDANX wireframes, page 2: customer shop, automatic replies, customer data, reports and backup, start screen](evidence/06-app-screen-wireframes/app-screens-2.png)

### How a store works today, before ORDANX

![The map: three parts of a store's work today](media/workflow-today-2.png)

![Part 1: stock in and out](media/workflow-today-3.png)

![Part 2: count and reorder](media/workflow-today-4.png)

## What ORDANX starts with

ORDANX began as Mohammad's private store app. These windows are where the journey starts; from 0.1.0 on, every change is shown here, step by step.

| Window | What you do there |
|---|---|
| **Overview** | See what needs you today, your activity over the last 12 weeks, and the store at a glance. |
| **Stock** | Every item on its shelf, with a photo, a quantity and a minimum. Take, add, move and count. |
| **Places** | The store's places, nested (room → shelf → box), with a photo and how full each one is. |
| **Requests** | What people asked for, waiting for a yes or a no. |
| **Tasks** | The store's jobs by day, repeating jobs, a **Day plan** that shows one job at a time, and a manager **Day report** (A4 or PDF). |
| **Orders** | Low stock grouped by supplier; ORDANX writes the order message for email or WhatsApp. |
| **History** | Every movement in and out, the busiest items first, searchable. |
| **Settings** | Language, night or daylight, sign-in, messages and backups. |

**Also:** QR and barcode labels for items and places · a count with a check of the differences · sign-in on the device (fingerprint on the tablet) · short messages at four moments of the day · a backup of all data every day, and restore.

## Roadmap

| Step | What | Status |
|---|---|---|
| 1 | **This roadmap:** every step, with evidence | ⏳ Now |
| 2 | **Excel:** bring your items in from a spreadsheet, tested from 100 items up | ⏳ Next |
| 3 | **Check everything:** every window checked before release; clearer cards and text | ⏳ Planned |
| 4 | **Default pictures:** a drawn picture for each product category | ⏳ Planned |
| 5 | **Online:** customers see prices and pre-order; staff reorder; automation | ⏳ Planned |
| 6 | **Apple store** | ⏳ Last |

## Promises

- **Your choice.** Keep everything private on your own device, or go online to sell and reorder.
- **Safe with data.** Daily backups, manual export and restore, and a warning before anything is lost.
- **For everyone.** Plain shop words, two languages, keyboard and touch, readable contrast.
- **Proven, not promised.** Every step is checked before it reaches you, and the evidence is here.

---

© 2026 WorkSpace Labs. All rights reserved. ORDANX is not open source; this repository holds only text and pictures.
