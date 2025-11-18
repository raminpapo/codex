# Documentation: user_shell_command.rs

## File Metadata

- **Path**: `codex-rs/core/src/user_shell_command.rs`
- **Size**: 3923 bytes
- **Lines**: 109
- **Extension**: `.rs`
- **Keywords Found**: 38

## Original Source

```rust
use std::time::Duration;

use codex_protocol::models::ContentItem;
use codex_protocol::models::ResponseItem;

use crate::exec::ExecToolCallOutput;
use crate::tools::format_exec_output_str;

pub const USER_SHELL_COMMAND_OPEN: &str = "<user_shell_command>";
pub const USER_SHELL_COMMAND_CLOSE: &str = "</user_shell_command>";

pub fn is_user_shell_command_text(text: &str) -> bool {
    let trimmed = text.trim_start();
    let lowered = trimmed.to_ascii_lowercase();
    lowered.starts_with(USER_SHELL_COMMAND_OPEN)
}

fn format_duration_line(duration: Duration) -> String {
    let duration_seconds = duration.as_secs_f64();
    format!("Duration: {duration_seconds:.4} seconds")
}

fn format_user_shell_command_body(command: &str, exec_output: &ExecToolCallOutput) -> String {
    let mut sections = Vec::new();
    sections.push("<command>".to_string());
    sections.push(command.to_string());
    sections.push("</command>".to_string());
    sections.push("<result>".to_string());
    sections.push(format!("Exit code: {}", exec_output.exit_code));
    sections.push(format_duration_line(exec_output.duration));
    sections.push("Output:".to_string());
    sections.push(format_exec_output_str(exec_output));
    sections.push("</result>".to_string());
    sections.join("\n")
}

pub fn format_user_shell_command_record(command: &str, exec_output: &ExecToolCallOutput) -> String {
    let body = format_user_shell_command_body(command, exec_output);
    format!("{USER_SHELL_COMMAND_OPEN}\n{body}\n{USER_SHELL_COMMAND_CLOSE}")
}

pub fn user_shell_command_record_item(
    command: &str,
    exec_output: &ExecToolCallOutput,
) -> ResponseItem {
    ResponseItem::Message {
        id: None,
        role: "user".to_string(),
        content: vec![ContentItem::InputText {
            text: format_user_shell_command_record(command, exec_output),
        }],
    }
}

#[cfg(test)]
mod tests {
    use super::*;
    use crate::exec::StreamOutput;
    use pretty_assertions::assert_eq;

    #[test]
    fn detects_user_shell_command_text_variants() {
        assert!(is_user_shell_command_text(
            "<user_shell_command>\necho hi\n</user_shell_command>"
        ));
        assert!(!is_user_shell_command_text("echo hi"));
    }

    #[test]
    fn formats_basic_record() {
        let exec_output = ExecToolCallOutput {
            exit_code: 0,
            stdout: StreamOutput::new("hi".to_string()),
            stderr: StreamOutput::new(String::new()),
            aggregated_output: StreamOutput::new("hi".to_string()),
            duration: Duration::from_secs(1),
            timed_out: false,
        };
        let item = user_shell_command_record_item("echo hi", &exec_output);
        let ResponseItem::Message { content, .. } = item else {
            panic!("expected message");
        };
        let [ContentItem::InputText { text }] = content.as_slice() else {
            panic!("expected input text");
        };
        assert_eq!(
            text,
            "<user_shell_command>\n<command>\necho hi\n</command>\n<result>\nExit code: 0\nDuration: 1.0000 seconds\nOutput:\nhi\n</result>\n</user_shell_command>"
        );
    }

    #[test]
    fn uses_aggregated_output_over_streams() {
        let exec_output = ExecToolCallOutput {
            exit_code: 42,
            stdout: StreamOutput::new("stdout-only".to_string()),
            stderr: StreamOutput::new("stderr-only".to_string()),
            aggregated_output: StreamOutput::new("combined output wins".to_string()),
            duration: Duration::from_millis(120),
            timed_out: false,
        };
        let record = format_user_shell_command_record("false", &exec_output);
        assert_eq!(
            record,
            "<user_shell_command>\n<command>\nfalse\n</command>\n<result>\nExit code: 42\nDuration: 0.1200 seconds\nOutput:\ncombined output wins\n</result>\n</user_shell_command>"
        );
    }
}

```

## High-Level Overview

This is a .rs file.

## Detailed Analysis

- **Non-empty lines**: 92

## Keywords & Identifiers

`ContentItem`, `ExecToolCallOutput`, `InputText`, `ResponseItem`, `StreamOutput`, `USER_SHELL_COMMAND_CLOSE`, `USER_SHELL_COMMAND_OPEN`, `aggregated_output`, `as_slice`, `assert_eq`, `body`, `codex_protocol`, `detects_user_shell_command_text_variants`, `duration_seconds`, `exec_output`, `exit_code`, `format_duration_line`, `format_exec_output_str`, `format_user_shell_command_body`, `format_user_shell_command_record`, `formats_basic_record`, `from_millis`, `from_secs`, `is_user_shell_command_text`, `item`, `lowered`, `mut`, `pretty_assertions`, `record`, `starts_with`, `timed_out`, `to_ascii_lowercase`, `to_string`, `trim_start`, `trimmed`, `user_shell_command`, `user_shell_command_record_item`, `uses_aggregated_output_over_streams`


## Related Files

No explicit related files found.

## Usage Examples

See source code above for implementation details.

## Performance & Security Notes

No specific performance or security concerns detected.

---
*Generated by World's Best Repo Book Generator v1.0.0*
