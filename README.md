# rancher-harness-ai-agent

Lets users of Rancher's AI assistant, **Liz**, implement a GitHub issue of
[`rancher/rancher-ai-ui`](https://github.com/rancher/rancher-ai-ui) from the chat, and follow the work there.

Liz answers through *AI agents*, each with a job of its own. This repository adds one, **Rancher Harness**, that works through
[Rancher Harness](https://github.com/torchiaf/rancher-harness): it starts runs of the
[rancher-ai-ui-implementer](https://github.com/torchiaf/rancher-harness-configs/tree/main/rancher-ai-ui-implementer) pipeline, reports on them, and
carries messages between the user and the agents of a run.

Three things here are called "agent". In this document:

| | |
|---|---|
| **Liz**, the assistant | the chat in Rancher ([rancher-ai-ui](https://github.com/rancher/rancher-ai-ui)) and the service behind it ([rancher-ai-agent](https://github.com/rancher/rancher-ai-agent)) |
| **the Rancher Harness agent** | what this repository adds to Liz |
| **the agents of a run** | the ones that do the work, in the harness: Issue Analyst, Implementer, Tester… |

It is only a resource, [`aiagentconfig.yaml`](./aiagentconfig.yaml): an `AIAgentConfig` (`ai.cattle.io/v1alpha1`) with a description, by which
Liz chooses it, its instructions, and the MCP server it uses. That server is the harness's `/mcp`, with the operations of its REST API:
`getPipeline`, `listRuns`, `startRun`, `waitForRun`, `getRunResult`, `cancelRun`, `rerunRun`, `sendMessage`, `waitForReply`,
`listMessages`, `answerQuestion`, `getRunFile`.

## Install

In Rancher's own (`local`) cluster, with Liz and the harness (newer than 2.0.1) already running there:

```bash
kubectl apply -f aiagentconfig.yaml
```

It is used from the next chat that is opened: nothing has to be restarted. To remove it: `kubectl delete -f aiagentconfig.yaml`.

The file expects the harness as release `rancher-ai-ui-implementer`, in the namespace of the same name. For another one, change:

- `spec.mcpURL`: `http://<service>.<namespace>.svc.cluster.local:<port>/mcp`;
- the link to a run in `spec.systemPrompt`:
  `/k8s/clusters/<cluster id>/api/v1/namespaces/<namespace>/services/http:<service>:<port>/proxy/`.

`authenticationType: NONE`: Liz calls the harness inside the cluster, through its Service.

## What it does

- **Starts a run** for an issue, after the user confirmed it (`humanValidationTools`; the same to rerun or cancel one), and gives the
  link to it in the harness's dashboard.
- **Follows it**: `waitForRun` returns as soon as a step finishes, after 4 minutes at most, with only what is new since the last call. Each
  step is reported once, in one line. When the run ends, `getRunResult` gives the only full summary, with the pull request.
- **Talks with a run**: "why did the Tester fail?" goes to the run's chat (`sendMessage`, `waitForReply`), and the harness, or the agent
  of the run the user names, replies. "Tell the Implementer not to use watchers" reaches that agent in its next iterations.
- **Passes on the questions of a run's agents**, when the user asked to be involved (`interruptMode: "all"`). The user's next message is the
  answer (`answerQuestion`); it never answers for the user. After 30 minutes without an answer, the agent of the run decides by itself.

The run never depends on the chat: it goes on when the user stops the answer, closes the chat or stops following it.

## Adaptive and manual selection

- **Adaptive Agent(s) Selection**: Liz decides which agent to use, and calls this one as a tool. The user sees what it writes while it
  writes only after a confirmation (start, rerun, cancel). In every other answer they see only its last text, when it ends. So it stops at the
  first news of the run, and right after it passed on an answer. Liz also gets its text back and could write it a second time: the
  instructions end those answers with a hidden comment that asks her not to.
- ***Rancher Harness* selected in the chat**: the updates always appear as they happen, once.

Liz may show the options of a question as buttons too (3 at most, when she decides to); they are also in the text, because the buttons are not
guaranteed.

## Long runs

A run takes longer than one answer may last: Liz stops an answer after 50 internal steps, and each tool call takes about 7 of them. So it follows a
run for a few calls, says how far it is, and the user writes "continue" to follow it further. While it follows a run, the user cannot write in the same
chat: they press **Stop**, or wait, and then write.
