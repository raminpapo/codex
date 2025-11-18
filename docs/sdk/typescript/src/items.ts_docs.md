# Documentation: items.ts

## File Metadata

- **Path**: `sdk/typescript/src/items.ts`
- **Size**: 3577 bytes
- **Lines**: 128
- **Extension**: `.ts`
- **Keywords Found**: 34

## Original Source

```typescript
// based on item types from codex-rs/exec/src/exec_events.rs

import type { ContentBlock as McpContentBlock } from "@modelcontextprotocol/sdk/types.js";

/** The status of a command execution. */
export type CommandExecutionStatus = "in_progress" | "completed" | "failed";

/** A command executed by the agent. */
export type CommandExecutionItem = {
  id: string;
  type: "command_execution";
  /** The command line executed by the agent. */
  command: string;
  /** Aggregated stdout and stderr captured while the command was running. */
  aggregated_output: string;
  /** Set when the command exits; omitted while still running. */
  exit_code?: number;
  /** Current status of the command execution. */
  status: CommandExecutionStatus;
};

/** Indicates the type of the file change. */
export type PatchChangeKind = "add" | "delete" | "update";

/** A set of file changes by the agent. */
export type FileUpdateChange = {
  path: string;
  kind: PatchChangeKind;
};

/** The status of a file change. */
export type PatchApplyStatus = "completed" | "failed";

/** A set of file changes by the agent. Emitted once the patch succeeds or fails. */
export type FileChangeItem = {
  id: string;
  type: "file_change";
  /** Individual file changes that comprise the patch. */
  changes: FileUpdateChange[];
  /** Whether the patch ultimately succeeded or failed. */
  status: PatchApplyStatus;
};

/** The status of an MCP tool call. */
export type McpToolCallStatus = "in_progress" | "completed" | "failed";

/**
 * Represents a call to an MCP tool. The item starts when the invocation is dispatched
 * and completes when the MCP server reports success or failure.
 */
export type McpToolCallItem = {
  id: string;
  type: "mcp_tool_call";
  /** Name of the MCP server handling the request. */
  server: string;
  /** The tool invoked on the MCP server. */
  tool: string;
  /** Arguments forwarded to the tool invocation. */
  arguments: unknown;
  /** Result payload returned by the MCP server for successful calls. */
  result?: {
    content: McpContentBlock[];
    structured_content: unknown;
  };
  /** Error message reported for failed calls. */
  error?: {
    message: string;
  };
  /** Current status of the tool invocation. */
  status: McpToolCallStatus;
};

/** Response from the agent. Either natural-language text or JSON when structured output is requested. */
export type AgentMessageItem = {
  id: string;
  type: "agent_message";
  /** Either natural-language text or JSON when structured output is requested. */
  text: string;
};

/** Agent's reasoning summary. */
export type ReasoningItem = {
  id: string;
  type: "reasoning";
  text: string;
};

/** Captures a web search request. Completes when results are returned to the agent. */
export type WebSearchItem = {
  id: string;
  type: "web_search";
  query: string;
};

/** Describes a non-fatal error surfaced as an item. */
export type ErrorItem = {
  id: string;
  type: "error";
  message: string;
};

/** An item in the agent's to-do list. */
export type TodoItem = {
  text: string;
  completed: boolean;
};

/**
 * Tracks the agent's running to-do list. Starts when the plan is issued, updates as steps change,
 * and completes when the turn ends.
 */
export type TodoListItem = {
  id: string;
  type: "todo_list";
  items: TodoItem[];
};

/** Canonical union of thread items and their type-specific payloads. */
export type ThreadItem =
  | AgentMessageItem
  | ReasoningItem
  | CommandExecutionItem
  | FileChangeItem
  | McpToolCallItem
  | WebSearchItem
  | TodoListItem
  | ErrorItem;

```

## High-Level Overview

// based on item types from codex-rs/exec/src/exec_events.rs
/** The status of a command execution. */
/** A command executed by the agent. */
/** The command line executed by the agent. */
/** Aggregated stdout and stderr captured while the command was running. */
/** Set when the command exits; omitted while still running. */
/** Current status of the command execution. */

## Detailed Analysis

- **Dependencies**: 4 import statements
- **Non-empty lines**: 111

## Keywords & Identifiers

`AgentMessageItem`, `CommandExecutionItem`, `CommandExecutionStatus`, `ContentBlock`, `ErrorItem`, `FileChangeItem`, `FileUpdateChange`, `JSON`, `MCP`, `McpContentBlock`, `McpToolCallItem`, `McpToolCallStatus`, `PatchApplyStatus`, `PatchChangeKind`, `ReasoningItem`, `ThreadItem`, `TodoItem`, `TodoListItem`, `WebSearchItem`, `agent_message`, `aggregated_output`, `codex`, `command_execution`, `exec_events`, `exit_code`, `file_change`, `in_progress`, `mcp_tool_call`, `of`, `structured_content`, `the`, `todo_list`, `type`, `web_search`


## Related Files

- `@modelcontextprotocol/sdk/types.js` (imported)

## Usage Examples

This file exports modules/functions. See source code for exported items.

## Performance & Security Notes

No specific performance or security concerns detected.

---
*Generated by World's Best Repo Book Generator v1.0.0*
