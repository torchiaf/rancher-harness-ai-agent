# rancher-harness-ai-agent

Makes [Rancher Harness](https://github.com/torchiaf/rancher-harness) an agent of Rancher's AI assistant
([rancher-ai-agent](https://github.com/rancher/rancher-ai-agent), "Liz"), so users can ask the assistant to implement a
GitHub issue and follow the run from the Rancher UI.

It is only a resource: [`aiagentconfig.yaml`](./aiagentconfig.yaml). The assistant loads its agents from
`AIAgentConfig` resources (`ai.cattle.io/v1alpha1`, namespace `cattle-ai-agent-system`): a description it routes
requests by, a system prompt and one MCP server. This one points at the harness's MCP endpoint (`POST /mcp`), whose tools
are the operations of the harness REST API (`openapi.yaml`): `getPipeline`, `listRuns`, `startRun`, `waitForRun`,
`getRunResult`, `cancelRun`, `rerunRun`, `sendMessage`, `waitForReply`, `listMessages`, `answerQuestion`, `getRunFile`.
The chat and question tools need a harness newer than 1.3.1.

## Install

With the harness and the assistant running in the same cluster:

```bash
# Create or update the AI agent configuration
kubectl apply -f aiagentconfig.yaml
# Redeploy the agent after changes
kubectl rollout restart deployment rancher-ai-agent -n cattle-ai-agent-system
```

The file assumes the harness release `rancher-harness` in namespace `rancher-harness`, in Rancher's own (`local`)
cluster. Otherwise, change:

- `spec.mcpURL`: `http://<harness service>.<namespace>.svc.cluster.local:<port>/mcp`;
- the dashboard link in `spec.systemPrompt`:
  `/k8s/clusters/<cluster id>/api/v1/namespaces/<namespace>/services/http:<service>:<port>/proxy/`.

To remove it: `kubectl delete -f aiagentconfig.yaml`.

## What the agent does

- Runs take minutes, so no call waits for a whole run: `startRun` returns at once and the agent gives the user the run
  id and the dashboard link. It then follows the run until it ends with `waitForRun`, which returns as soon as a step
  finishes (at most 4 minutes, under the MCP client's 5-minute read timeout) with only the steps that finished since
  the previous call – the agent passes back the `cursor` it got – so it reports each step once, in one short line.
  When the run ends it calls `getRunResult` and writes the only full summary, with the outputs (e.g. the pull request).
- **Talks with a run**: "why did the Tester fail?" goes to the run's chat (`sendMessage`, `waitForReply`), where the harness
  or the agent the user names replies; "tell the Developer not to use watchers" reaches that agent's next iterations.
- **Passes on the agents' questions**, when the user asked to be involved (`interruptMode` in `startRun` / `rerunRun`):
  `waitForRun` returns the question, the agent ends its response with it, and the user's next message is the answer
  (`answerQuestion`). It confirms the answer at once, without waiting for the harness's agent; "continue" follows the run again.
  It never answers for the user. After 30 minutes without an answer, the harness's agent decides by itself.
- One message at a time: while this agent follows a run, the user cannot write to it in the same chat. They stop the response
  (**Stop**) or wait for it to end, then write; "continue" follows the run again from where it was. The run itself never stops for this.
- `humanValidationTools`: the user confirms before a run is started (`startRun`), rerun (`rerunRun`) or cancelled
  (`cancelRun`).
- `authenticationType: NONE`: the assistant calls the harness inside the cluster, through its Service.

## Adaptive and manual agent selection

With *Adaptive Agent(s) Selection* the assistant's supervisor calls this agent as a tool, and that changes what the user sees:

- Only after a confirmation (start, rerun, cancel) is this agent's text shown while it writes. The supervisor then gets the same
  text and would write it again: the system prompt ends such responses with an HTML comment, not shown in the chat, that asks it not to.
- In every other response nothing is shown until this agent ends, and then only its last text. So it stops at the first
  news of the run, and right after sending an answer.
- The clickable options under a question are the assistant's own (at most 3, when it decides to show them). They repeat
  the ones in the text, which stay because the clickable ones are not guaranteed.

Selecting *Rancher Harness* in the chat's agent menu (manual mode) avoids the supervisor: the updates always appear as they
happen, written once.

## Long runs and the assistant's turn limit

The assistant (LangGraph) ends a request after 25 graph steps – about 10 tool calls of this agent. The system prompt
fits a run into that without changing the assistant: `waitForRun` returns when a step finishes (at most after 4
minutes) with the steps that finished since the previous call, and after 7 calls the agent
hands over – it reports the progress and the user says "continue" to follow the run further. A message never freezes
in the middle of a run.
