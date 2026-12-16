# Dashboard Kaptain Agent With Network Policy Product

The [Kaptain dashboard agent](https://github.com/kube-kaptain/dashboard-kaptain-agent)
and the [NetworkPolicy that admits it to workloads](https://github.com/kube-kaptain/dashboard-kaptain-agent-network-policy),
as one product.


## Read This First

**Use this only in a namespace where every pod is already isolated for
ingress**, for example one with a default deny policy. Anywhere else the
policy in it cuts every workload off from everything but the agent. The
policy's own README explains why.

In a namespace with no network policies, list the bare agent instead. It
needs nothing more.


## Which One an Environment Lists

| The namespace                                   | List in the environment's contents                     |
|-------------------------------------------------|--------------------------------------------------------|
| Has no policy that isolates its pods            | `dashboard-kaptain-agent`                              |
| Isolates every pod, such as by default deny     | `dashboard-kaptain-agent-with-network-policy-product`  |

List one or the other, never both.

The agent tells you if you chose wrongly in the first direction. When it
starts it looks for workloads that a policy has closed to it, and if it finds
one it does not start, and names the workload.


## Contents

| Project                                   | What it brings                                   |
|-------------------------------------------|--------------------------------------------------|
| `dashboard-kaptain-agent`                 | The agent                                        |
| `dashboard-kaptain-agent-network-policy`  | The policy that lets the agent reach every pod   |
