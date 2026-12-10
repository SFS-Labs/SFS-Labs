<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../branding/sfs-lockup-dark.svg">
  <img src="../../branding/sfs-lockup-light.svg" width="500" alt="SFS.Labs · Applied AI · Automation · Technical Research">
</picture>

# Dual-Path Remote Access to a Linux Node

**Mathias Steinbach · SFS.Labs**

I selected and tested a Linux node as a Codex target from my iPhone. I kept its existing SSH route for direct inspection and troubleshooting on the same machine.

## Logical access paths

![One iPhone reaches one Linux node through two logical paths. ChatGPT with Codex starts and steers tasks on the selected Linux host. The SSH client connects over Tailscale for direct terminal access.](assets/architecture.svg)

## Why these two paths

For agent-assisted work, I select the Linux host in the ChatGPT app before starting a Codex task. I give it instructions from the phone and use the Linux node as the execution target.

I retained SSH over Tailscale for direct inspection and intervention without the Codex interface. This requires a reachable Linux node and a working SSH service. A node or connectivity outage can affect both paths.

## What I checked

**Codex execution target.** My first `hostname` check was in a task labeled **Cloud** and returned a different hostname. I selected the Linux host in the iPhone app and repeated the same read-only command. The reported hostname matched a separate run directly on the node. The comparison supports where the command executed. A hostname is a system label, so establishing unique machine identity would require a different check.

**Direct terminal access.** The node's server journal records public-key authentication and an opened SSH session. Codex compared the logged source address with the iPhone's address in Tailscale and found a match. This confirms session setup under normal access conditions.

## Contribution

I decided which path to use for each task, corrected the Codex execution target during testing and checked the result against the node. OpenAI provides Codex and its mobile interface. Tailscale carries the SSH connection. Codex assisted with setup checks and this case study.

## Planned extension

A separate extension would allow a task running in Codex Cloud to reach a selected service on the private network. The connection is planned and has yet to be tested.

[More SFS.Labs case studies](../README.md)
