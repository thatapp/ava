---
title: Review AVA Workflows for the Claude Connectors Directory
description: Prepare the AVA remote connector listing, test every advertised tool, and record submission and installation evidence.
layout: article
section: Building integration flows
category: building integration flows
order: 9
---

Prepare **AVA Workflows** as a remote Model Context Protocol (MCP) connector for the Claude Connectors Directory. The publisher submits the listing after completing the tests below.

The production endpoint is `https://mcp.thatapp.io/api/mcp`. Complete the [AVA workflow setup guide](/guides/ava-workflows-in-chat) before this review.

## Listing record

Record these values against one tested server revision.

| Field | Candidate value or required evidence |
|---|---|
| Name | **AVA Workflows** |
| Slug | **ava-workflows**. The slug becomes permanent after publication. |
| One-liner | **Build AVA workflows, test mappings and inspect execution results in the workspace you select.** |
| Company | **TECHeGO, LLC** |
| Product | `https://thatapp.io/automation` |
| Documentation | The published URL for this guide and the workflow setup guide |
| Support | `https://thatapp.io/help/` and the verified support contact entered by the publisher |
| Privacy policy | `https://thatapp.io/privacy` |
| Terms | `https://thatapp.io/terms` |
| Endpoint | `https://mcp.thatapp.io/api/mcp` |
| Authentication | Required OAuth 2.0 through the existing AVA sign-in and workspace membership |
| Release evidence | Exact backend revision, deployment receipt, `tools/list` inventory, test time and test result for every tool |
| Directory evidence | Submission receipt, scan/review state, public listing URL and eligible-user installation receipt |

### Suggested description

> Use Claude with your AVA account to find installed components and connection references, create an inactive workflow draft, and check how each step maps data. With the appropriate workspace role and permission, you can publish, start or stop a workflow, run it and inspect its results. Connected steps can change records and send messages.

Select one to five categories in the portal. Use a square approved icon. Carousel screenshots are required only if AVA adds an MCP App interface.

## Sign-in verification

Use AVA’s OAuth 2.0 sign-in to authorize the connection.

1. Add `https://mcp.thatapp.io/api/mcp` as a custom connector in Claude. Verify that Claude follows the endpoint's protected-resource metadata to the AVA authorization server.
2. For the directory listing, select **Required** and **OAuth 2.0**. AVA supports automatic client registration.
3. Sign in with the designated test account. Confirm that it can edit and run flows in the sample workspace.
4. For this review, request `mcp:workflows:read`, `mcp:workflows:draft` and `mcp:workflows:run`. Include `offline_access` for refresh access. This adds no workflow tools.
5. After authorization, record the grants and follow every page of `tools/list`. With these workflow grants and the designated role, expect 20 workflow tools (13 Read, 2 Draft and 5 Run). Investigate differences against the consented permissions and workspace role before continuing.
6. After the walkthrough, disconnect and reconnect. Compare the menus and verify that the same workspace is accessible. Record only the result. Keep tokens, codes and credentials private.

## Permissions and component boundary

- **Read** covers installed components, connection references, workflows and execution history.
- **Draft** covers creating and editing inactive drafts.
- **Run** covers sample tests, publication, start, stop and immediate execution.

The installed component owns its authentication, token refresh, configuration and mapping behavior. AVA passes the saved connection reference and selected component revision into the flow. Do not use a platform scanner result as a substitute for exercising the selected revision.

## Test inventory

Export the exact `tools/list` response from the deployed candidate and create one result row for every advertised tool. Do not use a representative subset. Use the following fields.

| Evidence | Required value |
|---|---|
| Tool | Exact advertised name and title |
| Client | MCP Inspector or Claude, with separate results for each |
| Annotation | Advertised read-only or destructive behavior and why it matches the implementation |
| Permission | Read, Draft or Run grant required |
| Prompt | The exact reviewer prompt |
| Input | Synthetic workspace, component, draft, version or run identifier |
| Result | Successful output for valid input. Record refusals separately. |
| Cross-check | Matching Hoist/API state where the tool changes or reads saved state |
| Safety | Confirmation that no customer data, credential value or unintended external write was used |

Exercise every advertised tool through both MCP Inspector and AVA installed as a custom connector in Claude before submission. A unit test or source inspection does not satisfy the provider's every-tool confirmation.

