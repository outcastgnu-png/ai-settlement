# Developer trial

The goal from the writeup's phased plan: **5 outside developers try the kit**
and tell us what worked. This folder holds what a tester gets and where their
answers go. The public release (v0.3.0) was approved on 2026-10-22, so the trial
can run.

| File | For |
|---|---|
| [`TRIAL_SCRIPT.md`](TRIAL_SCRIPT.md) | What to send a tester, and what they do (about 45 minutes) |
| [`FEEDBACK_FORM.md`](FEEDBACK_FORM.md) | The questions they answer |
| [`results/`](results/README.md) | One file per tester, plus the running summary |

## Which kit to run

New testers run the [v0.6.1 release](https://github.com/outcastgnu-png/ai-settlement/releases/tag/v0.6.1),
the current kit, starting from the
[current `QUICKSTART.md`](https://github.com/outcastgnu-png/ai-settlement/blob/main/QUICKSTART.md).
Testers who started on v0.3.0 or v0.3.1 can keep that kit and say which version they ran.

## Returning feedback

Whichever kit you ran, use the
[current trial script](https://github.com/outcastgnu-png/ai-settlement/blob/main/docs/trial/TRIAL_SCRIPT.md)
and [current feedback form](https://github.com/outcastgnu-png/ai-settlement/blob/main/docs/trial/FEEDBACK_FORM.md)
for submission instructions. A release snapshot may have older instructions.
Email the completed form to **[outcastgnu@gmail.com](mailto:outcastgnu@gmail.com)**
with subject **AI Settlement developer trial feedback**, after the form's
redaction checks. Report suspected vulnerabilities separately through
[`SECURITY.md`](../../SECURITY.md).

## Who to ask

Developers who build or run AI agents, or who have shipped something on the XRP
Ledger. Aim for a mix: at least two who would use TypeScript, at least two who
would use Python, and at least one on Windows.

## When the gate is met

Five testers have got a job paid on testnet (step 2 of the script, from the
example or their own code) and returned the form. Record the date in
`results/README.md`.
