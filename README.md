# SulusVoice Manager

SulusVoice Manager is a **Sulus Assist plugin** for customers who use **SulusVoice** on their own account. It adds guided skills and remote connections so your agent can help you review calls, tune assistants, manage phone routing, and run performance summaries. Sulus Assist reads the files in this repository at install time. Nothing from GitHub runs on your machines.

## Who it is for and what it does

You use this plugin if you have a SulusVoice workspace and want help from your Sulus Assist agent without giving up control of changes.

It connects your workspace to:

- The hosted **SulusVoice** customer server at `https://app.sulus.ai/mcp/sulus-customers` (your personal access token, never stored in this repo).
- The public, read-only **Sulus Docs** server at `https://docs.sulus.ai/mcp/sulus-docs-public` (no token).

It installs skills for first-run onboarding, safe edits, phone routing, prompt improvements, call review, and weekly reports.

The plugin does not create a dedicated agent by itself. After install, ask your default agent to set up **SulusVoice Manager**, then attach the connections on that new agent.

When **Approvals** is set to **Ask** on that agent, write actions show approval cards before anything changes.

## Install and start

1. Open **Sulus Assist** and go to **Integrations**.
2. Choose **+**, then **From GitHub**.
3. Paste: `https://github.com/SulusAI/sulusvoice-manager-plugin`
4. Choose **Preview**. Confirm the preview lists the servers and skills and that nothing is skipped.
5. Choose **Connect** to install the SulusVoice server.
6. Choose **Add skills** to add the plugin skills to your workspace.

After your organization approves the plugin for the marketplace, you can also install from **Browse**.

### Personal access token (once per workspace)

Never paste your token into chat.

1. Log in to [app.sulus.ai](https://app.sulus.ai) with your own account.
2. Open **Integrations** in the left sidebar, or go to [app.sulus.ai/developer](https://app.sulus.ai/developer).
3. Under **MCP servers**, find **Sulus Customer** and copy the link if needed (`https://app.sulus.ai/mcp/sulus-customers`).
4. Under **Personal access tokens** (or **Access tokens**), enter a **Token name**, then click **Create token**.
5. Click **Copy** in the popup immediately (the token is shown only once), then **Done**.
6. In **Sulus Assist**, open **Integrations**, choose **+** and **Manage MCP servers**, edit **SulusVoice**, open **Advanced**, and set **Access token** to your token.

If you have more than one workspace, the SulusVoice Manager agent may ask you to set the **X-Workspace-Id** header on that connection to the workspace you choose. A single-workspace account does not need that header.

### Create the agent and finish setup

1. In chat with your default agent, ask: **Set up SulusVoice Manager**. It should create an agent named SulusVoice Manager with the full instructions from the plugin skill, not a summary.
2. Open the **SulusVoice Manager** agent's settings and add the **SulusVoice** and **Sulus Docs** connections (**Use in this bot** for that agent). Complete the token step above if the server is not authorized yet.
3. Set **Approvals** to **Ask** on that agent.
4. Open the **SulusVoice Manager** agent and say **start setup** to run the interview and checks.

The first time read-only tools run, you may tap **Always allow** for the lookup tools listed in the first-run onboarding skill. Do not set Always allow on writes, purchases, or publishes.

## What it will and won't do

**Will:**

- Look up assistants, calls, phone numbers, tools, knowledge, and squads on your account.
- Suggest and apply changes to prompts, voices, models, routing, tools, knowledge, and squad drafts when you approve each step.
- Check Sulus Docs before product questions and before edits.
- Draft support email text for you to send from your own mailbox when tools and docs are not enough.

**Won't:**

- Run without your token and workspace context.
- Change live settings without approval cards when Approvals is **Ask**.
- Handle healthcare or patient-information workflows (transcripts and assistant changes are off limits for that use case).
- Place test calls, run outbound campaigns, or use batch calling through these tools.
- Delete records, manage credentials, or change areas outside the scope described in the manager skill.

## Updates

Installs are pinned to the commit you previewed. Changing `version` in this repo does not update an existing install. To get a newer version, remove the installed plugin from Integrations and install again from GitHub (or Browse after listing).

## What's included

| Skill | Purpose |
|-------|---------|
| **sulusvoice-manager** | Main agent instructions for day-to-day SulusVoice management. |
| **sulusvoice-first-run-onboarding** | Creates the manager agent, reconnect steps, interview, and optional routines. |
| **sulusvoice-safe-assistant-edit** | Before-and-after checks and demo-first edits before any save. |
| **sulusvoice-phone-routing-change** | Assign, move, label, or buy numbers and update squad routing. |
| **sulusvoice-voice-prompt-improve** | Improve prompts, greetings, voice, and model behavior using docs. |
| **sulusvoice-call-review-and-troubleshoot** | Explain failed or odd calls from summaries and targeted transcripts. |
| **sulusvoice-weekly-performance-report** | Summarize call performance over a date range from summary rows. |

Repository files: `plugin.json` (manifest), `mcp.json` (remote server URLs, no secrets), and `skills/*/SKILL.md`.

## Support

For billing, account access, or issues outside what your agent can do with tools and the dashboard, email **info@sulus.ai**. Your agent can draft a message for you; you send it from your own mailbox.

## Legal

This plugin is provided for use within Sulus Assist under the [Terms](https://sulus.ai/terms-and-conditions/) and [Privacy](https://sulus.ai/privacy-policy/). See [LICENSE](LICENSE) in this repository.

---

Learn more about Sulus Assist: [assist.sulus.ai](https://assist.sulus.ai?utm_source=github&utm_medium=readme&utm_campaign=sulusvoice-manager-plugin)