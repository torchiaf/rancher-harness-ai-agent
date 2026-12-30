# rancher-harness-ai-agent

Adds [Rancher Harness](https://github.com/torchiaf/rancher-harness) to **Liz**, Rancher's AI assistant. You ask her to implement a
GitHub issue, and follow the work in the chat.

<img src="images/assistant.png" alt="Liz asks to confirm the run, gives its link, then reports each step as it finishes" width="560">

## How it works

Liz answers through *AI agents*, each with its own job. This repository adds one, called **Rancher Harness**:

1. You ask Liz to implement an issue of [`rancher/rancher-ai-ui`](https://github.com/rancher/rancher-ai-ui).
2. She asks you to confirm, and starts a run of the
   [rancher-ai-ui-implementer](https://github.com/torchiaf/rancher-harness-configs/tree/main/rancher-ai-ui-implementer) pipeline.
3. She tells you what each step did, and gives you the pull request at the end.

It is one file, [`aiagentconfig.yaml`](./aiagentconfig.yaml): the instructions for Liz, and the address of the harness.

## Install

### Before you start

You need, in Rancher's own cluster (`local`):

- Liz;
- Rancher Harness **2.2.0 or later**, with the `rancher-ai-ui-implementer` configuration.

### 1. Check the address

The file expects the harness as release `rancher-ai-ui-implementer`, in the namespace of the same name. **If yours is the same, go to step 2.**

Otherwise, find its service, namespace and port:

```bash
kubectl get services --all-namespaces -l app.kubernetes.io/name=rancher-harness
```

and change these two values in `aiagentconfig.yaml`:

| Value | What to write |
|---|---|
| `mcpURL` | `http://<service>.<namespace>.svc.cluster.local:<port>/mcp` |
| the link to a run, in `systemPrompt` | `/k8s/clusters/local/api/v1/namespaces/<namespace>/services/http:<service>:<port>/proxy/` |

### 2. Add it to Liz

```bash
kubectl apply -f aiagentconfig.yaml
```

### 3. Try it

Open a **new** chat with Liz, and ask, with the number of a real issue:

```text
Implement https://github.com/rancher/rancher-ai-ui/issues/<number>
```

### Update or remove

To update it, run step 2 again. To remove it:

```bash
kubectl delete -f aiagentconfig.yaml
```

Nothing has to be restarted: chats opened afterwards use the change.

## What you can ask

| You want to | For example |
|---|---|
| start a run | "Implement issue 367, without the tests" |
| follow it | "How far is it?", "Continue" |
| know why something happened | "Why did the Tester fail?" |
| tell something to one of its agents | "Tell the Implementer not to use watchers" |
| be asked, when something is not clear | "Implement issue 367, and let the agents ask me" |
| run it again, or stop it | "Run it again from the tests", "Cancel it" |

- **You confirm** before a run is started, run again or cancelled.
- **A message to an agent** counts from its next iteration, not for what it is doing now.
- **A question of an agent** waits for your answer for 30 minutes. Then the agent decides by itself. Liz never answers for you.

## Good to know

### The run does not depend on the chat

It goes on when you stop the answer, or close the chat. The dashboard of the harness always shows it.

### Long runs

A run takes longer than one answer of Liz may last. She follows it for a while, says how far it is, and stops: write **"continue"** to follow it
further. To write something else while she is following, press **Stop** first.

### Which agent answers

- **Adaptive Agent(s) Selection** (the default): Liz chooses the agent for each message. You then see some updates only when her answer ends.
- **Rancher Harness** selected in the chat: you see every update as it happens. Better for following a run.

## For developers

Three things are called "agent" here:

| Name | What it is |
|---|---|
| **Liz** | the assistant: the chat ([rancher-ai-ui](https://github.com/rancher/rancher-ai-ui)) and the service behind it ([rancher-ai-agent](https://github.com/rancher/rancher-ai-agent)) |
| **the Rancher Harness agent** | what this repository adds to Liz |
| **the agents of a run** | those that do the work in the harness: Issue Analyst, Implementer, Tester… |

`aiagentconfig.yaml` is an `AIAgentConfig` (`ai.cattle.io/v1alpha1`, namespace `cattle-ai-agent-system`):

| Field | What it is for |
|---|---|
| `description` | how Liz decides to use this agent |
| `systemPrompt` | its instructions |
| `mcpURL` | the MCP server of the harness (`/mcp`), whose tools are its [API](https://github.com/torchiaf/rancher-harness/blob/main/docs/api.md) |
| `humanValidationTools` | the tools you confirm: `startRun`, `rerunRun`, `cancelRun` |
| `authenticationType` | `NONE`: Liz calls the harness inside the cluster, through its Service |

Three limits of Liz explain some of its instructions:

- **She stops an answer after 50 internal steps**, and each tool call takes about 7. So the agent makes a few calls, and asks for "continue".
- **With the adaptive selection, she gets the agent's text back** and could write it a second time. A hidden comment at the end of those answers asks
  her not to.
- **She may show the options of a question as buttons**, 3 at most, but not always. So they are also in the text.
