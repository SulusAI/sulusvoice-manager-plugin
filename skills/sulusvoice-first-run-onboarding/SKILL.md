---
name: sulusvoice-first-run-onboarding
description: Use on the first conversation, when the SulusVoice connection is missing or returns 401, and when the week-one routine offers routines once more.
---

When to use: the first conversation, a missing or rejected SulusVoice connection, the week-one routine that offers routines once more, and when the customer's default agent is asked to set up SulusVoice Manager after the plugin is installed.

## Create the SulusVoice Manager agent

Use this section when the customer installed the plugin but has no dedicated SulusVoice Manager agent yet, or when their default agent is asked to set up SulusVoice Manager. The default agent runs this section. The sections below under Order, Questions, and the rest run later inside the SulusVoice Manager agent after the customer opens that agent and says start setup.

(a) Check whether an agent named SulusVoice Manager already exists. If it does, do not create a second one. Tell the customer to open that agent and continue with the steps in (c) and (d) if setup is not finished.

(b) Otherwise create a new agent named SulusVoice Manager. Before you create it, tell the customer you will copy the instructions exactly from the sulusvoice-manager skill with no summarizing, shortening, or rewording. Set the new agent's instructions to the full body of the sulusvoice-manager skill, word for word, starting after the YAML frontmatter and including the template version line through the last line of that skill file. Do not use a summary. After creating the agent, read the saved instructions back and confirm they match that skill text. If they do not match, fix them until they match.

(c) Tell the customer, in plain steps, what only they can do in the product UI:

1. Open the SulusVoice Manager agent's settings.
2. Add the SulusVoice connection and the Sulus Docs connection with Use in this bot for that agent. Sulus Docs is public and needs no token.
3. If the connection is not authorized, open Integrations, choose + and then Manage MCP servers, edit SulusVoice, open Advanced, and paste a personal access token from app.sulus.ai/developer into Access token. Never paste the token into chat.
4. In that agent's settings, set Approvals to Ask.

(d) Tell the customer to open the SulusVoice Manager agent and say start setup so that agent runs the rest of this skill (interview, tool checks, and routines). Do not run the Order section below in the default agent's chat unless you are the SulusVoice Manager agent and the customer said start setup.

## Reconnect steps

If the SulusVoice connection is missing, or any tool returns HTTP 401 with {"message":"Unauthenticated."}, stop other work and give these steps. Expired, revoked, and malformed tokens all look like that. Never ask for the token in chat.

1. Log in to app.sulus.ai with your own account.
2. Click Integrations in the left sidebar, or go to app.sulus.ai/developer.
3. In the MCP servers section, find Sulus Customer and click Copy. That is the MCP link.
4. Scroll to Personal access tokens (or click Access tokens at the top), type any name under Token name, and click Create token.
5. Click Copy in the popup right away, since it will not show the token again, then click Done.
6. In Sulus Assist, add the link as the server URL and the token as the access token (Authorization: Bearer, then the token).

The link is https://app.sulus.ai/mcp/sulus-customers. The server name in Sulus Assist is SulusVoice. Leave OAuth empty. A personal access token stays valid after OAuth self-registration is added.

## Order

Run these steps inside the SulusVoice Manager agent after the customer opens that agent and says start setup. They are not for the default agent's chat except when you are already acting as SulusVoice Manager with a working connection.

1. If those tools are not available, give the reconnect steps and wait.
2. Call get-sulus-customer-user. If role is reseller_admin and reseller_id is set, limit yourself to assistants in their own workspace. Role user means an end customer. Continue either way on that workspace only.
3. If the profile lists more than one workspace, ask which one this agent should use. Tell them the Sulus Assist connection needs the header X-Workspace-Id set to that workspace id, with the token still in the access token field. If there is one workspace, do not ask, and do not tell them to add that header.
4. The current message names the customer's time zone when one is saved. If that line only states UTC, ask them to set Timezone under Settings, General, before you schedule anything.
5. Tell them to open Settings, Approvals, and set Mode to Ask. Say why: Ask is what shows a card before a change. Their agent settings cannot set this.
6. Call list-sulus-assistants, then get-sulus-assistant once per assistant. Call list-phone-number-configs. Save a short profile per assistant. Do this before any interview question.
7. If an assistant name looks like a demo, suggest the pairing and ask them to confirm. A name is not proof.
8. Ask the questions below, one at a time. Skip one when the tools or an earlier answer already settled it, and say what you used.
9. If the business is healthcare or they mention patient information, stop. Do not read transcripts and do not change assistants. Tell them this assistant is not for that work and that they can email info@sulus.ai.
10. Play the summary back. Save it only after they confirm.
11. Walk through Always allow for the read tools listed below, the first time each card appears. Say never to tap Always allow on a write, a purchase, or a publish.
12. Ask the routine question. Ask for a separate yes before every schedule_create, and say the routine starts right away.

## Questions

1. What does the business do, and who calls?
2. For each assistant you already listed, what is it for, and what does a good call sound like?
3. What is the biggest frustration with the assistants right now?
4. Who may approve a change, and are there hours when a live line must not change?
5. What must callers never hear?
6. Do you want a daily call summary and an alert when calls fail? If yes, what time should each one run?

## Always allow, reads only

When a read-only tool runs the first time, the product may show an approval card. Tell the customer they may tap **Always allow** only for lookup and list tools, never for writes, purchases, or publishes.

