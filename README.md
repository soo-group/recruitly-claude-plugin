# Recruitly for Claude

Recruitly is the operating system for recruitment agencies: CRM, ATS, sourcing and marketing, with an AI phone system
and an AI meeting assistant built in. One platform, one database, one bill.

Connect Recruitly to Claude with one address. Search, add candidates and clients, update records, move pipelines, log
notes and design campaign emails by asking. Free on every plan.

## What is in the plugin

- **The Recruitly connector.** A remote MCP server at `https://mcp.recruitly.dev/mcp`. Claude uses it to read and update
  candidates, contacts, companies, jobs, pipelines, placements, timesheets, statements of work, projects, email campaigns,
  mailing lists, reports and account setup.
- **Eleven skills.** Each one tells Claude the order of a whole job and which connector tools do each step.

| Skill | The job |
|---|---|
| `fill-a-job` | Work a job from brief to interview: find candidates, review applications, build the pipeline, send CVs to the client, book interviews |
| `timesheet-month-end` | Close a month of contractor timesheets: see what is missing, remind, approve, raise invoices and chase unpaid ones |
| `timesheet-setup` | Set up timesheets for the agency and for a placement: payment terms, emails, overtime rules, umbrella companies |
| `statement-of-work` | Run a fixed-price project: the proposal, deliverables, sign-offs, time, invoices and change requests |
| `project-board` | Run a Loops project board: people, cards, owners and due dates |
| `email-template` | Design a marketing email and save it as a campaign email template |
| `drip-campaign` | Write a sequence of emails, SMS, WhatsApp messages and tasks, save it as a draft, add or stop people |
| `mailing-list` | Build a mailing list from the people you describe, ready for a campaign |
| `clean-up-duplicates` | Find and merge duplicate records, archive records nobody needs, tidy tags |
| `pulse-report` | Answer a reporting question with exact numbers, then save, share, schedule or export the report |
| `account-setup` | Set up or review an account: agency profile, pipelines, pick lists, tags, teams, offices and email signature |

The plugin has no hooks, no commands, no agents and no code that runs on your computer.

## What you need

- A Recruitly account. Sign up at https://recruitly.io.
- A Super user decides in **AI Assistant Access** in Recruitly whether assistants may make changes, send and delete.
  Each is a separate switch.

## Connect

1. Add the plugin in Claude.
2. Open the Recruitly connector and choose Connect.
3. Sign in with your Recruitly login. Sign-in uses OAuth 2.0 on `mcp.recruitly.dev`; Claude never sees your password.

Claude then acts as you: it sees the records you can see and can change only what your role and your account's
AI Assistant Access switches allow.

## What the plugin sends and where

- Requests go to one place: `https://mcp.recruitly.dev`, the Recruitly connector. It reads and writes your Recruitly
  account on your behalf.
- The plugin fetches nothing else and stores nothing on your computer.
- Before a step that emails someone, the skills tell Claude to say who gets the email and wait for your yes.
- Recruitly records each tool call by name and whether it worked, not its content, so an agency can see how its
  connector is used.

## AI models

Some Recruitly tools pass your request to another AI model, and that model writes the answer: AI Match, AI fields,
scorecard answers, website looks and Simi's summaries. Recruitly runs those models through Cloudflare AI Gateway, on
Google Gemini 3.5 Flash and similar models. Claude does not write those answers.

Privacy policy: https://recruitly.io/privacy-policy

## Help

- Recruitly for Claude: https://recruitly.io/mcp-for-claude
- The full tool list: https://recruitly.dev/integrations/mcp/
- Help centre: https://help.recruitly.app
- Email: support@recruitly.io

## Licence

MIT. See `LICENSE`.
