# Workflow automation

**Luis Gomez** · [View the one-page work sample (PDF)](workflow-automation.pdf)

## Investigating a payment discrepancy

A payment issue in an insurance application usually meant moving between a ticket, the application code and the release tools. I connected Jira and Jenkins through their APIs to my VS Code setup, where I worked with GitHub Copilot, Codex and a GitLab repository. This let me follow an incident and work on a fix from the same editor.

For a payment discrepancy, I started with the behavior reported in the ticket. I traced the relevant Oracle Forms logic to the PL/SQL procedure, identified which tables it used and queried the stored values with SQL. I checked the expected behavior with the business team before deciding whether a code change was appropriate.

## Screening job listings without reviewing the same role twice

In a personal project, I used Codex to help build a job search tool. One problem was that the same vacancy could arrive through two links with different tracking parameters. Another was that a title alone could hide relevant work, such as investigating payment discrepancies in an operations role.

I separated the two decisions. Python checks dates, closure notices and duplicate listings first. A language model can then compare the responsibilities of a new opening with the candidate’s experience. I review borderline matches and refine the criteria.

### What I tested

I ran four fictional listings through the local checks. Each row changes one condition that matters for screening.

| Test input | Observed result |
| --- | --- |
| Open position with relevant tasks | Kept for review |
| Same position with a tracking parameter added to the URL | Excluded as a duplicate |
| A different position published 31 days earlier | Excluded by the 30-day cutoff |
| A different position marked closed | Excluded as closed |

These checks cover the screening rules. They do not measure how accurately the model ranks candidates. The test sent no applications.
