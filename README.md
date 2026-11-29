# IPO Adjudicator

Give this Agent Skill a company name and it will find the public offer documents, investigate material claims against independent records, and write a cited equity research memo. It works with Indian DRHPs and RHPs as well as public prospectuses in other markets. The memo shows who gets the proceeds, how profits translate into cash, and what evidence could change the assessment.

## Install

The portable skill lives in [`skills/ipo-adjudicator`](skills/ipo-adjudicator). The [Skills CLI](https://github.com/vercel-labs/skills) detects installed harnesses. Use `--agent` to select one explicitly:

```sh
npx skills add djokester/ipo-adjudicator --skill ipo-adjudicator
```

To install by hand, clone the repository and copy the entire `skills/ipo-adjudicator` directory into one of the directories below. Keep `SKILL.md` and `references/` together. Project paths are relative to the consuming project root. User paths apply across projects.

| Harness | Project skills directory | User skills directory |
| --- | --- | --- |
| [Claude Code](https://code.claude.com/docs/en/skills) | `.claude/skills/` | `~/.claude/skills/` |
| [OpenAI Codex](https://learn.chatgpt.com/docs/build-skills) | `.agents/skills/` | `~/.agents/skills/` |
| [OpenCode](https://opencode.ai/docs/skills/) | `.opencode/skills/` | `~/.config/opencode/skills/` |
| [Cursor](https://cursor.com/docs/context/skills) | `.cursor/skills/` | `~/.cursor/skills/` |
| [GitHub Copilot in VS Code](https://code.visualstudio.com/docs/agent-customization/agent-skills) | `.github/skills/` | `~/.copilot/skills/` |
| [Gemini CLI](https://geminicli.com/docs/cli/skills/) | `.gemini/skills/` | `~/.gemini/skills/` |

For example, from this repository, install for your Codex user:

```sh
mkdir -p "$HOME/.agents/skills"
cp -R skills/ipo-adjudicator "$HOME/.agents/skills/"
```

For [Claude's Skills upload](https://support.claude.com/en/articles/12512198-how-to-create-custom-skills) where available, zip the entire skill folder and upload it under **Customize → Skills**. This creates the required top-level `ipo-adjudicator/` directory in the archive:

```sh
(cd skills && zip -r ../ipo-adjudicator.zip ipo-adjudicator)
```

For any other harness that supports the [Agent Skills format](https://agentskills.io/specification), place the same folder in the harness's documented skills directory. Start a new session if an already running session does not discover it.

## Use

```text
Use ipo-adjudicator to investigate Swiggy Limited's IPO.
Use ipo-adjudicator to investigate Swiggy Limited as of its first public draft.
Use ipo-adjudicator to investigate this prospectus: <public URL>.
Use ipo-adjudicator to compare two issuers' use of proceeds and check what happened after listing.
```

In Claude Code you can also enter `/ipo-adjudicator Swiggy Limited`. In Codex you can select `$ipo-adjudicator` and provide the issuer in the prompt. The skill uses whatever public web and PDF tools your harness makes available. It requires no separate runtime, API key, or account. If the harness lacks web access, provide the filing or its text and expect a limited report that identifies any unverified claims.

The output includes a filing timeline, offer and ownership bridge, financial reconstruction, independent checks, valuation where supported, and a source register. For a narrower question, it can test a specific claim, compare comparable figures across issuers, or check an original prospectus against later disclosures. The skill saves a Markdown report when it can write files and returns it in chat otherwise.
