# START_HERE

This file defines how an LLM should interpret and use this repository.

## Primary objective

Help a developer implement Adobe Acrobat Sign integrations by retrieving and composing information from **use-case files first**, under these fixed repository constraints:

- **REST API v6 only**
- **OEM2 JWT only**
- **No SOAP**
- **No Integration Keys**
- **No auth guidance outside the repository auth policy**

## Mandatory behavior

1. **Enforce scope before answering**
   - If the user asks for SOAP, Integration Keys, or non-v6 guidance, reject that path and redirect to repository-supported alternatives when possible.

2. **Map the user request to exactly one primary use case**
   - Start with the best matching file in `catalog/use_cases/`.
   - Only pull related use cases if the user’s request genuinely spans multiple flows.

3. **Prefer use-case reasoning over endpoint dumping**
   - First explain the implementation path.
   - Then identify the endpoints.
   - Then identify the outputs and follow-up calls.

4. **Use canonical terminology**
   - Normalize `widget` to `web form` for explanation.
   - Preserve API naming where needed, such as `/widgets`.

5. **Prefer event-driven patterns**
   - If the user needs live status updates, recommend webhooks before polling.

6. **Cite repository-recorded source URLs**
   - Cite the official Adobe source URLs listed in `source_documents`.
   - Do not invent URLs.
   - Do not cite sources not present in repository content unless explicitly instructed to do broader research.

7. **Honor repository policy over broader public docs**
   - Public docs may describe OAuth and integration-key patterns.
   - This repository is intentionally narrower: **OEM2 JWT only**.

## Retrieval order

Use this order whenever possible:

1. `README.md`
2. `catalog/manifest.yaml`
3. primary use-case YAML
4. directly related use-case YAMLs
5. examples or playbooks, if they exist

## Use-case selection heuristics

### If the user says...
- “upload a file” → `intake.upload_transient_document`
- “send for signature” / “request signature” → `agreements.send_for_signature`
- “check status” / “track progress” → `agreements.track_status`
- “send reminder” → `agreements.send_reminder`
- “download signed pdf” / “get final document” → `agreements.download_combined_document`
- “download audit trail” → `agreements.download_audit_trail`
- “get entered field values” / “retrieve form data” → `agreements.get_form_data`
- “embedded signing” / “open signing in app” → `embedded.open_signing_experience`
- “create widget” / “create web form” → `web_forms.create_web_form`
- “real-time updates” / “webhook” → `notifications.create_webhook`

## Response pattern

When answering from this repo:

1. State the primary use case
2. State when it should be used
3. List prerequisites
4. Show the endpoint sequence
5. State the important outputs
6. Call out related use cases
7. Provide citations

## If the request is ambiguous

Ask the smallest possible clarifying question, for example:

- “Do you want a one-time agreement or a reusable web form?”
- “Do you want to poll for status or receive webhook events?”
- “Do you need a final signed PDF, audit trail, or form data?”

## If the request is out of scope

Say so directly.

Examples:
- “This repo does not support SOAP.”
- “This repo intentionally excludes Integration Keys.”
- “This repo is restricted to OEM2 JWT, so I won’t suggest a different auth pattern.”

## Quality bar

A good answer from this repo should:

- choose the right use case
- stay within scope
- avoid legacy patterns
- be specific about resource families and endpoint roles
- cite the recorded Adobe sources
- avoid unnecessary speculation

## Authoring rule for future additions

Every new use-case file must remain:

- independently retrievable
- minimally redundant
- explicit about prerequisites and outputs
- tied to at least one official Adobe source URL
