<html>
<body>
<!--StartFragment--><h1><span>Welcome to AMR — Adaptive Model Router</span></h1><p><strong><span>Intelligent AI model routing for Claude Code.</span></strong></p><p><span>AMR (Adaptive Model Router) is a free, open-source project developed to make AI-assisted work more efficient, intelligent and adaptable.</span></p><p><span>Instead of relying on one AI model for every request, AMR evaluates task difficulty and selects an appropriate model based on the complexity of the work.</span></p><p><span>The goal is simple:</span></p><p><strong><span>Use the right AI model for the right task, without unnecessary manual model selection.</span></strong></p><div><hr></div><h2><span>Project Status</span></h2><p><strong><span>Experimental / Public Beta — v0.1.0-beta</span></strong></p><p><span>AMR is under active development and currently requires further independent testing.</span></p><p><span>The initial release has been tested by one maintainer on Windows 11. Several core capabilities have been demonstrated, but broader compatibility, routing accuracy and subscription savings have not yet been established.</span></p><p><span>We welcome independent testing, bug reports, suggestions and contributions.</span></p><h2><span>What Does AMR Do?</span></h2><p><span>AMR is designed to:</span></p><ul><li><p><span>Analyze incoming requests and estimate their difficulty on a scale from 0 to 100.</span></p></li><li><p><span>Select an appropriate Claude model based on task requirements.</span></p></li><li><p><span>Execute supported requests through the selected model in Claude Code.</span></p></li><li><p><span>Escalate to more capable models when justified.</span></p></li><li><p><span>De-escalate when simpler models are sufficient.</span></p></li><li><p><span>Verify which model actually executed a request.</span></p></li><li><p><span>Maintain local routing history and execution statistics.</span></p></li><li><p><span>Provide a local dashboard for monitoring and configuration.</span></p></li><li><p><span>Respect configured subscription usage safeguards.</span></p></li></ul><p><span>AMR uses deterministic Python rules for scoring, without requiring an additional AI call for the scoring process.</span></p><h2><span>How Does AMR Work?</span></h2><p><span>The basic workflow is:</span></p><p><strong><span>Your Request → Difficulty Assessment → Model Selection → Execution → Verification → Result</span></strong></p><p><span>The supported model tiers include:</span></p>
Model | Intended Use
-- | --
Haiku | Simple questions and routine operations
Sonnet | Standard programming, analysis and professional tasks
Opus | Advanced reasoning and complex technical work

