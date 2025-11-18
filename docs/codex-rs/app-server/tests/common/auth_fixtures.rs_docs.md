# Documentation: auth_fixtures.rs

## File Metadata

- **Path**: `codex-rs/app-server/tests/common/auth_fixtures.rs`
- **Size**: 4025 bytes
- **Lines**: 136
- **Extension**: `.rs`
- **Keywords Found**: 38

## Original Source

```rust
use std::path::Path;

use anyhow::Context;
use anyhow::Result;
use base64::Engine;
use base64::engine::general_purpose::URL_SAFE_NO_PAD;
use chrono::DateTime;
use chrono::Utc;
use codex_core::auth::AuthCredentialsStoreMode;
use codex_core::auth::AuthDotJson;
use codex_core::auth::save_auth;
use codex_core::token_data::TokenData;
use codex_core::token_data::parse_id_token;
use serde_json::json;

/// Builder for writing a fake ChatGPT auth.json in tests.
#[derive(Debug, Clone)]
pub struct ChatGptAuthFixture {
    access_token: String,
    refresh_token: String,
    account_id: Option<String>,
    claims: ChatGptIdTokenClaims,
    last_refresh: Option<Option<DateTime<Utc>>>,
}

impl ChatGptAuthFixture {
    pub fn new(access_token: impl Into<String>) -> Self {
        Self {
            access_token: access_token.into(),
            refresh_token: "refresh-token".to_string(),
            account_id: None,
            claims: ChatGptIdTokenClaims::default(),
            last_refresh: None,
        }
    }

    pub fn refresh_token(mut self, refresh_token: impl Into<String>) -> Self {
        self.refresh_token = refresh_token.into();
        self
    }

    pub fn account_id(mut self, account_id: impl Into<String>) -> Self {
        self.account_id = Some(account_id.into());
        self
    }

    pub fn plan_type(mut self, plan_type: impl Into<String>) -> Self {
        self.claims.plan_type = Some(plan_type.into());
        self
    }

    pub fn email(mut self, email: impl Into<String>) -> Self {
        self.claims.email = Some(email.into());
        self
    }

    pub fn last_refresh(mut self, last_refresh: Option<DateTime<Utc>>) -> Self {
        self.last_refresh = Some(last_refresh);
        self
    }

    pub fn claims(mut self, claims: ChatGptIdTokenClaims) -> Self {
        self.claims = claims;
        self
    }
}

#[derive(Debug, Clone, Default)]
pub struct ChatGptIdTokenClaims {
    pub email: Option<String>,
    pub plan_type: Option<String>,
}

impl ChatGptIdTokenClaims {
    pub fn new() -> Self {
        Self::default()
    }

    pub fn email(mut self, email: impl Into<String>) -> Self {
        self.email = Some(email.into());
        self
    }

    pub fn plan_type(mut self, plan_type: impl Into<String>) -> Self {
        self.plan_type = Some(plan_type.into());
        self
    }
}

pub fn encode_id_token(claims: &ChatGptIdTokenClaims) -> Result<String> {
    let header = json!({ "alg": "none", "typ": "JWT" });
    let mut payload = serde_json::Map::new();
    if let Some(email) = &claims.email {
        payload.insert("email".to_string(), json!(email));
    }
    if let Some(plan_type) = &claims.plan_type {
        payload.insert(
            "https://api.openai.com/auth".to_string(),
            json!({ "chatgpt_plan_type": plan_type }),
        );
    }
    let payload = serde_json::Value::Object(payload);

    let header_b64 =
        URL_SAFE_NO_PAD.encode(serde_json::to_vec(&header).context("serialize jwt header")?);
    let payload_b64 =
        URL_SAFE_NO_PAD.encode(serde_json::to_vec(&payload).context("serialize jwt payload")?);
    let signature_b64 = URL_SAFE_NO_PAD.encode(b"signature");
    Ok(format!("{header_b64}.{payload_b64}.{signature_b64}"))
}

pub fn write_chatgpt_auth(
    codex_home: &Path,
    fixture: ChatGptAuthFixture,
    cli_auth_credentials_store_mode: AuthCredentialsStoreMode,
) -> Result<()> {
    let id_token_raw = encode_id_token(&fixture.claims)?;
    let id_token = parse_id_token(&id_token_raw).context("parse id token")?;
    let tokens = TokenData {
        id_token,
        access_token: fixture.access_token,
        refresh_token: fixture.refresh_token,
        account_id: fixture.account_id,
    };

    let last_refresh = fixture.last_refresh.unwrap_or_else(|| Some(Utc::now()));

    let auth = AuthDotJson {
        openai_api_key: None,
        tokens: Some(tokens),
        last_refresh,
    };

    save_auth(codex_home, &auth, cli_auth_credentials_store_mode).context("write auth.json")
}

```

## High-Level Overview

/// Builder for writing a fake ChatGPT auth.json in tests.
#[derive(Debug, Clone)]

## Detailed Analysis

- **Functions/Methods**: 2 found
- **Non-empty lines**: 114

## Keywords & Identifiers

`AuthCredentialsStoreMode`, `AuthDotJson`, `ChatGptAuthFixture`, `ChatGptIdTokenClaims`, `DateTime`, `JWT`, `Some`, `TokenData`, `access_token`, `account_id`, `auth`, `chatgpt_plan_type`, `cli_auth_credentials_store_mode`, `codex_core`, `codex_home`, `encode_id_token`, `general_purpose`, `header`, `header_b64`, `id_token`, `id_token_raw`, `last_refresh`, `mut`, `openai_api_key`, `parse_id_token`, `payload`, `payload_b64`, `plan_type`, `refresh_token`, `save_auth`, `serde_json`, `signature_b64`, `to_string`, `to_vec`, `token_data`, `tokens`, `unwrap_or_else`, `write_chatgpt_auth`


## Related Files

No explicit related files found.

## Usage Examples

This appears to be a test file. See source code above for test examples.

## Performance & Security Notes

⚠️ **Security**: File may contain sensitive credential references. Review carefully.

---
*Generated by World's Best Repo Book Generator v1.0.0*
