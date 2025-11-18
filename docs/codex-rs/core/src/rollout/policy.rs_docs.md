# Documentation: policy.rs

## File Metadata

- **Path**: `codex-rs/core/src/rollout/policy.rs`
- **Size**: 3422 bytes
- **Lines**: 90
- **Extension**: `.rs`
- **Keywords Found**: 64

## Original Source

```rust
use crate::protocol::EventMsg;
use crate::protocol::RolloutItem;
use codex_protocol::models::ResponseItem;

/// Whether a rollout `item` should be persisted in rollout files.
#[inline]
pub(crate) fn is_persisted_response_item(item: &RolloutItem) -> bool {
    match item {
        RolloutItem::ResponseItem(item) => should_persist_response_item(item),
        RolloutItem::EventMsg(ev) => should_persist_event_msg(ev),
        // Persist Codex executive markers so we can analyze flows (e.g., compaction, API turns).
        RolloutItem::Compacted(_) | RolloutItem::TurnContext(_) | RolloutItem::SessionMeta(_) => {
            true
        }
    }
}

/// Whether a `ResponseItem` should be persisted in rollout files.
#[inline]
pub(crate) fn should_persist_response_item(item: &ResponseItem) -> bool {
    match item {
        ResponseItem::Message { .. }
        | ResponseItem::Reasoning { .. }
        | ResponseItem::LocalShellCall { .. }
        | ResponseItem::FunctionCall { .. }
        | ResponseItem::FunctionCallOutput { .. }
        | ResponseItem::CustomToolCall { .. }
        | ResponseItem::CustomToolCallOutput { .. }
        | ResponseItem::WebSearchCall { .. }
        | ResponseItem::GhostSnapshot { .. }
        | ResponseItem::CompactionSummary { .. } => true,
        ResponseItem::Other => false,
    }
}

/// Whether an `EventMsg` should be persisted in rollout files.
#[inline]
pub(crate) fn should_persist_event_msg(ev: &EventMsg) -> bool {
    match ev {
        EventMsg::UserMessage(_)
        | EventMsg::AgentMessage(_)
        | EventMsg::AgentReasoning(_)
        | EventMsg::AgentReasoningRawContent(_)
        | EventMsg::TokenCount(_)
        | EventMsg::EnteredReviewMode(_)
        | EventMsg::ExitedReviewMode(_)
        | EventMsg::UndoCompleted(_)
        | EventMsg::TurnAborted(_) => true,
        EventMsg::Error(_)
        | EventMsg::Warning(_)
        | EventMsg::TaskStarted(_)
        | EventMsg::TaskComplete(_)
        | EventMsg::AgentMessageDelta(_)
        | EventMsg::AgentReasoningDelta(_)
        | EventMsg::AgentReasoningRawContentDelta(_)
        | EventMsg::AgentReasoningSectionBreak(_)
        | EventMsg::RawResponseItem(_)
        | EventMsg::SessionConfigured(_)
        | EventMsg::McpToolCallBegin(_)
        | EventMsg::McpToolCallEnd(_)
        | EventMsg::WebSearchBegin(_)
        | EventMsg::WebSearchEnd(_)
        | EventMsg::ExecCommandBegin(_)
        | EventMsg::ExecCommandOutputDelta(_)
        | EventMsg::ExecCommandEnd(_)
        | EventMsg::ExecApprovalRequest(_)
        | EventMsg::ApplyPatchApprovalRequest(_)
        | EventMsg::BackgroundEvent(_)
        | EventMsg::StreamError(_)
        | EventMsg::PatchApplyBegin(_)
        | EventMsg::PatchApplyEnd(_)
        | EventMsg::TurnDiff(_)
        | EventMsg::GetHistoryEntryResponse(_)
        | EventMsg::UndoStarted(_)
        | EventMsg::McpListToolsResponse(_)
        | EventMsg::McpStartupUpdate(_)
        | EventMsg::McpStartupComplete(_)
        | EventMsg::ListCustomPromptsResponse(_)
        | EventMsg::PlanUpdate(_)
        | EventMsg::ShutdownComplete
        | EventMsg::ViewImageToolCall(_)
        | EventMsg::DeprecationNotice(_)
        | EventMsg::ItemStarted(_)
        | EventMsg::ItemCompleted(_)
        | EventMsg::AgentMessageContentDelta(_)
        | EventMsg::ReasoningContentDelta(_)
        | EventMsg::ReasoningRawContentDelta(_) => false,
    }
}

```

## High-Level Overview

/// Whether a rollout `item` should be persisted in rollout files.
#[inline]
// Persist Codex executive markers so we can analyze flows (e.g., compaction, API turns).
/// Whether a `ResponseItem` should be persisted in rollout files.
#[inline]

## Detailed Analysis

- **Non-empty lines**: 83

## Keywords & Identifiers

`API`, `AgentMessage`, `AgentMessageContentDelta`, `AgentMessageDelta`, `AgentReasoning`, `AgentReasoningDelta`, `AgentReasoningRawContent`, `AgentReasoningRawContentDelta`, `AgentReasoningSectionBreak`, `ApplyPatchApprovalRequest`, `BackgroundEvent`, `CompactionSummary`, `CustomToolCall`, `CustomToolCallOutput`, `DeprecationNotice`, `EnteredReviewMode`, `EventMsg`, `ExecApprovalRequest`, `ExecCommandBegin`, `ExecCommandEnd`, `ExecCommandOutputDelta`, `ExitedReviewMode`, `FunctionCall`, `FunctionCallOutput`, `GetHistoryEntryResponse`, `GhostSnapshot`, `ItemCompleted`, `ItemStarted`, `ListCustomPromptsResponse`, `LocalShellCall`, `McpListToolsResponse`, `McpStartupComplete`, `McpStartupUpdate`, `McpToolCallBegin`, `McpToolCallEnd`, `PatchApplyBegin`, `PatchApplyEnd`, `PlanUpdate`, `RawResponseItem`, `ReasoningContentDelta`, `ReasoningRawContentDelta`, `ResponseItem`, `RolloutItem`, `SessionConfigured`, `SessionMeta`, `ShutdownComplete`, `StreamError`, `TaskComplete`, `TaskStarted`, `TokenCount`
 (showing first 50)

## Related Files

No explicit related files found.

## Usage Examples

See source code above for implementation details.

## Performance & Security Notes

⚠️ **Security**: File may contain sensitive credential references. Review carefully.

---
*Generated by World's Best Repo Book Generator v1.0.0*
