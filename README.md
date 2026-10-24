# shoya-skills

Skills for AI harness.

## List

Skills in `skills/`

* `dev/` — daily coding (unstable)
  * `shoya-ask` — high-signal clarification with minimal questions and implementation-ready specs
  * `shoya-build` — minimal end-to-end implementation with risk-based verification
  * `shoya-debug` — evidence-first debugging that proves root causes before repair
  * `shoya-review` — outsider review that questions intent and verifies changes end to end
  * `shoya-reverse` — REA-powered investigation of application behavior with evidence and implementation handoffs

## Install

Install these skills from the repository with the shared skills CLI:

```bash
npx skills@latest add shoyaa0815/shoya-skills
```

Choose the skills and target agents when prompted. The installer copies each
selected `SKILL.md` directory into the location supported by that agent.

To install non-interactively, pass the target agent and skill names:

```bash
npx skills@latest add shoyaa0815/shoya-skills --agent codex --skill shoya-ask --skill shoya-build --skill shoya-debug --skill shoya-review --skill shoya-reverse --yes
```

Update installed skills later with:

```bash
npx skills update
```

## Using shoya-reverse

`shoya-reverse` uses [REA](https://github.com/morluto/rea) to investigate existing
applications, websites, and binaries. Installing the skill provides instructions;
REA must be available separately through MCP or an existing `rea` CLI.

To connect REA to your agent, run the official setup command:

```bash
npx rea-agents setup
```

Select your agent, review and approve the proposed changes, then restart it.
Target-specific analysis may require additional tools; see the
[REA installation guide](https://github.com/morluto/rea/blob/main/docs/installation.md).

Example request:

```text
$shoya-reverse Explain how clipboard handling works in the Electron app at /path/to/app, with evidence.
```

Ask for implementation when you want the findings carried into your project;
`shoya-build` can use the behavior and evidence as its implementation contract.