<p><span>Compatibility may change as Claude updates its applications.</span></p><h2><span>Installation</span></h2><p><span>AMR is available as source code in the official GitHub repository.</span></p><p><a href="https://github.com/MST-Labs/AMR-Adaptive-Model-Router#installation"><strong><span>Download AMR and read the installation instructions</span></strong></a></p><p><span>Current requirements include Windows 10 or 11, Python 3.10 or later, and a compatible Claude Code installation signed in with a Claude subscription.</span></p><p><span>Before installing AMR:</span></p><ol start="1"><li><p><span>Back up your existing Claude configuration.</span></p></li><li><p><span>Review the system requirements and known limitations.</span></p></li><li><p><span>Download the source code.</span></p></li><li><p><span>Follow the documented installation procedure.</span></p></li><li><p><span>Verify the installation using </span><code><span>amr status</span></code><span>.</span></p></li><li><p><span>Start with simple test requests before relying on AMR for important work.</span></p></li></ol><p><span>Installation modifies parts of your local Claude configuration, so backups are important.</span></p><h2><span>Local Dashboard</span></h2><p><span>AMR includes a local dashboard for monitoring routing activity, execution history, statistics and usage.</span></p><p><span>After installation, run:</span></p><p><code><span>amr dashboard</span></code></p><p><span>The documented local dashboard address is:</span></p><p><code><span>http://127.0.0.1:8765</span></code></p><p><span>The dashboard runs locally rather than through an AMR-hosted cloud service.</span></p><h2><span>Testing and Reliability</span></h2><p><span>Maintainer testing for the initial public beta reported:</span></p><ul><li><p><span>16 of 16 live runs executed using the selected model, according to Claude Code's API model report.</span></p></li><li><p><span>14 of 14 new headless Claude Code sessions activated routing.</span></p></li><li><p><span>Live examples of both escalation and de-escalation.</span></p></li><li><p><span>4 of 4 controlled failed-model tests recovered through a retry.</span></p></li><li><p><span>2 of 2 tested dashboard background jobs completed and returned results.</span></p></li></ul><p><span>These results describe a small test sample on one computer. They do </span><strong><span>not</span></strong><span> establish overall reliability or independently verified subscription savings.</span></p><p><span>We encourage community members to reproduce these tests and report their findings.</span></p><h2><span>Known Limitations</span></h2><p><span>AMR is experimental software.</span></p><p><span>Current limitations include imperfect difficulty classification, platform-specific integration, potential model-switching context costs and incomplete support outside Claude Code.</span></p><p><span>Task decomposition and learning from execution results remain experimental and disabled in the initial release.</span></p><p><span>AMR has not yet demonstrated that it consistently saves subscription allowance compared with ordinary Claude usage.</span></p><p><span>We believe reliable, independently reproducible evidence is more important than exaggerated performance claims.</span></p><h2><span>Privacy and Security</span></h2><p><span>AMR's published design uses local routing records and does not operate a separate telemetry service.</span></p><p><span>Users should still review the code, configuration changes and privacy documentation before installing any software that integrates with AI development tools.</span></p><p><strong><span>Never publish API keys, credentials, personal conversation logs or private system information when reporting bugs.</span></strong></p><h2><span>Free and Open Source</span></h2><p><span>AMR is distributed under the MIT License.</span></p><p><span>The AMR software itself is free to download, use, inspect and modify under the terms of that license.</span></p><p><span>Claude subscriptions and third-party services may have separate charges, restrictions and usage limits.</span></p><p><span>AMR is an independent community project and is not affiliated with or endorsed by Anthropic.</span></p><h2><span>Help Improve AMR</span></h2><p><span>AMR is at an early stage, and community participation can help shape its future.</span></p><p><span>We welcome:</span></p><ul><li><p><span>Bug reports and reproducible test results.</span></p></li><li><p><span>Feedback about incorrect model selection.</span></p></li><li><p><span>Compatibility reports from different Windows setups.</span></p></li><li><p><span>Independent routing benchmarks.</span></p></li><li><p><span>Suggestions for improvements.</span></p></li><li><p><span>Documentation corrections.</span></p></li><li><p><span>Contributions toward macOS and Linux support.</span></p></li></ul><p><a href="https://github.com/MST-Labs/AMR-Adaptive-Model-Router"><strong><span>Visit the repository</span></strong></a></p><p><a href="https://github.com/MST-Labs/AMR-Adaptive-Model-Router/issues"><strong><span>Report a bug or suggest an improvement</span></strong></a></p><p><a href="https://github.com/MST-Labs/AMR-Adaptive-Model-Router/blob/main/CONTRIBUTING.md"><strong><span>Read the contribution guidelines</span></strong></a></p><h2><span>Documentation</span></h2><ul><li><p><a href="https://github.com/MST-Labs/AMR-Adaptive-Model-Router/blob/main/README.md"><span>Installation and usage</span></a></p></li><li><p><a href="https://github.com/MST-Labs/AMR-Adaptive-Model-Router/blob/main/docs/COMPATIBILITY.md"><span>Compatibility matrix</span></a></p></li><li><p><a href="https://github.com/MST-Labs/AMR-Adaptive-Model-Router/blob/main/docs/KNOWN-LIMITATIONS.md"><span>Known limitations</span></a></p></li><li><p><a href="https://github.com/MST-Labs/AMR-Adaptive-Model-Router/blob/main/docs/TESTING.md"><span>Testing and evidence</span></a></p></li><li><p><a href="https://github.com/MST-Labs/AMR-Adaptive-Model-Router/blob/main/PRIVACY.md"><span>Privacy policy</span></a></p></li><li><p><a href="https://github.com/MST-Labs/AMR-Adaptive-Model-Router/blob/main/SECURITY.md"><span>Security policy</span></a></p></li><li><p><a href="https://github.com/MST-Labs/AMR-Adaptive-Model-Router/blob/main/LICENSE"><span>MIT License</span></a></p></li></ul><div><hr></div><h2><span>Important Disclaimer</span></h2><p><strong><span>AMR is experimental software provided "AS IS", without warranty, subject to the MIT License and applicable law.</span></strong></p><p><span>You install and use AMR at your own risk. Back up your configurations, review the documentation and independently verify its suitability for your environment.</span></p><div><hr></div><p><strong><span>AMR — Adaptive Model Router</span></strong></p><p><em><span>Smarter routing. Appropriate models. Verifiable execution.</span></em></p><p><strong><span>© 2026 The AMR contributors. Licensed under MIT.</span></strong></p><!--EndFragment-->
</body>
</html># Welcome to AMR — Adaptive Model Router