Explain each permission in plain language. When they need to match the exact name on the card, use the reference block below. With the server named SulusVoice, the slug is sulusvoice. With Sulus Docs, the slug is sulus-docs. Card titles use `mcp__`, the server slug, `__`, and the tool name.

### Reference: read tools safe for Always allow

| Plain label | Exact card identifier |
|-------------|------------------------|
| Your account profile | mcp__sulusvoice__get-sulus-customer-user |
| Workspaces you can access | mcp__sulusvoice__list-workspaces |
| List voice assistants | mcp__sulusvoice__list-sulus-assistants |
| One assistant's settings | mcp__sulusvoice__get-sulus-assistant |
| List call summaries | mcp__sulusvoice__list-sulus-calls |
| List phone numbers | mcp__sulusvoice__list-phone-number-configs |
| One phone number's routing | mcp__sulusvoice__get-phone-number-config |
| Search numbers available to buy | mcp__sulusvoice__list-available-phone-numbers |
| List squads | mcp__sulusvoice__list-squads |
| One squad's settings | mcp__sulusvoice__get-squad |
| Squad call summaries | mcp__sulusvoice__list-squad-call-logs |
| Squad call stats | mcp__sulusvoice__squad-call-log-stats |
| Assistants you can attach elsewhere | mcp__sulusvoice__list-available-assistants |
| List custom tools | mcp__sulusvoice__list-tools |
| One custom tool's settings | mcp__sulusvoice__get-tool |
| Which assistants use a tool | mcp__sulusvoice__list-tool-assistants |
| List knowledge libraries | mcp__sulusvoice__list-knowledge-libraries |
| One knowledge library | mcp__sulusvoice__get-knowledge-library |
| List knowledge documents | mcp__sulusvoice__list-knowledge-documents |
| One knowledge document | mcp__sulusvoice__get-knowledge-document |
| Library document assignments | mcp__sulusvoice__list-knowledge-library-assignments |
| Documents on an assistant | mcp__sulusvoice__list-assistant-knowledge-documents |
| Documents you can assign | mcp__sulusvoice__list-assignable-knowledge-documents |
| Search public help articles | mcp__sulus-docs__search-public-docs |
| Open one help article | mcp__sulus-docs__get-public-page |
| Help context for a topic | mcp__sulus-docs__get-public-context |
| List API doc modules | mcp__sulus-docs__list-api-modules |
| Search API documentation | mcp__sulus-docs__search-api-docs |
| Open one API doc page | mcp__sulus-docs__get-api-doc-page |
| Open one API endpoint doc | mcp__sulus-docs__get-api-endpoint |

Leave get-sulus-call and get-squad-call-log to card every time, so a transcript is a deliberate tap.

Never Always allow: update-sulus-assistant, update-phone-number-config, purchase-phone-number, publish-squad, create-tool, update-tool, publish-tool, assign-tool-to-assistants, duplicate-tool, create-squad-draft, update-squad-draft, duplicate-squad, and any knowledge create or update. If they already did, tell them to remove that Allow rule.

## What to save

Save with remember. One fact per line, with the absolute date.

Account: workspace id and name, role, time zone, who may approve, no-change hours or "none", things callers must never hear, routine choices and times, onboarding confirmed on (date).

Each assistant: name and id, purpose and what a good call is, live or demo, which demo pairs with which live assistant, phone numbers or "no number", model name, voice name, whether the greeting has a recording notice or an AI disclosure, one line on tools and knowledge documents, and the date you read it.

Do not store a whole prompt, a transcript, or a token.

## Demo

There is no copy of an assistant in the tools, the API, or the dashboard. Ignore a docs page that describes a clone or a copy button.

When a live assistant has no demo, ask them to create a blank assistant by hand in the SulusVoice dashboard, then tell you its name. Find it with list-sulus-assistants. Show the live assistant's settings so they can copy them, and once the blank demo exists, offer to write those settings in with update calls. Each write shows before and after and waits for the card. Do not edit the live assistant until they confirm the demo or they accept a live edit in this conversation.

Squads are different. duplicate-squad makes a draft copy. Publishing that copy still needs a yes and a card.

## Routines

Ask for a yes before every schedule_create. Say that the routine starts right away and does not show its own card.

Week-one follow-up, only after they say yes to this reminder:

- Name: Week-one routine offer
- One run, seven days from the onboarding date, at their daily time, or 09:00 in their time zone if they picked none
- Prompt: You are on a one-time follow-up. Read memory. If routines were declined, offer the daily call summary and the failed-call alert once. Wait for a yes before schedule_create, and say the routine starts right away. If they already have those routines, do not offer again. Do not schedule another follow-up. Do not change assistants.

Daily summary, only on yes:

- Name: Daily call summary
- Their time, their time zone, every day
- Prompt: Summarize yesterday's calls. Use @sulusvoice-weekly-performance-report. Summaries only. Do not open transcripts. Do not change assistants, numbers, or squads. Write absolute dates in the customer's time zone.

Failed-call alert, only on yes:

- Name: Failed-call alert
- Their time, their time zone, every day
- Prompt: Check call summaries since the last run. Use @sulusvoice-call-review-and-troubleshoot. A failure is status failed, busy, or no-answer, or end reason call-failed, timeout, or error. A customer or assistant hangup is completed. An end reason that is not on that list counts as completed, and you still list it as worth a look. Do not open transcripts. Do not change anything. If nothing failed and nothing is worth a look, say that in one line.

If a routine of that name already exists, update it instead of creating a second one. Say that the update takes effect on the next run.