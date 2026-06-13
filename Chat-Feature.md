# Chat Feature

The chat feature lets you ask follow-up questions about completed analysis results. It's a post-analysis Q&A system that gives the AI access to your prior findings and can automatically retrieve relevant CSV data.

## Opening Chat

After analysis completes, click the **Show Chat** button on the results page. Chat is only available once analysis results exist for a case — if no results are found, the request returns an error.

Chat requires current analysis results for the active case state. Stale chat history/results from a previous analysis are not served after analysis is rerun, cancelled, failed, or the evidence/image set changes.

Only one chat session can run per case at a time. If you submit a message while a previous response is still streaming, you'll receive a `409 Conflict` error.

If the provider streams reasoning/thinking output, the assistant bubble shows it in a collapsible **Reasoning** panel while keeping the saved answer text separate.

## What Context the AI Has

Each chat message is sent to the AI with a rich context block assembled from your case:

1. **System prompt** — The same forensic analyst guidelines used during analysis (`prompts/system_prompt.md`), enforcing no fabrication, citation requirements, and confidence ratings.
2. **Investigation context** — Your original investigation description (from the case's `prompt.txt`).
3. **System metadata** — Hostname, OS version, and domain extracted from the disk image. In multi-image cases, metadata from all images is included.
4. **Executive summary** — The cross-artifact summary generated during analysis. In multi-image cases, this includes the cross-system correlation summary.
5. **Per-artifact findings** — Successful per-artifact findings are included across images. Failed or unavailable artifact/image analyses are included as data gaps or Processing Notes, so chat can account for missing analysis without treating it as a finding. If the full findings exceed 80% of the token budget, they are automatically compressed using AI into concise bullet-point summaries.
6. **Conversation history** — Up to 20 recent user/assistant message pairs, trimmed to fit the remaining token budget.
7. **Evidence integrity and processing notes** — Evidence hash verification status (PASS, FAIL, or SKIPPED — available once a report has been generated and verification has run, matching the status shown in the report) and processing notes, when available. When no verification data exists, the hash-verification section is omitted from the context.
8. **Retrieved CSV data** — Automatically matched rows from parsed artifact CSVs when your question references specific data (see below). In multi-image cases, CSV retrieval searches all images by default. If the question includes an image label or image ID, retrieval is scoped to the matching image(s).
9. **Current date and time** — The current UTC date and time is appended automatically to every chat prompt.

## Automatic CSV Row Retrieval

When your question appears to ask about specific data, the system retrieves relevant rows from parsed CSV files using a three-tier matching strategy:

### Tier 1: Artifact Name Matching

The system builds name aliases for each CSV file (e.g., `event_logs_part1.csv` produces aliases like `event_logs_part1`, `event logs part1`, `event_logs`, `event logs`, `event`). Your question is searched for word-boundary matches against these aliases.

### Tier 2: Column Header Matching

If no artifact names match, the system checks CSV column headers against terms in your question.

### Tier 3: Keyword Fallback

If neither tier matched and your question contains data-request keywords (`show me`, `list`, `csv`, `rows`, `records`, `check the`, `look in`) and 3 or fewer CSVs exist, all available CSVs are returned.

Retrieved data includes up to **500 rows** per request, with values truncated to 240 characters. The output shows total row count, columns, and formatted rows. Reported row counts are exact up to 50,000 rows per file; larger CSVs show a lower bound such as "50,000+" so chat stays responsive on multi-GB exports. Matched CSV files that cannot contribute rows because earlier matched files already consumed the row budget are not silently dropped: they remain listed as retrieved artifacts and contribute an explicit "rows omitted" note to the data sent to the AI. In multi-image cases, artifacts matched in later images stay visible this way even after the shared row budget is exhausted.

## Token Budgeting

The chat prompt budget is **80%** of the configured `analysis.ai_max_tokens` value, with the remaining **20%** reserved for the AI response.

Within the prompt budget, the system allocates space in this priority order:

1. **Fixed content** (cannot be trimmed): system prompt, context block, current user message
2. **Conversation history**: fills the remaining budget

If the context block alone exceeds 80% of the budget, per-artifact findings are compressed using the `compress_findings.md` prompt template, targeting 25% of the max token budget. If AI compression fails, the full context is used as a graceful fallback.

**History trimming** works by dropping the oldest user/assistant pairs first until the history fits within the remaining token budget.

Token counts are estimated using a simple heuristic of **4 characters per token**.

## Clearing Chat History

Send a `DELETE` request to `/api/cases/<case_id>/chat/history` to permanently delete the chat history file. This action is logged to the case audit trail and cannot be undone.

Clearing chat history is only allowed when no case operation is active. If parsing, analysis, chat streaming, evidence replacement, or image deletion is running or cancelling, the endpoint returns `409 Conflict`.

## Cancelling a Chat Response

A running chat response can be cancelled with `POST /api/cases/<case_id>/chat/cancel`. A successful request returns `{"success": true, "status": "cancelling", "case_id": "<case_id>"}` and the chat stream emits `chat_cancelled` when the background worker stops. If no chat response is running, the endpoint returns `409 Conflict`. Cancelled responses are not appended to `chat_history.jsonl`.

## Chat History Storage

Chat messages are stored in `cases/<uuid>/chat_history.jsonl` as append-only JSONL. Each line is a JSON object:

```json
{
  "timestamp": "2026-03-20T14:23:45.123456+00:00",
  "role": "user",
  "content": "What events occurred around 2pm?",
  "metadata": {"message_index": 1}
}
```

Assistant messages include additional metadata such as `data_retrieved` (list of artifact names whose CSV data was retrieved).

## Tips for Effective Follow-Up Questions

- **Reference specific artifacts** by name (e.g., "What did the prefetch data show?") to trigger automatic CSV retrieval for that artifact.
- **Ask about specific IOCs** — the AI has your investigation context and will correlate across findings.
- **Use data-request keywords** like "show me the rows" or "list the records" when you want raw CSV data included in the response.
- **Be specific about time ranges** — e.g., "What happened between 14:00 and 15:00 on March 5th?" helps the AI focus.
- **Ask for correlations** — e.g., "Is there any connection between the prefetch entries and the scheduled tasks?"
- **Ask cross-system questions** (multi-image cases) — e.g., "Was the same user account active on both systems?" or "Show me the lateral movement timeline from the workstation to the server." The AI has findings from all images and the cross-system correlation.
- **Keep questions focused** — the AI has limited context window space; concise questions leave more room for useful data retrieval.

## Audit Trail

Every chat action is recorded in the case's `audit.jsonl`:

- `chat_message_sent` — When a user message is submitted (includes message index)
- `chat_data_retrieval` — When CSV data is retrieved for a question (includes matched artifacts and the exact number of CSV data rows injected into the prompt)
- `chat_response_received` — When the AI response completes (includes duration and token count)
- `chat_history_cleared` — When chat history is deleted
