# ForkLaunch for Claude Code

Read a ForkLaunch report card, identify gaps in coverage and compare two releases before deciding what to verify next. You can also run an offline check in a trusted project with the ForkLaunch CLI.

## Get started

For local testing, run `claude --plugin-dir ./forklaunch` from the parent of this folder. Try `/forklaunch:forklaunch-readiness` or `/forklaunch:forklaunch-compare`.

1. Ask “Show me a sample ForkLaunch release review using fictional data.”
2. Paste the two columns from [the example](EXAMPLE.md). Ask “Compare these ForkLaunch cards. Which criteria changed?”
3. Remove the reminders module from the second column. Ask “Did the release improve?” Check that the answer calls out the change in coverage.

For your own report, include the revision, assessment mode, CLI version, recognized modules, criterion IDs, statuses and caveat. Remove secrets, personal details and private source code. [How ForkLaunch scores work](https://www.forklaunch.com/docs/platform/score)

## Optional local check

Start in a trusted project with the [ForkLaunch CLI](https://www.forklaunch.com/docs/getting-started) already installed. Ask “Run an offline ForkLaunch check on this project and explain its coverage.” The assistant checks the version and supported flags before using `forklaunch score --offline --json`. Local execution depends on the host and its permissions. If unavailable, paste a redacted summary instead.

Offline describes the scoring command. The assistant may process its output remotely under your account settings. Review the permissions before running it.

## Privacy and scope

The package contains instructions and examples. It includes no hooks, executable scripts, telemetry, credentials or remote services. Your assistant processes the content you provide under its own settings. No ForkLaunch account is needed for these skills. A report card cannot certify compliance or authorize deployment.

## License

Scope and brand notice

The MIT License covers this package’s plugin instructions, manifests, documentation and examples. ForkLaunch names, trademarks, logos and other brand assets are excluded. Forklift Technologies, Inc. reserves all rights in those assets. The bundled icon identifies the official ForkLaunch package. No trademark rights or endorsement are granted. The ForkLaunch CLI and hosted platform are separate products governed by their own terms.

## Support

Contact [ForkLaunch support](https://www.forklaunch.com/contact) or support@forklaunch.com. Include the plugin version, host and a redacted description of what happened.

[Privacy](https://www.forklaunch.com/privacy) · [Terms](https://www.forklaunch.com/terms) · [License](LICENSE)
