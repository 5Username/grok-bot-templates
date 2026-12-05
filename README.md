# Grok Bot Templates

Practical, ready-to-use **Grok Bot** agent templates focused on real operational value: inbox control, content drafting, research, security-style open-source briefs, calendar triage, and more.

These are designed as **one-job agents** with clear outcomes, strong safety constraints (especially around sending/posting), and easy setup.

## Quick Start

1. Create a new Grok Bot.
2. Paste the full system/instructions prompt from the chosen template.
3. Connect the suggested tools (Gmail, Calendar, X search, etc.) and set approvals as needed.
4. Send the example first message to initialize.
5. (Optional) Share as Template → review details → Publish public link if you want others to use a copy.

## Templates

| Template | Ideal for | File |
|----------|-----------|------|
| Gmail Inbox Zero Sorter | Busy professionals drowning in email | [templates/gmail-inbox-zero.md](templates/gmail-inbox-zero.md) |
| X Content / Thread Drafter | Creators & professionals posting on X | [templates/x-thread-drafter.md](templates/x-thread-drafter.md) |
| Competitor & Market Research | Sales, strategy, founders | [templates/competitor-research.md](templates/competitor-research.md) |
| Daily Public Security & OSINT Brief | Security practitioners, analysts, regionally focused users (East Africa emphasis) | [templates/daily-security-brief.md](templates/daily-security-brief.md) |
| Calendar Triage Assistant | Anyone with a packed schedule | [templates/calendar-triage.md](templates/calendar-triage.md) |
| Lead Qualification Helper | Sales / business development | [templates/lead-qualification.md](templates/lead-qualification.md) |

See also:
- [setup/connectors-and-safety.md](setup/connectors-and-safety.md) — critical notes on approvals and never auto-acting
- [examples/sample-outputs.md](examples/sample-outputs.md)

## Safety First

All templates enforce:
- Never send email, post on X, modify calendars, or take irreversible actions without your explicit approval.
- Prefer concise, actionable output.
- Stay within public / authorized data.

You remain fully responsible for any actions taken after reviewing the bot's suggestions.

## License

MIT — use freely, modify, share. Attribution appreciated but not required.

## Notes

- These prompts work best on current Grok Bot capabilities (tool use, connectors, routines).
- Customize voice, location focus, or constraints to match your workflow.
- For Kenya / East Africa users: the security brief is oriented toward public open-source reporting relevant to the region; adapt as needed.

Built for practical daily use.
