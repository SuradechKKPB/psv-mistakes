# psv-mistakes

A skill that makes AI look for eight common mistakes in a relief valve (PSV) sizing calculation.

It is one text file, [SKILL.md](SKILL.md). It names no company, and its only plant figures are already published in the paper.

<img src="psv-mistakes.gif" width="640" alt="Best skill for 2027 is skill.md. The picture shows what SKILL.md is, how to add it to Microsoft Copilot and Claude, how to ask AI to check PSV-001, what AI found on a made-up valve, and how a small and a large AI did with and without the file.">

## What it looks for

1. Pressure drop checked for one case only
2. Double jeopardy claimed too easily
3. A check valve counted as protection
4. Gas blow-by without the liquid
5. A heat balance around one item only
6. One latent heat for the whole mixture in a fire
7. Plant-wide failures left out
8. The class break in the wrong place

You get a table with eight rows. Each row quotes the line of your calculation that was judged, and says FOUND, OK, CANNOT TELL or NOT RELEVANT.

## Add it to Microsoft Copilot

You need Microsoft Copilot (Premium). Copilot Chat (Basic) has no skills.

1. Open [SKILL.md](SKILL.md) here and click **Download raw file**.
2. In Microsoft 365 Copilot, select **Plugins**, then **Add**, then **Upload**.
3. Choose `SKILL.md`. Do not use the ZIP file here: Copilot wants SKILL.md at the top of a ZIP, without a folder around it.

[Microsoft's instructions](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/build-copilot-chat-skills)

## Add it to Claude

It works on every plan, the free one included. Turn on **Code execution and file creation** first, under **Settings > Capabilities**. In a company account, an owner sets this.

1. Open [psv-mistakes.zip](psv-mistakes.zip) here and click **Download raw file**. Do not unzip it.
2. Click **Plugins** in the sidebar, then **Add**, then **Upload plugin**.
3. Choose the ZIP file.

If your sidebar shows **Customize** instead: **Customize > Skills > + > Create skill > Upload a skill**.

[Anthropic's instructions](https://support.claude.com/en/articles/12512180-use-skills-in-claude)

## Use it

Start a new chat, attach the calculation and write "Check PSV-001". If AI does not open the skill by itself, write "Use the psv-mistakes skill".

First check that your company allows its calculations in the tool you use.

**Another AI tool:** skills are an [open format](https://agentskills.io), so many tools take the same file. **No skills at all:** copy the text of `SKILL.md` into the chat, then paste your calculation below it.

Menus checked on 30 December 2026. They change often.

## Does it help?

Eight mistakes were planted in two made-up valves, and AI checked each valve three times. That makes 24 to find.

| | Without the file | With the file |
|---|---|---|
| Small AI model | 14 | 24 |
| Large AI model | 22 | 24 |

The test ran outside both apps, on two Claude models. It has not been repeated in Copilot. The planted mistakes come from the same list as the file. The test shows that AI follows the list. It does not show that the list is complete.

An AI assistant helped to write this file, ran the test and counted what was found. Doubtful answers count as found.

## What it does not do

It does not approve a valve. Eight known mistakes are not every mistake, and AI can still misread a line. A qualified engineer checks and signs.

Clause numbers are from the 2020 editions of API 520 and API 521. Check them against the edition your project uses.

## Where the list comes from

"Common Mistakes in PSV Sizing: Lessons Learnt and Case Studies From Years of Operation", SPE-226340-MS, 2025, by Suradech Kongkiatpaiboon, Kanchana Prangsawan and Sasiwan Nimanong. [Summary of the paper](https://suradech.com/publications/spe-226340/)
