# Documentation: util.rs

## File Metadata

- **Path**: `codex-rs/cloud-tasks/src/util.rs`
- **Size**: 4238 bytes
- **Lines**: 123
- **Extension**: `.rs`
- **Keywords Found**: 58

## Original Source

```rust
use base64::Engine as _;
use chrono::Utc;
use reqwest::header::HeaderMap;

use codex_core::config::Config;
use codex_core::config::ConfigOverrides;
use codex_login::AuthManager;

pub fn set_user_agent_suffix(suffix: &str) {
    if let Ok(mut guard) = codex_core::default_client::USER_AGENT_SUFFIX.lock() {
        guard.replace(suffix.to_string());
    }
}

pub fn append_error_log(message: impl AsRef<str>) {
    let ts = Utc::now().to_rfc3339();
    if let Ok(mut f) = std::fs::OpenOptions::new()
        .create(true)
        .append(true)
        .open("error.log")
    {
        use std::io::Write as _;
        let _ = writeln!(f, "[{ts}] {}", message.as_ref());
    }
}

/// Normalize the configured base URL to a canonical form used by the backend client.
/// - trims trailing '/'
/// - appends '/backend-api' for ChatGPT hosts when missing
pub fn normalize_base_url(input: &str) -> String {
    let mut base_url = input.to_string();
    while base_url.ends_with('/') {
        base_url.pop();
    }
    if (base_url.starts_with("https://chatgpt.com")
        || base_url.starts_with("https://chat.openai.com"))
        && !base_url.contains("/backend-api")
    {
        base_url = format!("{base_url}/backend-api");
    }
    base_url
}

/// Extract the ChatGPT account id from a JWT token, when present.
pub fn extract_chatgpt_account_id(token: &str) -> Option<String> {
    let mut parts = token.split('.');
    let (_h, payload_b64, _s) = match (parts.next(), parts.next(), parts.next()) {
        (Some(h), Some(p), Some(s)) if !h.is_empty() && !p.is_empty() && !s.is_empty() => (h, p, s),
        _ => return None,
    };
    let payload_bytes = base64::engine::general_purpose::URL_SAFE_NO_PAD
        .decode(payload_b64)
        .ok()?;
    let v: serde_json::Value = serde_json::from_slice(&payload_bytes).ok()?;
    v.get("https://api.openai.com/auth")
        .and_then(|auth| auth.get("chatgpt_account_id"))
        .and_then(|id| id.as_str())
        .map(str::to_string)
}

pub async fn load_auth_manager() -> Option<AuthManager> {
    // TODO: pass in cli overrides once cloud tasks properly support them.
    let config = Config::load_with_cli_overrides(Vec::new(), ConfigOverrides::default())
        .await
        .ok()?;
    Some(AuthManager::new(
        config.codex_home,
        false,
        config.cli_auth_credentials_store_mode,
    ))
}

/// Build headers for ChatGPT-backed requests: `User-Agent`, optional `Authorization`,
/// and optional `ChatGPT-Account-Id`.
pub async fn build_chatgpt_headers() -> HeaderMap {
    use reqwest::header::AUTHORIZATION;
    use reqwest::header::HeaderName;
    use reqwest::header::HeaderValue;
    use reqwest::header::USER_AGENT;

    set_user_agent_suffix("codex_cloud_tasks_tui");
    let ua = codex_core::default_client::get_codex_user_agent();
    let mut headers = HeaderMap::new();
    headers.insert(
        USER_AGENT,
        HeaderValue::from_str(&ua).unwrap_or(HeaderValue::from_static("codex-cli")),
    );
    if let Some(am) = load_auth_manager().await
        && let Some(auth) = am.auth()
        && let Ok(tok) = auth.get_token().await
        && !tok.is_empty()
    {
        let v = format!("Bearer {tok}");
        if let Ok(hv) = HeaderValue::from_str(&v) {
            headers.insert(AUTHORIZATION, hv);
        }
        if let Some(acc) = auth
            .get_account_id()
            .or_else(|| extract_chatgpt_account_id(&tok))
            && let Ok(name) = HeaderName::from_bytes(b"ChatGPT-Account-Id")
            && let Ok(hv) = HeaderValue::from_str(&acc)
        {
            headers.insert(name, hv);
        }
    }
    headers
}

/// Construct a browser-friendly task URL for the given backend base URL.
pub fn task_url(base_url: &str, task_id: &str) -> String {
    let normalized = normalize_base_url(base_url);
    if let Some(root) = normalized.strip_suffix("/backend-api") {
        return format!("{root}/codex/tasks/{task_id}");
    }
    if let Some(root) = normalized.strip_suffix("/api/codex") {
        return format!("{root}/codex/tasks/{task_id}");
    }
    if normalized.ends_with("/codex") {
        return format!("{normalized}/tasks/{task_id}");
    }
    format!("{normalized}/codex/tasks/{task_id}")
}

```

## High-Level Overview

This is a .rs file.

## Detailed Analysis

- **Functions/Methods**: 3 found
- **Dependencies**: 1 import statements
- **Non-empty lines**: 113

## Keywords & Identifiers

`AUTHORIZATION`, `AsRef`, `AuthManager`, `ConfigOverrides`, `HeaderMap`, `HeaderName`, `HeaderValue`, `JWT`, `Ok`, `OpenOptions`, `Some`, `TODO`, `URL`, `_`, `a`, `and_then`, `append_error_log`, `as_ref`, `as_str`, `base_url`, `build_chatgpt_headers`, `chatgpt_account_id`, `cli_auth_credentials_store_mode`, `codex_cloud_tasks_tui`, `codex_core`, `codex_home`, `codex_login`, `config`, `default_client`, `ends_with`, `extract_chatgpt_account_id`, `from_bytes`, `from_slice`, `from_static`, `from_str`, `general_purpose`, `get_account_id`, `get_codex_user_agent`, `get_token`, `is_empty`, `load_auth_manager`, `load_with_cli_overrides`, `mut`, `normalize_base_url`, `normalized`, `or_else`, `payload_bytes`, `serde_json`, `set_user_agent_suffix`, `starts_with`
 (showing first 50)

## Related Files

No explicit related files found.

## Usage Examples

See source code above for implementation details.

## Performance & Security Notes

⚠️ **Security**: File may contain sensitive credential references. Review carefully.

---
*Generated by World's Best Repo Book Generator v1.0.0*
