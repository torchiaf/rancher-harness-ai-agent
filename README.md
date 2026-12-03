# rancher-harness-ai-agent

Makes [Rancher Harness](https://github.com/torchiaf/rancher-harness) an agent of Rancher's AI assistant
([rancher-ai-agent](https://github.com/rancher/rancher-ai-agent), "Liz"), so users can ask the assistant to implement a
GitHub issue and follow the run from the Rancher UI.

It is only a resource: [`aiagentconfig.yaml`](./aiagentconfig.yaml). The assistant loads its agents from
`AIAgentConfig` resources (`ai.cattle.io/v1alpha1`, namespace `cattle-ai-agent-system`): a description it routes
requests by, a system prompt and one MCP server. This one points at the harness's MCP endpoint (`POST /mcp`), whose tools
are the operations of the harness REST API (`openapi.yaml`): `getPipeline`, `listRuns`, `startRun`, `waitForRun`,
`getRunResult`, `cancelRun`, `rerunRun`, `getRunFile`.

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
- `humanValidationTools`: the user confirms before a run is started (`startRun`), rerun (`rerunRun`) or cancelled
  (`cancelRun`).
- `authenticationType: NONE`: the assistant calls the harness inside the cluster, through its Service.

## Long runs and the assistant's turn limit

The assistant (LangGraph) ends a turn after 25 graph steps by default – about 12 tool calls. A run reports one
`waitForRun` per finished step (more when the implement ⇄ test loop iterates), so a long run can reach that limit before
it ends; the user then asks to continue and the agent picks it up with `getRunResult`. To follow runs to the end in a
single turn, raise the limit on the assistant's deployment (an environment variable of LangGraph, no code change):

```bash
kubectl -n cattle-ai-agent-system set env deployment/rancher-ai-agent LANGGRAPH_DEFAULT_RECURSION_LIMIT=100
```
