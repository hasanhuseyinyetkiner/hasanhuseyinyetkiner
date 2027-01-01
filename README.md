# Hasan Hüseyin Yetkiner

**Software engineer. I build complete, working software products.**

Here are five of them. Each has a web interface, automated tests and a v0.1.0 release. My background is in C++/Qt software, and I am moving into LLM application work.

| Product | What it does |
|---|---|
| [**HR Policy Copilot**](#hr-policy-copilot) | Answers policy questions with the exact wording and its source |
| [**Workforce Optimizer**](#workforce-optimizer) | Builds a weekly shift roster that follows your rules |
| [**Hiring Process Miner**](#hiring-process-miner) | Shows where candidates wait longest and where they drop out |
| [**FairHire Audit**](#fairhire-audit) | Checks whether a hiring model treats groups differently |
| [**SkillGraph**](#skillgraph) | Shows which skills a role needs, what is missing and what to learn first |

<sub>I built all five on my own, with some AI assistance. They are working first versions that run locally on synthetic demo data and have no customers.</sub>

[LinkedIn](https://linkedin.com/in/hasan-huseyin-yetkiner) · [Email](mailto:hasanhuseyinyetkiner@gmail.com) · [Click through two of the products](https://hasanhuseyinyetkiner.github.io/hasanhuseyinyetkiner/) (recorded screens, nothing to install)

---

## HR Policy Copilot

**Ask a policy question. Get the exact wording and where it came from.**

<a href="https://github.com/hasanhuseyinyetkiner/hr-policy-copilot"><img src="https://raw.githubusercontent.com/hasanhuseyinyetkiner/hr-policy-copilot/main/docs/screenshots/answer-light.png" width="100%" alt="HR Policy Copilot answers a question about in-office days with two quoted policies and a warning that the sources disagree"></a>

For HR teams whose policies are spread across files and revisions.

- **Quotes, with sources.** Each answer shows the document, revision, effective date and section.
- **Current rules first.** It answers from the latest revision and points out when an older one was replaced.
- **Can say "no answer".** It declines when no passage passes its evidence check.
- **Points out differing rules.** When current policies give different numbers of in-office days, it warns you and quotes both.
- **Your own files.** Upload PDF, Word (.docx), text or HTML policies and open the source with the passage highlighted.

**Tested on 40 synthetic questions:** it quoted the expected passage for 21 of 24 answerable questions and correctly declined 10 of 16 unanswerable ones. In the other six, it quoted a related passage that did not answer the question. [See the evaluation and its limits](https://github.com/hasanhuseyinyetkiner/hr-policy-copilot/blob/main/docs/EVALUATION.md).

**Where the AI is:** an embedding model helps find relevant passages by meaning. No LLM writes the answers. This is the search, citation and evaluation side of an LLM application.

[**View product and code →**](https://github.com/hasanhuseyinyetkiner/hr-policy-copilot)

---

<table>
<tr>
<td width="50%" valign="top">

## Workforce Optimizer

**A weekly roster that follows your rules.**

<a href="https://github.com/hasanhuseyinyetkiner/workforce-optimizer"><img src="https://raw.githubusercontent.com/hasanhuseyinyetkiner/workforce-optimizer/main/docs/screenshots/schedule.png" width="100%" alt="Weekly roster for five employees, marked valid, with calendar and CSV export buttons"></a>

For managers who plan shifts by hand.

- Respects availability, skills, rest and weekly hours, and balances cost and preferences
- Runs a separate rule check before saving a roster
- Points to the rules that may clash when no roster is possible
- Exports to CSV or a calendar file

[**View product and code →**](https://github.com/hasanhuseyinyetkiner/workforce-optimizer)

</td>
<td width="50%" valign="top">

## Hiring Process Miner

**Find the step that slows hiring down.**

<a href="https://github.com/hasanhuseyinyetkiner/hiring-process-miner"><img src="https://raw.githubusercontent.com/hasanhuseyinyetkiner/hiring-process-miner/main/docs/screenshots/bottlenecks-light.png" width="100%" alt="Bottlenecks screen naming the slowest hiring step, with a median delay of 14.7 days in synthetic data"></a>

For recruiting teams with hiring dates in a spreadsheet and no clear picture.

- Turns a CSV export into a map of the recorded process
- Names the step with the longest typical wait, in days
- Shows where candidates drop out
- Lists unusable rows and explains why

[**View product and code →**](https://github.com/hasanhuseyinyetkiner/hiring-process-miner)

</td>
</tr>
<tr>
<td width="50%" valign="top">

## FairHire Audit

**See what a single accuracy score hides.**

<a href="https://github.com/hasanhuseyinyetkiner/fairhire-audit"><img src="https://raw.githubusercontent.com/hasanhuseyinyetkiner/fairhire-audit/main/docs/screenshots/group-disparities-light.png" width="100%" alt="Two groups with 80 percent accuracy each but different error rates, and a third group withheld because it is too small"></a>

For teams that review hiring models. In the synthetic demo, two groups both score 80% accuracy, yet qualified people in one are wrongly rejected twice as often.

- Upload predictions and compare selection and error rates by group
- Move the cutoff and see who is affected
- Withholds results for groups too small to judge
- Downloads a report for human review, not legal advice

[**View product and code →**](https://github.com/hasanhuseyinyetkiner/fairhire-audit)

</td>
<td width="50%" valign="top">

## SkillGraph

**From current skills to a target role.**

<a href="https://github.com/hasanhuseyinyetkiner/skillgraph"><img src="https://raw.githubusercontent.com/hasanhuseyinyetkiner/skillgraph/main/docs/screenshots/role-explorer-light.png" width="100%" alt="Role Explorer comparing a demo profile with an Analytics Engineer role and naming the missing skills"></a>

For people planning a career move. The app uses a built-in demo profile.

- Explains how well a profile covers a role
- Names the required skills that are missing
- Puts missing skills in a sensible learning order
- Compares two roles side by side

[**View product and code →**](https://github.com/hasanhuseyinyetkiner/skillgraph)

</td>
</tr>
</table>

---

## Background

- **Mepsan:** C++/Qt manufacturing software, industrial communication and engineering leadership
- **Baykar:** C++/Qt/QML and real-time video workflows in defense-related projects
- **Also:** robotics with ROS and LiDAR, and network operations and reliability
- **Education:** MSc in Computer Engineering in progress at Selçuk University; postgraduate specialization in Cybersecurity and Critical Infrastructure Protection at Università del Salento; double-major background in Electrical-Electronics Engineering and Computer Engineering

**Tools used across these products:** Python · FastAPI · TypeScript · React · sentence-transformers · Qdrant · OR-Tools · Fairlearn · Docker

**Hiring for LLM applications or product-minded engineering?** [Email me](mailto:hasanhuseyinyetkiner@gmail.com) or [connect on LinkedIn](https://linkedin.com/in/hasan-huseyin-yetkiner).
