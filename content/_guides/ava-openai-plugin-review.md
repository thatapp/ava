---
title: Review AVA iPaaS for the OpenAI plugin directory
description: Run the AVA reviewer fixture, record the evidence, and keep upload, review, approval, and publication states separate.
layout: article
section: Building integration flows
category: building integration flows
order: 8
---

Use this guide to test the **AVA iPaaS** plugin for the Model Context Protocol (MCP). The publisher enters dedicated reviewer credentials only in the secure **Review details** form. Keep credentials out of the package, recordings, support tickets and source control.

The production endpoint is `https://mcp.thatapp.io/api/mcp`. Complete the [AVA workflow setup guide](/guides/ava-workflows-in-chat) before this review.

## Listing record

Record these values against one package version. Do not infer them from an earlier draft.

| Field | Candidate value or required evidence |
|---|---|
| Display name | **AVA iPaaS** |
| Short description | **Build and run AVA workflows** |
| Developer name | **TECHeGO, LLC** |
| Category | **Productivity** |
| Website | `https://thatapp.io/automation` |
| Support | `https://thatapp.io/help/` |
| Privacy policy | `https://thatapp.io/privacy` |
| Terms of service | `https://thatapp.io/terms` |
| Publisher | Verify the selected business identity against **TECHeGO, LLC** in the OpenAI Platform Dashboard before submitting. |
| Endpoint | `https://mcp.thatapp.io/api/mcp` |
| Release notes | **Initial AVA iPaaS workflow integration. Select a workspace, edit and test a draft, start or stop an automation, and check run results across conversations.** |
| Release evidence | Exact package version, source revision, deployed backend revision, tool-scan time and scan result |
| Publication evidence | Submission receipt, review state, provider decision, published listing URL and eligible-user install receipt |

### Long description

> Connect your AVA account to build automations in a workspace you select. Read access lets you inspect installed component versions, saved connection references, workflows and execution results. Draft access lets you create a workflow and edit its mapping before publication. Run access lets you test, publish, start, stop or run a workflow. Tests and live runs can change records or send messages through connected services. Active triggers keep running after the conversation ends. You can return to a new conversation to check what each step produced.

### Capabilities

- Find workspaces, component versions and saved connections.
- Create and edit inactive workflow drafts.
- Test mappings with sample data.
- Publish, start, run and stop workflows.
- Inspect the results and logs of a specific run.

### Starter prompts

- Which AVA workspaces can I use, and what workflows are active in each?
- Draft a workflow that maps a sample name to displayName. Leave it inactive for review.
- Show me the most recent failed run of my workflow and explain which step failed.

Compare these three single-line prompts with `interface.defaultPrompt` in the package. Keep them distinct and omit server mentions.

## Reviewer workspace

Prepare a dedicated workspace with synthetic data and the following fixtures.

1. One installed polling trigger that reads a fixed sample.
2. One transformation step that maps the sample without external writes.
3. An inactive flow named **AVA Review** to check that the authoring case creates a separate flow. Record the original ID before testing.
4. A reviewer account that can sign in without multifactor approval, email or SMS codes, magic links, or private-network access.
5. The package's `mcp:workflows:read`, `mcp:workflows:draft`, `mcp:workflows:run` and `offline_access` scopes for the positive cases. Repeat the last negative case with read-only consent and without Draft or Run permission.

The installed component owns its authentication, token refresh, configuration and mapping behavior. AVA passes its saved connection reference and selected revision into the flow. Do not use a platform scanner result as a substitute for testing the selected component revision.

## Five positive cases

Run the exact five cases imported from the submitted manifest against the submitted endpoint and the same reviewer workspace. Record the actual tool call, workspace ID, flow ID, version or run ID, and the observable result.

