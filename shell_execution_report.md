# Shell Command Execution Report

This report explains how shell command executions are obtained from the model and executed within the OpenAI Codex coding agent.

## Obtaining Shell Commands from the Model

The model obtains shell command execution by calling specific tools defined in its toolset. These tools are registered in the `ToolRouter` and surfaced to the model through standard LLM tool calling mechanisms.

### Tool Definitions

There are several primary tools for shell execution:

1.  **`shell`**: Used for non-interactive commands where the command and arguments are provided as an array of strings.
2.  **`shell_command`**: Used for non-interactive shell scripts where the command is provided as a single string.
3.  **`exec_command`**: A more advanced tool that supports both interactive and non-interactive execution. It can allocate a PTY (Pseudo-Terminal) and return a `process_id` (or `session_id`) for ongoing interaction.
4.  **`write_stdin`**: Used to interact with a process started by `exec_command`. It allows sending characters to the stdin of a running process.

## Detailed Unified Exec Specification

The Unified Exec system is designed for interactive process management. Below are the tool specifications as described to the model.

### `exec_command` Specification

| Parameter | Type | Description |
| :--- | :--- | :--- |
| `cmd` | `string` | **Required.** The shell command to execute. |
| `workdir` | `string` | Optional working directory. Defaults to the current turn's CWD. |
| `shell` | `string` | Optional shell binary to launch. Defaults to the user's default shell. |
| `login` | `boolean` | Whether to run the shell with login shell semantics (`-l`/`-i`). Defaults to `true`. |
| `tty` | `boolean` | Whether to allocate a PTY. Set to `true` for interactive commands like `less`. Defaults to `false`. |
| `yield_time_ms` | `number` | Time to wait for initial output before yielding back to the model. Defaults to 10,000ms. |
| `max_output_tokens` | `number` | Maximum tokens to return in the tool response. |
| `sandbox_permissions`| `string` | `"require_escalated"` to request running without sandbox restrictions. |
| `justification` | `string` | Explanation for requesting escalated permissions. |

### `write_stdin` Specification

| Parameter | Type | Description |
| :--- | :--- | :--- |
| `session_id` | `number` | **Required.** The identifier of the running unified exec session (obtained from `exec_command`). |
| `chars` | `string` | Characters to write to the process's `stdin`. May be empty to poll for output. |
| `yield_time_ms` | `number` | Time to wait for new output after writing. Defaults to 250ms (or 5,000ms if `chars` is empty). |
| `max_output_tokens` | `number` | Maximum tokens to return in the tool response. |

## Execution Mechanism

The execution flow varies depending on the tool and whether it is interactive.

### Non-Interactive Execution (`shell`, `shell_command`)

1.  **Handler Selection**: These tools are handled by `ShellHandler` and `ShellCommandHandler`.
2.  **Parameter Preparation**: The handlers parse the model's arguments and create `ExecParams`.
3.  **Sandbox Transformation**: `SandboxManager` transforms the `CommandSpec` into an `ExecRequest`, applying platform-specific sandbox wrappers (Landlock on Linux, Seatbelt on macOS, Restricted Tokens on Windows).
4.  **Process Spawning**: The command is spawned using `spawn_child_async`. For these tools, `stdin` is set to `Stdio::null()`.
5.  **Output Capture**: `stdout` and `stderr` are piped and captured. Output is capped at 1 MiB to prevent OOM.

### Interactive Execution (Unified Exec)

The Unified Exec system provides more sophisticated process management:

1.  **PTY Allocation**: When `tty: true` is requested, the system uses `codex_utils_pty` to spawn the process with a pseudo-terminal. This ensures that pagers (like `less`) and interactive shells behave as expected.
2.  **Environment Customization**: To ensure predictable output, the system injects a consistent environment:
    *   `TERM=dumb`
    *   `PAGER=cat`, `GIT_PAGER=cat` (to prevent blocking on pagers by default unless requested via TTY)
    *   `NO_COLOR=1`
3.  **Output Management**: Output is stored in a `HeadTailBuffer`, which preserves the beginning and end of large outputs while keeping total memory usage under a 1 MiB cap.
4.  **Process Lifecycle**:
    *   Active processes are stored in a `ProcessStore` and keyed by a `process_id`.
    *   The system maintains a maximum of 64 concurrent processes.
    *   **Pruning**: When the cap is reached, older processes are automatically terminated, protecting the 8 most recently used ones.
5.  **Streaming**: Output is both returned in tool responses and streamed live to the client via `ExecCommandOutputDelta` events.

## Timeouts and Cancellation

### Timeouts

Timeouts are strictly enforced:
*   **`ExecExpiration`**: Encapsulates timeout logic.
*   **Termination**: If a timeout occurs, `kill_child_process_group` is called to ensure the process and all its descendants are killed.
*   **Yielding**: The `yield_time_ms` parameter allows the model to receive partial output from long-running or interactive commands without the command being terminated.

### Cancellation

Cancellation is handled via `tokio_util::sync::CancellationToken`. This allows the agent to abort command execution if the user interrupts the turn or if the underlying task is cancelled.

## Support for Interactive Commands

Interactive commands are supported primarily through the **Unified Exec** system:

*   **Pagers**: Commands like `less` are supported by allocating a TTY. The model can then send navigation keys (like ` ` for next page or `q` for quit) via `write_stdin`.
*   **Interactive Shells**: The model can start a shell (e.g., `bash -i`) and interact with it over multiple turns by sending commands to `stdin`.
*   **Polling**: If a command is expected to produce output later, the model can "poll" by calling `write_stdin` with an empty `chars` string. This allows it to check for completion or status updates.

## Security and Sandboxing

Unless explicitly requested and approved, all commands run in a platform-specific sandbox. The system includes heuristics (`is_likely_sandbox_denied`) to detect and explain sandbox failures to the model, allowing it to adapt or request necessary permissions.
