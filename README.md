# BSD-3-AP

*Three clauses for the software. One for the humans.*

**Anti-Persecution · Draft 0.4** · [License template](LICENSE) · [简体中文](README.zh-CN.md) · [Changes](CHANGELOG.md)

BSD-3-AP adds one condition to the [BSD 3-Clause License](https://opensource.org/license/bsd-3-clause). It restricts the use of software for political persecution. The same rule applies to a government, its opponents, and anyone acting on their behalf, even when they trade places.

This is a **source-available license proposal**. Its use restriction conflicts with the [Open Source Definition](https://opensource.org/osd), so do not label it `BSD-3-Clause` or OSI-approved. These notes are for discussion and add no terms to the license.

## Condition 4

The normative text lives in [LICENSE](LICENSE). Condition 4 reads:

> 4. You must not use this software to suppress peaceful political expression, assembly, or association, or to compel anyone to profess or renounce a political belief. You must not use it to intimidate, punish, or retaliate against anyone for their political beliefs or peaceful political activity, or to identify or track anyone or disclose their personal information for those purposes. Suppression includes deliberately limiting the visibility of peaceful political speech because of the viewpoint expressed, even without notifying the speaker. Training a model to reflect a political viewpoint does not, by itself, violate this condition. You must not use this software knowing that your use materially assists another party in any of these acts.
> This condition applies equally to all users, regardless of identity or affiliation.
>
> If you violate this condition, your rights under this license terminate automatically, without affecting the rights of downstream recipients who comply with this license. If the violation was unintentional, your rights are automatically reinstated when, within 30 days after you first discover the violation, you stop it and take all reasonable steps within your control to remedy its effects and prevent recurrence. During that 30-day cure period, before reinstatement, you may use this software only to the extent strictly necessary to carry out those steps. If your rights are not automatically reinstated, they may be reinstated only with the express permission of the relevant copyright holder.

## How the 30-day cure period works

Assume an action constitutes an unintentional violation. If the user stops the violation on the day of discovery and completes all reasonable steps within their control to remedy its effects and prevent recurrence on day 8, rights automatically reinstate on day 8. The clock starts on first discovery, not on receiving notice from a copyright holder. Rights terminate upon violation; during the cure period, there is no general permission to keep using the software—only use strictly necessary to carry out stopping, remediation, and prevention (such as rolling back rules, clearing erroneous flags, or exporting audit records).

| Scenario | How the draft treats it |
| --- | --- |
| An operator mistakenly deploys a legacy rule that suppresses peaceful posts by political viewpoint, rolls it back upon discovery, runs the software to clear erroneous flags, and adds release guards by day 8 | Unintentional violation. Strictly necessary use for cleanup is permitted during the cure period; rights automatically reinstate on day 8. |
| A rogue team member uses the software without authorization to share peaceful protesters' personal data with a third party for retaliation; within 30 days of discovery, the organization stops the use, deletes local copies, notifies affected people, demands third-party deletion, and tightens access controls | Meets the standard of all reasonable steps within the organization's control to remedy effects and prevent recurrence. Deleting only local copies without mitigation would not suffice. |
| Deliberately suppress peaceful political comments by viewpoint, then revert the rule the next day | Intentional violation. Express permission from the relevant copyright holder is required for reinstatement. |
| Unintentional violation stopped upon discovery, but reasonable remediation is not completed until day 35 | Past the 30-day window. Express permission is required. |
| Upstream distributor violates condition 4, while downstream recipients remain compliant | Downstream recipients' rights are unaffected. |
| Binary release omits the copyright notice | Concerns condition 2; condition 4's termination and reinstatement mechanism does not apply. |

"Unintentional" applies only after a violation has occurred, to determine whether automatic reinstatement is available. Ordinary classification errors do not by themselves satisfy deliberate viewpoint suppression or knowing material assistance.

## Model training and actual use

| Scenario | How condition 4 applies |
| --- | --- |
| Train a model to support a political party or express a specific political viewpoint | Training for that purpose alone does not violate condition 4. |
| Run political-leaning statistics on public comments without suppressing speakers | Classification alone does not trigger the restriction. |
| Quietly reduce the reach of peaceful posts because they criticize a government or opposition party, even if the authors can still see their own posts | Viewpoint-based suppression; notifying the authors would not make it compliant either. |
| Remove personal threats or bulk spam under a rule applied regardless of political viewpoint | Demotion or removal alone is not political suppression. |
| Link anonymous critics to real names and home addresses for retaliation | Prohibited even before the addresses are published. |
| Knowingly train and deliver a classifier specifically to help a platform suppress peaceful dissent | Covered by knowing material assistance; occurring at the training stage does not exempt it. |

Condition 4 governs the use of the licensed software. This draft does not require model weights trained with the software to inherit this license.

## Same rule before and after taking power

| Scenario | Intended treatment under condition 4 |
| --- | --- |
| An opposition party uses the software to organize a peaceful rally and later wins an election | Prior lawful use does not change with election outcomes. |
| The new government uses the same software for public transit scheduling | Outside condition 4. |
| The new government uses peaceful protest records to identify participants for workplace discipline | Prohibited identification and punishment for peaceful political activity. |
| A contractor knowingly uses the software to batch-match protest footage to real-name dossiers for that purpose | Covered by knowing material assistance. |
| A developer publishes a general-purpose image library knowing only that it could theoretically be misused | General awareness of possible misuse does not satisfy knowing material assistance. |
| Investigators identify a suspect for a specific violent assault that happened to occur at a rally | Identification is based on the violent act, not peaceful political activity; the rally location alone does not trigger condition 4. |

## Why identification and tracking are qualified by purpose

A journalist may match public footage to identify peaceful protesters in order to verify and document abuses. Identification alone is not prohibited by condition 4; performing the same matching for intimidation, punishment, or retaliation is. Qualifying by purpose reduces false positives, at the cost of requiring evidence of purpose when a dispute arises.

## Template, scope, and open questions

Replace `<year>` and `<owner>` in the [English template](LICENSE) with the applicable copyright details for work you have authority to license. The template preserves the BSD 3-Clause grant, its three conditions, and its disclaimer verbatim. Conditions 1 and 2 require retaining the list of conditions—which includes condition 4 and its termination and reinstatement paragraph—in source and binary redistributions.

In package manifests (such as `package.json`, `Cargo.toml`, or `pyproject.toml`), use a custom SPDX identifier such as `LicenseRef-BSD-3-AP` (or `LicenseRef-BSD-3-AP-0.4` for this specific draft) rather than `BSD-3-Clause`. Do not overwrite third-party license notices, and check upstream terms separately.

Keep two practical boundaries in mind:

- **Multi-contributor projects without a CLA**: each contributor typically holds copyright in their own contributions, so express reinstatement after an uncured or intentional violation may require permission from every relevant copyright holder.
- **Open question for review**: how should first discovery be established within a large organization?

This draft has not undergone jurisdiction-specific legal review, and it imposes no standalone political vetting obligation on mere resale or redistribution.

References: [BSD 3-Clause License](https://opensource.org/license/bsd-3-clause) · [OSI FAQ](https://opensource.org/faq)