**Intelligent AI model routing for Claude Code.**

AMR (Adaptive Model Router) is a free, open-source project developed to make AI-assisted work more efficient, intelligent and adaptable.

Instead of relying on one AI model for every request, AMR evaluates task difficulty and selects an appropriate model based on the complexity of the work.

The goal is simple:

**Use the right AI model for the right task, without unnecessary manual model selection.**

---

## Project Status

**Experimental / Public Beta — v0.1.0-beta**

AMR is under active development and currently requires further independent testing.

The initial release has been tested by one maintainer on Windows 11. Several core capabilities have been demonstrated, but broader compatibility, routing accuracy and subscription savings have not yet been established.

We welcome independent testing, bug reports, suggestions and contributions.

## What Does AMR Do?

AMR is designed to:

- Analyze incoming requests and estimate their difficulty on a scale from 0 to 100.
- Select an appropriate Claude model based on task requirements.
- Execute supported requests through the selected model in Claude Code.
- Escalate to more capable models when justified.
- De-escalate when simpler models are sufficient.
- Verify which model actually executed a request.
- Maintain local routing history and execution statistics.
- Provide a local dashboard for monitoring and configuration.
- Respect configured subscription usage safeguards.

AMR uses deterministic Python rules for scoring, without requiring an additional AI call for the scoring process.

## How Does AMR Work?

The basic workflow is:

**Your Request → Difficulty Assessment → Model Selection → Execution → Verification → Result**

The supported model tiers include:

| Model | Intended Use |
|---|---|
| Haiku | Simple questions and routine operations |
| Sonnet | Standard programming, analysis and professional tasks |
| Opus | Advanced reasoning and complex technical work |

Model availability depends on your Claude account, subscription and supported environment.

These are routing guidelines, not guarantees that every task will be classified perfectly.

## Supported Platforms

AMR currently focuses on Windows and Claude Code.

| Environment | Current Support |
|---|---|
| Claude Code CLI | Verified in maintainer tests |
| Claude Desktop — Code | Verified in maintainer tests |
| Claude Desktop — Chat | Partial, through optional MCP delegation |
| Claude Code interactive terminal | Not independently tested |
| Claude Cowork | Untested |
| Claude web and mobile | Recommendations only |
| macOS / Linux | Not supported yet |

Compatibility may change as Claude updates its applications.

## Installation

AMR is available as source code in the official GitHub repository.

