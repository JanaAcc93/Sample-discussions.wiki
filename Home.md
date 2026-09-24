<div align="center">

# 🧭 Guide Me: Salesforce Discussion Bot

### A focused, secure help channel for Salesforce developers and admins

![Status](https://img.shields.io/badge/status-ready-16a34a?style=for-the-badge)
![Platform](https://img.shields.io/badge/platform-GitHub%20Discussions-2563eb?style=for-the-badge)
![Security](https://img.shields.io/badge/security-least%20privilege-7c3aed?style=for-the-badge)

</div>

> 🟢 **Approval summary**
>
> Guide Me provides consistent Salesforce guidance inside one pinned GitHub Discussion. It uses a static, reviewable knowledge base and the built-in GitHub Actions token. It does not expose a public service or execute user input.

## 📌 At a Glance

| Area | Implementation | Value |
| --- | --- | --- |
| User entry point | One pinned Guide Me Discussion | Easy to find and adopt |
| Trigger | New Discussion comment | Natural developer workflow |
| Intelligence | Keyword-based Python matcher | Predictable and reviewable |
| Content | Version-controlled Salesforce knowledge base | Consistent answers |
| Response | Threaded GraphQL reply | Keeps context with the question |
| Security | Scoped workflow and `GITHUB_TOKEN` | Small attack surface |

## 🎯 Business Purpose

- 🧩 Provide one trusted place for Salesforce deployment and metadata questions.
- ⏱️ Reduce repeated support requests and onboarding delays.
- 🏷️ Make the organisation's `_PEP` naming conventions discoverable at the point of need.
- 📚 Keep guidance close to the repository, release process, and engineering audit trail.

## ✅ Uses

- **Low operating cost:** Uses existing GitHub Discussions, Actions, and the repository.
- **Controlled scope:** Responds only to one configured Discussion.
- **Reviewable content:** Answers are version-controlled and changed through normal Git review.
- **Developer value:** Provides definitions, examples, naming guidance, and deployment recommendations.
- **No public endpoint:** The solution is event-driven and does not host an internet-facing API.
- **Incremental rollout:** Start with one Discussion and expand content from real questions.

## 👩‍💻 Developer Experience

1. Open the pinned **Guide Me** Discussion.
2. Post one concise Salesforce question as a comment.
3. GitHub Actions selects the best matching knowledge-base answer.
4. The bot replies inline with a definition, convention, example, or deployment recommendation.
5. Rephrase the question when the fallback response appears.

### 💬 Sample Questions

| Question | Expected help |
| --- | --- |
| `What is a layout?` | One-line definition and `Invoice_Billing_PEP` example |
| `What is the naming convention for a page layout?` | PEP pattern and guidance |
| `What is a flow?` | Component definition and example |
| `What is a named credential?` | Integration definition and safe usage |
| `What is the difference between managed and unlocked packages?` | Deployment comparison |
| `How do I deploy metadata?` | Metadata API guidance |
| `What is a validation-only deployment?` | CI/CD validation guidance |
| `What is the PEP naming convention for a custom object?` | `Invoice_PEP__c` example |

## 🧱 Supported Topics

- **🚀 Deployment:** Change sets, Metadata API, packages, scratch orgs, CI/CD, sandboxes, validation, destructive changes, and dependency order.
- **🧰 Components:** Custom objects, fields, page layouts, record types, flows, Apex, LWC, permissions, sharing, reports, dashboards, email templates, approvals, custom metadata, and named credentials.
- **🏷️ Naming:** PEP patterns such as `Invoice_PEP__c`, `Invoice_Billing_PEP`, and `InvoiceService_PEP`.

## 🔄 How It Works

```mermaid
flowchart LR
		U[👩‍💻 Developer question] --> D[📌 Pinned Discussion]
		D --> E[⚡ comment created]
		E --> W[🔐 GitHub Actions]
		W --> R[🐍 Python responder]
		R --> M[🔎 Keyword matcher]
		M --> K[📚 Knowledge base]
		K --> M
		M --> R
		R --> G[💬 GraphQL reply]
		G --> D
```
In this bot:

-A user comments in the pinned Discussion.
-GitHub Actions runs the Python responder.
-The responder gets an answer from the knowledge base.
-gh api graphql sends the mutation.
-GitHub posts the answer as a threaded reply.


## ⚙️ Implementation

- The [workflow](https://github.com/JanaAcc93/Sample-discussions/blob/main/.github/workflows/answer-discussion-comments.yml) listens for `discussion_comment` events with the `created` action.
- The job runs only when the Discussion number matches `GUIDE_DISCUSSION_NUMBER`.
- `discussion_comment_responder.py` receives the Discussion ID, comment ID, body, and author from Actions.
- `bot.py` lowercases the question and scores matching keywords.
- Definition questions such as `What is a layout?` receive priority only after a component keyword matches.
- `knowledge_base.py` contains:
	- `KNOWLEDGE_BASE` for deployment and platform Q&A.
	- `SALESFORCE_COMPONENTS` for concise definitions and examples.
	- `NAMING_STANDARDS` for `_PEP` patterns and guidance.
- The responder posts a threaded reply with a Salesforce verification disclaimer.

<details>
<summary>📐 Technical flow</summary>

1. GitHub emits `discussion_comment.created`.
2. The workflow checks the configured Discussion number.
3. The workflow ignores `github-actions[bot]` comments.
4. The responder calls `get_answer(question)`.
5. The selected answer is appended with the disclaimer.
6. `gh api graphql` calls `addDiscussionComment` with `replyToId`.

</details>

## 🛠️ One-Time Setup

1. Enable **Discussions** in repository settings.
2. Create **Guide Me — Ask the Salesforce Deployment Bot**.
3. Pin the Discussion.
4. Copy its URL number, for example `/discussions/2` means `2`.
5. Create the Actions variable `GUIDE_DISCUSSION_NUMBER` with that number.
6. Ensure Actions are enabled and the workflow has `discussions: write` permission.
7. Push the workflow and Python files to the default branch.
8. Add a test comment and verify the inline reply in Actions.

## 🔒 Security and Governance

| Control | How it is applied |
| --- | --- |
| Least privilege | Workflow declares only `discussions: write`. |
| Credential safety | Uses the GitHub-provided `GITHUB_TOKEN`; no personal token is in source. |
| Scope restriction | Discussion number is checked before a reply is sent. |
| Loop prevention | `github-actions[bot]` comments are ignored. |
| Input safety | Comments are lookup text; they are never executed as code or shell commands. |
| Endpoint safety | No public web server or inbound API is operated. |
| Content governance | Answers are static, source-controlled, and reviewable. |
| Access control | GitHub repository and Discussion permissions govern access. |
| Production caution | Replies advise verification against the target org and edition. |

> 🛡️ **Recommended governance:** Protect `main`, require review for knowledge-base changes, and limit edits to the pinned Discussion to appropriate team members.

## 📈 Benefits for Developers and Teams

- **Faster onboarding:** New joiners get component definitions and PEP examples without waiting for an expert.
- **Less context switching:** Guidance is available where the team already collaborates.
- **Consistent conventions:** Naming guidance comes from one maintained source instead of tribal knowledge.
- **Fewer repeat questions:** Common questions and answers remain searchable in Discussion history.
- **Practical examples:** A layout question returns a concise definition and `Invoice_Billing_PEP`.
- **Traceability:** Questions, replies, Actions logs, and knowledge-base changes remain in GitHub.
- **Easy maintenance:** Adding an answer is a focused data change, not a redesign.
- **Safe scaling:** The team can expand supported topics without adding infrastructure.

## 🧹 Knowledge-Base Maintenance

1. Open [knowledge_base.py](https://github.com/JanaAcc93/Sample-discussions/blob/main/knowledge_base.py).
2. Add deployment guidance to `KNOWLEDGE_BASE` with `keywords` and `answer`.
3. Add a component definition to `SALESFORCE_COMPONENTS` with `component`, `keywords`, `definition`, and `example`.
4. Add a PEP convention to `NAMING_STANDARDS` with `component`, `keywords`, `pattern`, `example`, and `guidance`.
5. Use specific keywords to avoid answer collisions.
6. Test the exact developer phrasing locally:

```bash
python - <<'PY'
from bot import get_answer
print(get_answer("What is a layout?"))
PY
```

7. Review, commit, and push the change to `main`.
8. Post a new matching comment to validate the deployed workflow.

## 🩺 Operational Checks

- A repository push does **not** trigger the bot; only a new Discussion comment does.
- The workflow must exist on the default branch.
- `GUIDE_DISCUSSION_NUMBER` must match the pinned Guide Me thread.
- Check the **Actions** tab when a reply does not appear.
- Rephrase with a component or deployment term when the fallback answer is returned.
- Add a precise knowledge-base record when a valid recurring question has no answer.

## ✅ Approval Criteria

- The Guide Me Discussion is pinned and clearly labelled.
- `GUIDE_DISCUSSION_NUMBER` points to that Discussion.
- A test comment receives one correct inline reply.
- The bot does not reply to its own comments.
- The knowledge base includes agreed PEP naming standards.
- The repository has branch protection and a reviewer for knowledge-base changes.
