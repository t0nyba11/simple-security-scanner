# Reporting guidelines

## Coverage

Record the review date, repository revision when available, and any local changes
included. For each in-scope component and check, identify the method, tools or
sources used, and status. Explain partial, skipped, or failed checks and their
effect on the conclusions. Use “Not applicable” only when the relevant technology
is absent. A manual review can provide partial coverage when tooling fails.

Mark the review incomplete if any applicable requested check remains unfinished
or there is no reviewable material. Limit any statement of zero findings to
completed work. Never certify a repository as secure.

## Findings

Give each distinct issue an ID. Combine duplicate tool reports of the same issue
and list all affected locations. Count each ID once in the summary. Reference
the same IDs in the dependency table and remediation priorities.

Include repository-relative paths and line numbers or configuration keys. Describe
the observed behavior, relevant controls, impact, and assumptions. Omit raw logs
and sensitive values. Cite verified advisory links and identifiers only.

Assign severity based on plausible impact and exposure in this project.

| Severity | Decision guide |
| --- | --- |
| Critical | Severe, widespread impact with few practical prerequisites |
| High | Serious compromise of sensitive data or privileged operations |
| Medium | Meaningful harm limited by scope or additional prerequisites |
| Low | Minor impact or highly constrained exposure |
| Info | Hardening opportunity with no demonstrated harm |

Rate confidence separately. High means direct evidence establishes the conclusion.
Medium means evidence supports it but a relevant assumption remains. Low means
material facts are missing. Label unresolved concerns as potential, name the
missing evidence, and keep them separate from confirmed totals. Omit speculation
without a concrete observation.

Recommend a specific corrective change and a safe way to verify it. Prioritize
confirmed findings by impact and exposure. Identify important uncertainties to
resolve separately. Remove template prompts and unused sample rows before saving.
