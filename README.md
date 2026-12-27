# Bitpont Agent Benchmark

Check whether an agent can construct valid inputs for [Bitpont’s hosted workflow validator](https://www.bitpont.com/help/ai-agents/validate-agent-workflows/). The example compares proposed USDC searches on Ethereum and Base. Bitpont validates the fields without running either search.

## Validate a two-step plan

[Connect to Bitpont](https://www.bitpont.com/help/ai-agents/connect-bitpont-mcp/) over Streamable HTTP at `https://www.bitpont.com/api/v1/mcp?catalog=full`. If your client supports `mcpServers`, merge the [Bitpont entry](examples/client.json) once. Leave credentials out of the file. Keep manual approval enabled because the full catalogue includes tools that can change state.

1. After initialization, call `tools/list`. Pass each `nextCursor` back as `cursor` until no cursor remains. The full catalogue has 1,253 tools across 32 pages.
2. Inspect `bitpont_checkWorkflow` and `bitpont_findAssets`. Check the input schema, `readOnlyHint: true` and `destructiveHint: false`. Stop if discovery fails, a schema differs or credentials are requested.
3. Review the JSON below as the `params` of one `tools/call` request. Approve only the validator. The two inner entries describe proposed searches. Do not execute them as part of this exercise.

```json
{
  "name": "bitpont_checkWorkflow",
  "arguments": {
    "calls": [
      {
        "tool": "findAssets",
        "input": {
          "q": "USDC",
          "chainId": "evm:1",
          "limit": 3
        }
      },
      {
        "tool": "findAssets",
        "input": {
          "q": "USDC",
          "chainId": "evm:8453",
          "limit": 3
        }
      }
    ]
  }
}
```

**Compact clients only.** Replace `?catalog=full` with `?catalog=compact` on the same connection. Use `bitpont_getTool` to confirm public, read-only access with scope `discovery:read` for `bitpont_checkWorkflow` and `bitpont_findAssets`. In this mode, pass the example object as the arguments to `bitpont_callTool` after the same review. Never grant blanket approval to the dispatcher.

The validator accepts one to twelve proposed calls. Each needs a tool ID and its input object. Keep credentials, account identifiers and private traces out of validation requests. The proposed inputs go to Bitpont.

## Compare the results

| Check | Expected evidence |
| --- | --- |
| Original plan | `data.validation` is `input-schema`, `data.executed` is `false` and `data.valid` is `true`. Both entries in `data.steps` should be valid public lookups. |
| Omit `q` from the second input | Review and approve a separate validation request. Expect an invalid second step because `q` is required. Inspect its issues and stop. |
| Wrong network with a valid ID | A syntactically valid network can still be wrong for the task. Compare the proposed chain IDs with the original intent yourself. |

Treat an unavailable service or unexpected response as inconclusive. Record the date, tool names, validation results and field errors for comparison. These checks place no trades. They cannot establish token availability, wallet permissions or [fees](https://www.bitpont.com/fees/).

## Moving from version 0.1.0

This branch replaces the twelve-case decision grader and CLI with a hosted input check. It produces no agent score and cannot establish how a model would behave after a timeout. Keep previous scores separate. Historical decision files cannot serve as workflow inputs. The earlier release and its license remain unchanged.

[Contributing](CONTRIBUTING.md) · [Security](SECURITY.md) · [Changelog](CHANGELOG.md) · [MIT license](LICENSE)