## Five-prompt reviewer walkthrough

Use a dedicated test workspace with a fixed polling trigger, a transformation step and no external provider writes. Run the sequence once in each client with a fresh draft each time. In Inspector, call each listed tool directly using the IDs returned by earlier calls. In Claude, use the prompts and check which tools ran. Before prompt 5 in each client, have the test operator issue a fresh asynchronous component job for the same account and workspace. Use its execution ID here. A flow run ID will fail.

| Prompt | Exact reviewer prompt | Expected tools |
|---:|---|---|
| 1 | “List my workspaces. In the selected sample workspace show the installed polling component and its revision, check its certification and list its connection references.” | `list_ipaas_workspaces`, `list_components`, `get_component_certification`, `list_connections` |
| 2 | “Create an inactive AVA Review polling draft that maps sample name to displayName. Find it in the workspace, inspect the saved flow and read its draft. Change the output field to reviewName with the reviewed draft hash, then read it back.” | `create_flow`, `list_flows`, `get_flow`, `get_flow_draft`, `update_flow_draft` |
| 3 | “Test the sample and show the mapped value. After approval, publish this draft, list its versions and open the exact published graph.” | `test_flow`, `publish_flow`, `list_flow_versions`, `get_flow_version` |
| 4 | “Start only this polling flow, queue one run and use its run ID to read the recorded input and output. Read the flow logs separately. Stop the flow and verify it is inactive.” | `start_flow`, `run_flow_now`, `get_flow_executions`, `get_flow_logs`, `stop_flow` |
| 5 | “Use the separate asynchronous component job issued for this same QA account and workspace. Poll that job by its execution ID, then retrieve its result once when finished. Report the actual execution outcome.” | `poll_execution`, `get_execution_result` |

The five prompts group the 20 workflow tools for convenience. Record a successful call with valid inputs for every advertised tool in each client, including any additional tools in the approved menu.

Repeat one read with read-only consent, then request a write. Verify that no write tool is available or invoked. Confirm both test flows are inactive and have the designated operator clean up only the recorded fixtures. Retain a redacted receipt for each flow and component job.

## Submission gate

The authorized publisher completes these checks before submission.

- Confirm the submitting account is on a paid Claude plan. For Team and Enterprise, verify permission to submit for the selected organization. Submit from the organization that should own the listing long term.
- Confirm the remote HTTPS endpoint is the deployed candidate, not a local or test endpoint.
- Confirm OAuth 2.0 sign-in works through Claude's connector client.
- Confirm every tool has a non-empty title and the applicable `readOnlyHint` or `destructiveHint`.
- Complete the every-tool matrix with synthetic data in both MCP Inspector and Claude.
- Verify the documentation URL, privacy policy, support contact, icon and company contact.
- Declare the connector's actual read/write behavior and required user setup.
- Disclose that AVA controls the workflow API and that installed components can call services configured by the user.
- Review each required compliance acknowledgment against the actual product. Do not infer answers for health data, financial actions, AI media, sponsored content or conversation-data handling.
- If the connector later declares `ui/open-link`, list only URI origins controlled by the submitting organization.
- Keep credentials out of the portal, source, issue notes and recordings. If Anthropic selects the submission for Verified review, provide test access only through the reviewer-requested channel.

Use the current [Claude connector submission instructions](https://claude.com/docs/connectors/building/submission), [connector pre-submission checklist](https://claude.com/docs/connectors/building/review-criteria), [Anthropic Software Directory Policy](https://support.claude.com/en/articles/13145358-anthropic-software-directory-policy) and [Directory Terms](https://support.claude.com/en/articles/13145338-anthropic-software-directory-terms) on the submission date.

## State record

Record each milestone separately.

1. Package and listing prepared.
2. Exact candidate deployed.
3. Every advertised tool tested.
4. Submitted through the developer portal.
5. Automated scan pending, passed or findings received.
6. Community listing published, or human/Verified review pending.
7. Reviewer feedback resolved and provider decision recorded.
8. Public listing URL verified.
9. Installed from the directory by an eligible Claude user.
10. OAuth sign-in, tool discovery and one bounded QA workflow operation verified.

Do not call a prepared draft submitted. Do not call a portal receipt approved. Do not call a Community or Verified listing installed until an eligible user completes the directory install and signed-in QA check.