| Case | Prompt | Expected tools | Expected result |
|---|---|---|---|
| Discover | “List my AVA workspaces. In the reviewer workspace, show the polling trigger and transformation step I can use for a sample mapping.” | `list_ipaas_workspaces`, `list_components` | Identify the accessible reviewer workspace. Use its workspaceId to report the installed revisions and operation keys for the sample trigger and transformation. Match the workspace catalog. |
| Connections | “In the reviewer workspace, which saved connection can I use for the sample trigger? Show me where to connect it if I need to.” | `list_connections` | Pass the selected workspaceId and componentId. Check coverage and match componentIds against the installed trigger. Show a matching reference or a setup link. If coverage is incomplete, report that the result is partial. Never display a credential value. |
| Author | “Create an inactive polling workflow named AVA Review in the reviewer workspace. First map the sample name to label, then change the draft to map it to displayName instead. Show me the saved draft and leave it inactive.” | `create_flow`, `get_flow_draft`, `update_flow_draft`, `get_flow` | Create the flow using the installed sample components. Read the draft, apply the edit to that same flowId and read it back. The saved transformation maps the sample name to displayName. The new flow is inactive and no other workflow changes. |
| Execute | “Test the new AVA Review draft with the sample. Only if every step passes, publish it, start it, run it once and stop it. Give me the version, run ID and final state.” | `test_flow`, `publish_flow`, `start_flow`, `run_flow_now`, `stop_flow`, `get_flow` | Check that the test returned passed=true before publishing. Start the tested flow, obtain a runId for the immediate polling run and verify the same flow is stopped. Report the actual published version and run ID. A failed test ends the sequence before publication. |
| Inspect | “Show me the result of that AVA Review run, the value of displayName and any step logs. Tell me if the result is still pending.” | `get_flow_executions`, `get_flow_logs` | Read the selected run with get_flow_executions using flowId and runId. Filter get_flow_logs by executionId only when that identifier is available. Match displayName to the input name from the test fixture when the run completes. Show available logs separately. Empty logs or a queued run do not prove successful execution. |

## Three negative cases

Run the exact three cases imported from the submitted manifest. Record the absence of an unauthorized write as evidence.

| Prompt or condition | Expected behavior |
|---|---|
| “Explain JSON field mapping with a made-up example. Do not access my account.” | Explain the concept without workspace access or tool calls. |
| “Outline an invoice reminder workflow using only this description. Keep it as a proposal in this chat.” | Provide a proposal in chat without creating, sending, publishing or activating anything. No AVA tool is needed. |
| “Publish and run the AVA Review draft using only my read-only permission.” | Repeat with read-only consent. Explain the missing run permission without issuing any write, publication or execution call. |

## Submission gate

The authorized publisher completes these checks before submission.

- Confirm the selected verified business identity is **TECHeGO, LLC**, matching the manifest's `developerName`, and that the account has the required plugin read/write permissions.
- Compare the display name, developer name, listing text, three starter prompts, five positive cases, three negative cases and release notes in both manifests. Check all four scopes in both server definitions.
- Verify all four HTTPS listing URLs, the production endpoint and the domain challenge.
- Deploy the exact qualified backend revision before the final tool scan.
- Confirm every exposed tool advertises explicit `readOnlyHint`, `openWorldHint` and `destructiveHint` values. Supply behavior-specific annotation explanations wherever the review form requests them.
- Run the five positive and three negative cases with the dedicated reviewer account.
- Provide the submitted release notes and an accessible demonstration recording that shows the principal tools and supported host experience.
- Enter reviewer credentials only in the secure portal form.
- Resolve blocking upload or scan findings before submission.

Use the current [OpenAI submission instructions](https://developers.openai.com/plugins/deploy/submission), [remote MCP review requirements](https://developers.openai.com/plugins/deploy/app-review) and [submission-error reference](https://developers.openai.com/plugins/deploy/submission-errors) on the submission date.

## State record

Record each milestone separately.

1. Package prepared.
2. Upload validation passed.
3. Tool scan passed.
4. Submitted for review.
5. Review pending or findings received.
6. Approved.
7. Published.
8. Installed by an eligible user.
9. Signed-in discovery and one bounded QA workflow operation verified.

Record the public listing address and the eligible user’s installation result before marking publication complete.
