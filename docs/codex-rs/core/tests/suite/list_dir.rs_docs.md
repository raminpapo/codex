# Documentation: list_dir.rs

## File Metadata

- **Path**: `codex-rs/core/tests/suite/list_dir.rs`
- **Size**: 6113 bytes
- **Lines**: 168
- **Extension**: `.rs`
- **Keywords Found**: 39

## Original Source

```rust
#![cfg(not(target_os = "windows"))]

use core_test_support::responses::mount_function_call_agent_response;
use core_test_support::responses::start_mock_server;
use core_test_support::skip_if_no_network;
use core_test_support::test_codex::test_codex;
use pretty_assertions::assert_eq;
use serde_json::json;

#[tokio::test(flavor = "multi_thread", worker_threads = 2)]
#[ignore = "disabled until we enable list_dir tool"]
async fn list_dir_tool_returns_entries() -> anyhow::Result<()> {
    skip_if_no_network!(Ok(()));

    let server = start_mock_server().await;
    let test = test_codex().build(&server).await?;

    let dir_path = test.cwd.path().join("sample_dir");
    std::fs::create_dir(&dir_path)?;
    std::fs::write(dir_path.join("alpha.txt"), "first file")?;
    std::fs::create_dir(dir_path.join("nested"))?;
    let dir_path = dir_path.to_string_lossy().to_string();

    let call_id = "list-dir-call";
    let arguments = json!({
        "dir_path": dir_path,
        "offset": 1,
        "limit": 2,
    })
    .to_string();

    let mocks = mount_function_call_agent_response(&server, call_id, &arguments, "list_dir").await;
    test.submit_turn("list directory contents").await?;
    let req = mocks.completion.single_request();
    let (content_opt, _) = req
        .function_call_output_content_and_success(call_id)
        .expect("function_call_output present");
    let output = content_opt.expect("output content present in tool output");
    assert_eq!(output, "E1: [file] alpha.txt\nE2: [dir] nested");

    Ok(())
}

#[tokio::test(flavor = "multi_thread", worker_threads = 2)]
#[ignore = "disabled until we enable list_dir tool"]
async fn list_dir_tool_depth_one_omits_children() -> anyhow::Result<()> {
    skip_if_no_network!(Ok(()));

    let server = start_mock_server().await;
    let test = test_codex().build(&server).await?;

    let dir_path = test.cwd.path().join("depth_one");
    std::fs::create_dir(&dir_path)?;
    std::fs::write(dir_path.join("alpha.txt"), "alpha")?;
    std::fs::create_dir(dir_path.join("nested"))?;
    std::fs::write(dir_path.join("nested").join("beta.txt"), "beta")?;
    let dir_path = dir_path.to_string_lossy().to_string();

    let call_id = "list-dir-depth1";
    let arguments = json!({
        "dir_path": dir_path,
        "offset": 1,
        "limit": 10,
        "depth": 1,
    })
    .to_string();

    let mocks = mount_function_call_agent_response(&server, call_id, &arguments, "list_dir").await;
    test.submit_turn("list directory contents depth one")
        .await?;
    let req = mocks.completion.single_request();
    let (content_opt, _) = req
        .function_call_output_content_and_success(call_id)
        .expect("function_call_output present");
    let output = content_opt.expect("output content present in tool output");
    assert_eq!(output, "E1: [file] alpha.txt\nE2: [dir] nested");

    Ok(())
}

#[tokio::test(flavor = "multi_thread", worker_threads = 2)]
#[ignore = "disabled until we enable list_dir tool"]
async fn list_dir_tool_depth_two_includes_children_only() -> anyhow::Result<()> {
    skip_if_no_network!(Ok(()));

    let server = start_mock_server().await;
    let test = test_codex().build(&server).await?;

    let dir_path = test.cwd.path().join("depth_two");
    std::fs::create_dir(&dir_path)?;
    std::fs::write(dir_path.join("alpha.txt"), "alpha")?;
    let nested = dir_path.join("nested");
    std::fs::create_dir(&nested)?;
    std::fs::write(nested.join("beta.txt"), "beta")?;
    let deeper = nested.join("grand");
    std::fs::create_dir(&deeper)?;
    std::fs::write(deeper.join("gamma.txt"), "gamma")?;
    let dir_path_string = dir_path.to_string_lossy().to_string();

    let call_id = "list-dir-depth2";
    let arguments = json!({
        "dir_path": dir_path_string,
        "offset": 1,
        "limit": 10,
        "depth": 2,
    })
    .to_string();

    let mocks = mount_function_call_agent_response(&server, call_id, &arguments, "list_dir").await;
    test.submit_turn("list directory contents depth two")
        .await?;
    let req = mocks.completion.single_request();
    let (content_opt, _) = req
        .function_call_output_content_and_success(call_id)
        .expect("function_call_output present");
    let output = content_opt.expect("output content present in tool output");
    assert_eq!(
        output,
        "E1: [file] alpha.txt\nE2: [dir] nested\nE3: [file] nested/beta.txt\nE4: [dir] nested/grand"
    );

    Ok(())
}

#[tokio::test(flavor = "multi_thread", worker_threads = 2)]
#[ignore = "disabled until we enable list_dir tool"]
async fn list_dir_tool_depth_three_includes_grandchildren() -> anyhow::Result<()> {
    skip_if_no_network!(Ok(()));

    let server = start_mock_server().await;
    let test = test_codex().build(&server).await?;

    let dir_path = test.cwd.path().join("depth_three");
    std::fs::create_dir(&dir_path)?;
    std::fs::write(dir_path.join("alpha.txt"), "alpha")?;
    let nested = dir_path.join("nested");
    std::fs::create_dir(&nested)?;
    std::fs::write(nested.join("beta.txt"), "beta")?;
    let deeper = nested.join("grand");
    std::fs::create_dir(&deeper)?;
    std::fs::write(deeper.join("gamma.txt"), "gamma")?;
    let dir_path_string = dir_path.to_string_lossy().to_string();

    let call_id = "list-dir-depth3";
    let arguments = json!({
        "dir_path": dir_path_string,
        "offset": 1,
        "limit": 10,
        "depth": 3,
    })
    .to_string();

    let mocks = mount_function_call_agent_response(&server, call_id, &arguments, "list_dir").await;
    test.submit_turn("list directory contents depth three")
        .await?;
    let req = mocks.completion.single_request();
    let (content_opt, _) = req
        .function_call_output_content_and_success(call_id)
        .expect("function_call_output present");
    let output = content_opt.expect("output content present in tool output");
    assert_eq!(
        output,
        "E1: [file] alpha.txt\nE2: [dir] nested\nE3: [file] nested/beta.txt\nE4: [dir] nested/grand\nE5: [file] nested/grand/gamma.txt"
    );

    Ok(())
}

```

