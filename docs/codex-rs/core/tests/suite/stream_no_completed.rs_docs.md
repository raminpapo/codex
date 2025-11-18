# Documentation: stream_no_completed.rs

## File Metadata

- **Path**: `codex-rs/core/tests/suite/stream_no_completed.rs`
- **Size**: 3539 bytes
- **Lines**: 106
- **Extension**: `.rs`
- **Keywords Found**: 53

## Original Source

```rust
//! Verifies that the agent retries when the SSE stream terminates before
//! delivering a `response.completed` event.

use codex_core::ModelProviderInfo;
use codex_core::WireApi;
use codex_core::protocol::EventMsg;
use codex_core::protocol::Op;
use codex_protocol::user_input::UserInput;
use core_test_support::load_sse_fixture;
use core_test_support::load_sse_fixture_with_id;
use core_test_support::skip_if_no_network;
use core_test_support::test_codex::TestCodex;
use core_test_support::test_codex::test_codex;
use core_test_support::wait_for_event;
use wiremock::Mock;
use wiremock::MockServer;
use wiremock::Request;
use wiremock::Respond;
use wiremock::ResponseTemplate;
use wiremock::matchers::method;
use wiremock::matchers::path;

fn sse_incomplete() -> String {
    load_sse_fixture("tests/fixtures/incomplete_sse.json")
}

fn sse_completed(id: &str) -> String {
    load_sse_fixture_with_id("tests/fixtures/completed_template.json", id)
}

#[tokio::test(flavor = "multi_thread", worker_threads = 2)]
async fn retries_on_early_close() {
    skip_if_no_network!();

    let server = MockServer::start().await;

    struct SeqResponder;
    impl Respond for SeqResponder {
        fn respond(&self, _: &Request) -> ResponseTemplate {
            use std::sync::atomic::AtomicUsize;
            use std::sync::atomic::Ordering;
            static CALLS: AtomicUsize = AtomicUsize::new(0);
            let n = CALLS.fetch_add(1, Ordering::SeqCst);
            if n == 0 {
                ResponseTemplate::new(200)
                    .insert_header("content-type", "text/event-stream")
                    .set_body_raw(sse_incomplete(), "text/event-stream")
            } else {
                ResponseTemplate::new(200)
                    .insert_header("content-type", "text/event-stream")
                    .set_body_raw(sse_completed("resp_ok"), "text/event-stream")
            }
        }
    }

    Mock::given(method("POST"))
        .and(path("/v1/responses"))
        .respond_with(SeqResponder {})
        .expect(2)
        .mount(&server)
        .await;

    // Configure retry behavior explicitly to avoid mutating process-wide
    // environment variables.

    let model_provider = ModelProviderInfo {
        name: "openai".into(),
        base_url: Some(format!("{}/v1", server.uri())),
        // Environment variable that should exist in the test environment.
        // ModelClient will return an error if the environment variable for the
        // provider is not set.
        env_key: Some("PATH".into()),
        env_key_instructions: None,
        experimental_bearer_token: None,
        wire_api: WireApi::Responses,
        query_params: None,
        http_headers: None,
        env_http_headers: None,
        // exercise retry path: first attempt yields incomplete stream, so allow 1 retry
        request_max_retries: Some(0),
        stream_max_retries: Some(1),
        stream_idle_timeout_ms: Some(2000),
        requires_openai_auth: false,
    };

    let TestCodex { codex, .. } = test_codex()
        .with_config(move |config| {
            config.model_provider = model_provider;
        })
        .build(&server)
        .await
        .unwrap();

    codex
        .submit(Op::UserInput {
            items: vec![UserInput::Text {
                text: "hello".into(),
            }],
        })
        .await
        .unwrap();

    // Wait until TaskComplete (should succeed after retry).
    wait_for_event(&codex, |event| matches!(event, EventMsg::TaskComplete(_))).await;
}

```

## High-Level Overview

//! Verifies that the agent retries when the SSE stream terminates before
//! delivering a `response.completed` event.

## Detailed Analysis

- **Non-empty lines**: 92

## Keywords & Identifiers

`AtomicUsize`, `CALLS`, `EventMsg`, `MockServer`, `ModelClient`, `ModelProviderInfo`, `PATH`, `POST`, `ResponseTemplate`, `SSE`, `SeqCst`, `SeqResponder`, `TaskComplete`, `TestCodex`, `UserInput`, `WireApi`, `base_url`, `codex_core`, `codex_protocol`, `completed_template`, `core_test_support`, `env_http_headers`, `env_key`, `env_key_instructions`, `experimental_bearer_token`, `fetch_add`, `http_headers`, `incomplete_sse`, `insert_header`, `load_sse_fixture`, `load_sse_fixture_with_id`, `model_provider`, `multi_thread`, `n`, `query_params`, `request_max_retries`, `requires_openai_auth`, `resp_ok`, `respond_with`, `retries_on_early_close`, `server`, `set_body_raw`, `skip_if_no_network`, `sse_completed`, `sse_incomplete`, `stream_idle_timeout_ms`, `stream_max_retries`, `test_codex`, `user_input`, `wait_for_event`
 (showing first 50)

## Related Files

No explicit related files found.

## Usage Examples

This appears to be a test file. See source code above for test examples.

## Performance & Security Notes

⚠️ **Security**: File may contain sensitive credential references. Review carefully.

---
*Generated by World's Best Repo Book Generator v1.0.0*