**[[Download AMR and read the installation instructions](https://github.com/MST-Labs/AMR-Adaptive-Model-Router#installation)](https://github.com/MST-Labs/AMR-Adaptive-Model-Router#installation)**

Current requirements include Windows 10 or 11, Python 3.10 or later, and a compatible Claude Code installation signed in with a Claude subscription.

Before installing AMR:

1. Back up your existing Claude configuration.
2. Review the system requirements and known limitations.
3. Download the source code.
4. Follow the documented installation procedure.
5. Verify the installation using `amr status`.
6. Start with simple test requests before relying on AMR for important work.

Installation modifies parts of your local Claude configuration, so backups are important.

## Local Dashboard

AMR includes a local dashboard for monitoring routing activity, execution history, statistics and usage.

After installation, run:

`amr dashboard`

The documented local dashboard address is:

`http://127.0.0.1:8765`

The dashboard runs locally rather than through an AMR-hosted cloud service.

## Testing and Reliability

Maintainer testing for the initial public beta reported:

- 16 of 16 live runs executed using the selected model, according to Claude Code's API model report.
- 14 of 14 new headless Claude Code sessions activated routing.
- Live examples of both escalation and de-escalation.
- 4 of 4 controlled failed-model tests recovered through a retry.
- 2 of 2 tested dashboard background jobs completed and returned results.

These results describe a small test sample on one computer. They do **not** establish overall reliability or independently verified subscription savings.

We encourage community members to reproduce these tests and report their findings.

## Known Limitations

AMR is experimental software.

Current limitations include imperfect difficulty classification, platform-specific integration, potential model-switching context costs and incomplete support outside Claude Code.

Task decomposition and learning from execution results remain experimental and disabled in the initial release.

AMR has not yet demonstrated that it consistently saves subscription allowance compared with ordinary Claude usage.

We believe reliable, independently reproducible evidence is more important than exaggerated performance claims.

## Privacy and Security

AMR's published design uses local routing records and does not operate a separate telemetry service.

Users should still review the code, configuration changes and privacy documentation before installing any software that integrates with AI development tools.

**Never publish API keys, credentials, personal conversation logs or private system information when reporting bugs.**

## Free and Open Source

AMR is distributed under the MIT License.

The AMR software itself is free to download, use, inspect and modify under the terms of that license.

Claude subscriptions and third-party services may have separate charges, restrictions and usage limits.

AMR is an independent community project and is not affiliated with or endorsed by Anthropic.

## Help Improve AMR

AMR is at an early stage, and community participation can help shape its future.

We welcome:

- Bug reports and reproducible test results.
- Feedback about incorrect model selection.
- Compatibility reports from different Windows setups.
- Independent routing benchmarks.
- Suggestions for improvements.
- Documentation corrections.
- Contributions toward macOS and Linux support.

**[[Visit the repository](https://github.com/MST-Labs/AMR-Adaptive-Model-Router)](https://github.com/MST-Labs/AMR-Adaptive-Model-Router)**

**[[Report a bug or suggest an improvement](https://github.com/MST-Labs/AMR-Adaptive-Model-Router/issues)](https://github.com/MST-Labs/AMR-Adaptive-Model-Router/issues)**

**[[Read the contribution guidelines](https://github.com/MST-Labs/AMR-Adaptive-Model-Router/blob/main/CONTRIBUTING.md)](https://github.com/MST-Labs/AMR-Adaptive-Model-Router/blob/main/CONTRIBUTING.md)**

## Documentation

- [[Installation and usage](https://github.com/MST-Labs/AMR-Adaptive-Model-Router/blob/main/README.md)](https://github.com/MST-Labs/AMR-Adaptive-Model-Router/blob/main/README.md)
- [[Compatibility matrix](https://github.com/MST-Labs/AMR-Adaptive-Model-Router/blob/main/docs/COMPATIBILITY.md)](https://github.com/MST-Labs/AMR-Adaptive-Model-Router/blob/main/docs/COMPATIBILITY.md)
- [[Known limitations](https://github.com/MST-Labs/AMR-Adaptive-Model-Router/blob/main/docs/KNOWN-LIMITATIONS.md)](https://github.com/MST-Labs/AMR-Adaptive-Model-Router/blob/main/docs/KNOWN-LIMITATIONS.md)
- [[Testing and evidence](https://github.com/MST-Labs/AMR-Adaptive-Model-Router/blob/main/docs/TESTING.md)](https://github.com/MST-Labs/AMR-Adaptive-Model-Router/blob/main/docs/TESTING.md)
- [[Privacy policy](https://github.com/MST-Labs/AMR-Adaptive-Model-Router/blob/main/PRIVACY.md)](https://github.com/MST-Labs/AMR-Adaptive-Model-Router/blob/main/PRIVACY.md)
- [[Security policy](https://github.com/MST-Labs/AMR-Adaptive-Model-Router/blob/main/SECURITY.md)](https://github.com/MST-Labs/AMR-Adaptive-Model-Router/blob/main/SECURITY.md)
- [[MIT License](https://github.com/MST-Labs/AMR-Adaptive-Model-Router/blob/main/LICENSE)](https://github.com/MST-Labs/AMR-Adaptive-Model-Router/blob/main/LICENSE)

---

## Important Disclaimer

**AMR is experimental software provided "AS IS", without warranty, subject to the MIT License and applicable law.**

You install and use AMR at your own risk. Back up your configurations, review the documentation and independently verify its suitability for your environment.

---

**AMR — Adaptive Model Router**

*Smarter routing. Appropriate models. Verifiable execution.*

**© 2026 The AMR contributors. Licensed under MIT.**