# Incident Report Generator on Amazon Bedrock: comparing three prompt styles

Part of the Cloudboosta **AI-Native Cloud** programme (Nov 2026). The scenario and the Incident Desk web app were provided by Cloudboosta Academy. The prompt comparison, scoring, cost estimate and decision are my own work.

## The problem
Every business wants to minimise downtime, because downtime means lost revenue and lost customers. On-call teams exist for that, but they still need to understand problems quickly. This project turns raw CloudWatch alarm text into a structured incident report (title, severity, summary, impact, likely cause, evidence, next steps, confidence), so issues are understood faster and fixed in order of severity.

## What I compared
Three prompt versions, kept in Amazon Bedrock Prompt Management:

| Version | Style |
|---|---|
| v1 | **Zero-shot**: instructions only |
| v2 | **Few-shot**: the same instructions plus two worked example reports |
| v3 | **Step-by-step**: the model reasons about what failed, who is affected and what the logs point to before writing the report |

## How I tested
- 5 sample alarms (orders-api 5XX, sessions-table throttling, thumbnailer errors, web-2 disk, reporting-db CPU)
- 2 runs per version at temperature 0.2
- Scored against the on-call lead's answer key
- Region: eu-west-2 (London)
- Monthly cost estimated for 1,000 incidents in the AWS Pricing Calculator

## Results

| Version | Valid JSON | Severity matches (run 1 / run 2) | Avg input tokens | Avg output tokens | Monthly cost (1,000 incidents) |
|---|---|---|---|---|---|
| v1 zero-shot | 5/5 | 4/5 / 3/5 | 380 | 355 | $0.27 |
| v2 few-shot | 5/5 | 4/5 / 2/5 | 999 | 337 | $0.34 |
| v3 step-by-step | 5/5 | **5/5 / 5/5** | 421 | 555 | $0.41 |

![Comparison run in CloudShell (single run)](images/01-comparison-table-cloudshell.png)
*One run shown. The averages in the table are across two runs.*

![Cost per version in the AWS Pricing Calculator](images/02-cost-per-version.png)

## Decision: ship v3
v3 was the only version to match the answer key on all five alarms in both runs. That includes rating the orders-api 5XX outage **SEV1**, because customers cannot place orders and revenue is lost. v1 and v2 rated it SEV2.

- **Cost:** v3 costs about $0.14 a month more than v1 for 1,000 incidents. If cost scales in a straight line, 100,000 incidents would put the gap at about $14.
- **Few-shot did worst:** its examples cost about 2.6x the input tokens (999 vs 380) with no accuracy gain, because the examples are sent with every request.
- **Trade-off:** v3's reasoning uses about 1.6x the output tokens, and it was slower in my run (2.1 s against 1.5 s).

## Same alarm, same prompt, two different answers
With v2, the sessions-table alarm was rated **SEV3 · Minor** in one run and **SEV2 · Major** in another. This inconsistency is why I chose v3.

![v2, run 1: SEV3](images/04-report-v2-run1-sev3.png)
![v2, run 2: SEV2](images/05-report-v2-run2-sev2.jpg)

## A guardrail
The tool refuses input that isn't an alarm.

![Non-alarm input refused](images/03-guardrail-non-alarm-input.png)

## Limits and next steps
- Five alarms is a small test set. The results show a difference between the prompts, not a general rule.
- Next I would test cost, security and disk alarms, and try tightening v3's output format to cut its token cost.

## Files
- `prompt-version-comparison.pdf`: the three prompts, the full comparison table, the decision and the Pricing Calculator link
- `images/`: screenshots