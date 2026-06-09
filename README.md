# Hiring Playbook Creator

A Claude skill that takes the transcript from a hiring kick-off meeting and automatically builds a full hiring playbook in Notion — including a job description, interview process, sourcing strategy, and role pitch.

---

## What it does

Give Claude the transcript from your kick-off call (fetched automatically from Granola, or pasted in manually), and it will create a complete set of Notion pages:

| Page | What's inside |
|---|---|
| **Parent Playbook** | Summary of the full hiring plan |
| **Job Description** | Formatted JD in V7's house style |
| **Kick Off Notes** | Transcript grouped by theme + raw notes |
| **Role Pitch** | Structured pitch to use with candidates |
| **Interview Process** | All interview stages with questions and good/bad/excellent answer guides |
| **Sourcing** | Boolean searches, target companies, job titles, LinkedIn messages, and email sequences |

---

## How to use it

1. Run your hiring kick-off meeting and make sure it's recorded in **Granola**
2. Open **Claude Desktop** with this skill installed
3. Say something like: *"Create a hiring playbook for the [Job Title] role"*
4. Claude will fetch the Granola transcript and build the full Notion playbook automatically

If the transcript isn't in Granola, you can paste it in directly when prompted.

---

## Requirements

- [Claude Desktop](https://claude.ai/download) with this skill installed
- Access to **Granola** (for automatic transcript fetching)
- Access to the **V7 Notion workspace** (the playbook is saved to the JDs & Hiring Playbooks page)

---

## Installing the skill

1. Download `SKILL.md` from this repo
2. In Claude Desktop, go to **Skills** and import the file
3. The skill will appear as **Hiring Playbook Creator**

---

## What gets created in Notion

The playbook is saved under:
**JDs & Hiring Playbooks → GTM / Operations / Engineering & Product** (whichever is relevant)

Each playbook is titled: `{Job Title} - Hiring Playbook - {Year}`