## High-Level Overview

#![cfg(not(target_os = "windows"))]
#[tokio::test(flavor = "multi_thread", worker_threads = 2)]
#[ignore = "disabled until we enable list_dir tool"]

## Detailed Analysis

- **Functions/Methods**: 8 found
- **Non-empty lines**: 133

## Keywords & Identifiers

`arguments`, `assert_eq`, `call_id`, `content_opt`, `core_test_support`, `create_dir`, `deeper`, `depth_one`, `depth_three`, `depth_two`, `dir_path`, `dir_path_string`, `function_call_output`, `function_call_output_content_and_success`, `list_dir`, `list_dir_tool_depth_one_omits_children`, `list_dir_tool_depth_three_includes_grandchildren`, `list_dir_tool_depth_two_includes_children_only`, `list_dir_tool_returns_entries`, `mocks`, `mount_function_call_agent_response`, `multi_thread`, `nested`, `output`, `pretty_assertions`, `req`, `sample_dir`, `serde_json`, `server`, `single_request`, `skip_if_no_network`, `start_mock_server`, `submit_turn`, `target_os`, `test`, `test_codex`, `to_string`, `to_string_lossy`, `worker_threads`


## Related Files

No explicit related files found.

## Usage Examples

This appears to be a test file. See source code above for test examples.

## Performance & Security Notes

No specific performance or security concerns detected.

---
*Generated by World's Best Repo Book Generator v1.0.0*
