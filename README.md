# sign-v6-oem2-llm

An **LLM-first implementation atlas** for Adobe Acrobat Sign integrations.

This repository is designed to help an LLM guide developers through Adobe Acrobat Sign implementation under these hard constraints:

- **REST API v6 only**
- **OEM2 JWT only**
- **No SOAP**
- **No Integration Keys**
- **No generic non-OEM auth guidance**
- **Use-case-first organization**
- **Every implementation path must map to concrete v6 resources and operations**

## What this repository is for

This repo helps an LLM answer questions like:

- How do I upload a document for signing?
- How do I send an agreement for signature?
- How do I track agreement status?
- How do I download the final signed PDF?
- How do I retrieve form data?
- How do I create a web form?
- How do I receive status updates through webhooks?
- How do I embed signing or related Sign experiences?

The official Acrobat Sign developer materials consistently emphasize these families of capabilities:

- agreements
- signed document retrieval
- embedded experiences
- reminders
- web forms/widgets
- reusable library documents/templates
- workflows
- bulk send / MegaSign
- webhooks and event-driven integrations

## Design principles

This repo is optimized for:

1. **Retrieval**
   - one use case per file
   - stable identifiers
   - explicit aliases
   - structured metadata

2. **Decisioning**
   - map user intent to exactly one primary use case
   - list prerequisites, entrypoints, outputs, and related use cases
   - separate “what to do” from “how to implement”

3. **Constraint enforcement**
   - the repo must never drift into SOAP, legacy auth, or non-v6 guidance
   - auth is repository-scoped to **OEM2 JWT only**, even where public Adobe docs describe broader OAuth patterns

4. **Composable implementation**
   - use cases point to endpoint families, follow-up calls, and related flows
   - examples and playbooks can be added later without changing the core use-case taxonomy

## Repository structure

```text
sign-v6-oem2-llm/
├─ README.md
├─ START_HERE.md
├─ catalog/
│  ├─ manifest.yaml
│  └─ use_cases/
│     ├─ intake/
│     ├─ agreements/
│     ├─ embedded/
│     ├─ web_forms/
│     └─ notifications/
```

As the repository grows, add:

- `catalog/operations/` for resource-family summaries
- `examples/` for curl / Node / Java / Postman
- `playbooks/` for multi-step flows
- `docs/` for scope, auth, terminology, and citation policy
- `tests/retrieval/` for LLM retrieval quality checks

## Canonical terminology

Use the following conventions:

- **web_forms** is the canonical content term
- **widgets** is a supported alias because Adobe Sign docs and APIs still use it
- **template** maps to **library document**
- **request signature** maps to **send agreement for signature**

## What is in scope

- Send and manage agreements
- Retrieve agreement status and outputs
- Retrieve entered form data
- Create and manage web forms
- Receive event notifications via webhooks
- Embedded and adjacent signing experience use cases
- REST v6 resource mapping for core Sign implementation flows

## What is out of scope

- SOAP
- Integration Keys
- Legacy callback models where webhooks are the preferred modern path
- Broad Acrobat Sign administration unrelated to implementation
- Sales, licensing, or account entitlement questions
- Non-OEM auth patterns

## Authoring rules for future content

Every use-case file should include:

- stable `id`
- `title`
- `status`
- `scope`
- `resource_family`
- `aliases`
- `prerequisites`
- `entrypoints`
- `follow_up_operations`
- `outputs`
- `related_use_cases`
- `source_documents`

And every body should answer:

- What problem does this solve?
- When should it be used?
- When should it not be used?
- Which endpoints are involved?
- What IDs or URLs does it produce?
- What follow-up calls are typical?
- Which webhook or event pattern complements it?
- What are the common failure modes?

## Initial use-case set

The first 10 use cases in this repo are:

1. `intake.upload_transient_document`
2. `agreements.send_for_signature`
3. `agreements.track_status`
4. `agreements.send_reminder`
5. `agreements.download_combined_document`
6. `agreements.download_audit_trail`
7. `agreements.get_form_data`
8. `embedded.open_signing_experience`
9. `web_forms.create_web_form`
10. `notifications.create_webhook`

## How an LLM should use this repo

1. Read `START_HERE.md`
2. Enforce repository scope before answering
3. Identify the user’s primary intent
4. Load exactly one primary use-case file first
5. Load related use cases only as needed
6. Prefer webhook-driven designs over polling when real-time updates are required
7. Cite the original Adobe source URLs recorded in the use-case metadata
8. If the user asks for something outside repo scope, say so explicitly

## Status

This is the **starter taxonomy and content scaffold**.
It is intended to grow into a full implementation atlas with endpoint catalogs, examples, test prompts, and troubleshooting playbooks.
