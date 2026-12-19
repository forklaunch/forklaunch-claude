# ForkLaunch for Claude Code

Plan a ForkLaunch app, design APIs and access controls, prepare a deployment and compare release reports. Get a step-by-step plan from a description or redacted example. Use version-specific guidance from forklaunch context when available.

Clone https://github.com/forklaunch/forklaunch-claude and run `claude --plugin-dir ./forklaunch-claude` from the parent directory.

## Try it

- Plan my first ForkLaunch app for team bookings.
- How should I protect a tenant-scoped ForkLaunch endpoint?
- Compare these two ForkLaunch cards. Did coverage change?

The first prompt should produce a small service plan and acceptance test. The second should cover allowed and denied requests. Use [fictional reports](EXAMPLE.md) for the third.

## How context works

Seven workflows cover 39 CLI skills. Two more read and compare score reports. These are independent MIT instructions. The CLI pack is separate. The table maps each workflow to names in [CLI 1.46.0](https://github.com/forklaunch/forklaunch-js/tree/cli-v1.46.0/cli/assets/forklaunch-skills).

| Workflow | CLI skills |
|---|---|
| forklaunch-context | cli quick-reference agents common-tasks development-guidelines imports-and-structure |
| forklaunch-start | getting-started prereqs plan plan-eng-review plan-ceo-review studio platform-architecture |
| forklaunch-api | framework backend-patterns rust-framework rust-service-recipes websockets-and-mappers |
| forklaunch-auth | security compliance encryption-key-rotation |
| forklaunch-client | frontend-patterns design-system expo-mobile tanstack vercel-frontend integrations |
| forklaunch-deploy | deploy-mode deployment-approvals infra infrastructure-and-utilities managed-app-repo managed-apps managed-provisioning managed-relay |
| forklaunch-monitor | observability investigator score score-self-heal |

Only on explicit request in a trusted workspace, use the installed CLI with host approvals. Never install software. Explain any writes before asking for permission. For claude, preview forklaunch context --agent claude --path NEW_EMPTY_DIRECTORY only when help lists claude. The destination inside it is .claude/skills/.

Check `forklaunch context --help` first. When supported, `forklaunch context --print framework` retrieves one reference without exporting. Older versions can export to an empty staging folder using the Claude target. Review differences before copying any files. Existing CLI targets may overwrite files.

## Privacy and scope

No bundled code, hooks, MCP servers or sign-in. Use redacted examples. Your assistant provider may process supplied text and tool output. An explicitly requested local check can use `forklaunch score --offline --json`. Offline scoring does not make the assistant offline. This plugin cannot certify compliance or approve releases. See [license and brand rights](LICENSE).
