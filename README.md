# IPO Adjudicator

Give this Agent Skill a company name or public filing and it will write a cited IPO investigation. It works with Indian DRHPs and RHPs as well as public prospectuses in other markets. The memo shows who gets the proceeds, how profits translate into cash, and what evidence could change the assessment.

## Disclaimer and limitation of liability

IPO Adjudicator is an AI-assisted tool for checking public filings and other public records for general information and education. The software and its copyright holder do not offer financial or investment advice or create an adviser-client relationship through use of the skill alone.

Each memo identifies the records it examines and distinguishes issuer statements, calculated results and interpretations. AI-generated analysis does not speak on behalf of the software's copyright holder or the sources it cites.

Verify material facts against the operative prospectus and other original sources. Investing involves market risk, including loss of capital. For personal advice, consult an adviser authorised in your jurisdiction. See [SEBI investor guidance](https://investor.sebi.gov.in/cautiontoinvestor.html) for India.

The [bundled disclaimer](skills/ipo-adjudicator/DISCLAIMER.md) contains the full no-advice notice and the software copyright holder's warranty and liability terms, subject to applicable law. Section 5 of the [license](LICENSE) separately addresses warranties for the licensed skill and the licensor's liability to licensees.

**For publishers and service providers covering Indian securities:** SEBI regulates investment advice and research separately. The Investment Advisers Regulations exclude advice in specified media widely available to the public from their definition of investment advice. The Research Analysts Regulations have no equivalent public-media exclusion and separately address public opinions on securities and public offers. Issuer-specific research or an IPO opinion provided as a business for direct or indirect consideration can be regulated even without a buy or sell call. An educational or no-advice label does not create an exemption. Regulation 4 also requires persons outside India issuing covered research on securities listed or proposed for listing on an Indian exchange to have an agreement with a registered research analyst or research entity. [SEBI Investment Advisers Regulations, regulations 2–4 and 18](https://www.sebi.gov.in/legal/regulations/nov-2025/securities-and-exchange-board-of-india-investment-advisers-regulations-2013-and-securities-last-amended-on-november-25-2025-_98246.html) · [SEBI Research Analysts Regulations, regulations 2–4 and 18–21](https://www.sebi.gov.in/legal/regulations/oct-2026/securities-and-exchange-board-of-india-research-analysts-regulations-2014-last-amended-on-october-10-2026-_105294.html)

Check the [publisher guidance](skills/ipo-adjudicator/references/publisher-guidance.md) before distributing a memo or a public post. Keep the publisher's applicable identity, registration status, interests, conflicts, compensation and AI-use disclosures separate from the filing analysis. Paid or client use may need separate commercial permission under the [license](#license).

The skill can cite offer terms and price-based figures as disclosed in filings. As a project policy, separately retrieved secondary-market prices for securities traded on Indian exchanges must be at least 30 days old and usable under the source's terms. SEBI's circular separately addresses sharing market data for investor education and using recent prices to indicate future prices, advice or recommendations. [Skill price policy](skills/ipo-adjudicator/SKILL.md#market-price-data) · [SEBI price-data circular](https://www.sebi.gov.in/legal/circulars/may-2026/norms-for-sharing-and-usage-of-price-data-for-educational-purposes_101293.html)

## Install

The portable skill lives in [`skills/ipo-adjudicator`](skills/ipo-adjudicator). The [Skills CLI](https://github.com/vercel-labs/skills) detects installed harnesses. Use `--agent` to select one explicitly. Run this from the project that will use the skill, once it is on the repository's default branch.

```sh
npx skills add djokester/ipo-adjudicator --skill ipo-adjudicator
```

To try an unmerged revision, check out its branch locally and install from that checkout's absolute path. The bare GitHub repository name above reads the default branch.

```sh
npx skills add /absolute/path/to/ipo-adjudicator --skill ipo-adjudicator
```

For a shared project installation, Skills CLI 1.9.1 stores one folder in `.agents/skills/` for Codex, OpenCode, Cursor, Gemini CLI and GitHub Copilot CLI, then normally links it from `.claude/skills/` when Claude Code is selected. Use `--copy` if your environment needs a real directory at the Claude path. Keep one installation per harness and scope. A second copy with the same skill name can shadow the updated copy, and precedence varies by harness and version. For example, Gemini CLI prefers `.agents/skills/` to `.gemini/skills/` at the same scope.

To install by hand, copy the entire `skills/ipo-adjudicator` directory into one of the directories below. Keep `SKILL.md` and `references/` together. Project paths are relative to the consuming project root. User paths apply across projects.

| Harness | Project skills directory | User skills directory |
| --- | --- | --- |
| [Claude Code](https://code.claude.com/docs/en/skills) | `.claude/skills/` | `~/.claude/skills/` |
| [OpenAI Codex](https://learn.chatgpt.com/docs/build-skills) | `.agents/skills/` | `~/.agents/skills/` |
| [OpenCode](https://opencode.ai/docs/skills/) | `.opencode/skills/` | `~/.config/opencode/skills/` |
| [Cursor](https://cursor.com/docs/skills) | `.cursor/skills/` | `~/.cursor/skills/` |
| [GitHub Copilot in VS Code](https://code.visualstudio.com/docs/agent-customization/agent-skills) | `.github/skills/` | `~/.copilot/skills/` |
| [GitHub Copilot CLI](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-skills) | `.agents/skills/` | `~/.agents/skills/` |
| [Gemini CLI](https://geminicli.com/docs/cli/skills/) | `.gemini/skills/` | `~/.gemini/skills/` |

From this repository, you can install to the shared user directory for harnesses that discover it.

```sh
mkdir -p "$HOME/.agents/skills"
cp -R skills/ipo-adjudicator "$HOME/.agents/skills/"
```

For [Claude's Skills upload](https://support.claude.com/en/articles/12512198-how-to-create-custom-skills) where available, zip the entire skill folder and upload it under **Customize → Skills**. The command below creates an archive with the required top-level `ipo-adjudicator/` directory.

```sh
(cd skills && zip -r ../ipo-adjudicator.zip ipo-adjudicator)
```

For any other harness that supports the [Agent Skills format](https://agentskills.io/specification), place the same folder in the harness's documented skills directory. Start a new session if an already running session does not discover it.

## Use

```text
Investigate the <Company> IPO.
Any red flags in the <Company> DRHP?
Use ipo-adjudicator to investigate <public filing URL> as of <date>.
Compare <Company A> and <Company B>'s use of proceeds and check what happened after listing.
Draft a short public post with cited findings from <Company>'s DRHP.
```

- **Claude Code** and **Copilot CLI** accept `/ipo-adjudicator` followed by the issuer or filing. **VS Code Copilot** lists the skill in the chat `/` menu.
- **Codex** accepts `$ipo-adjudicator` followed by your question.
- **OpenCode** loads the skill when you ask for `ipo-adjudicator` by name. OpenCode v2 also supports the explicit `@ipo-adjudicator` mention.
- **Gemini CLI** loads the skill when you ask for `ipo-adjudicator` by name and confirm activation in an interactive session. Use `/skills list` to check discovery.

The skill uses the harness's public web and PDF tools and needs no separate runtime or account. Search and document access depend on your configuration. Local Codex defaults to cached search. Use `codex --search` or set `web_search = "live"` for current results. OpenCode may require search permission and a configured provider. [Codex web search](https://learn.chatgpt.com/docs/web-search) · [OpenCode web search](https://opencode.ai/docs/websearch/)

If web access or a filing is unavailable, attach a copy or provide an official link when you can. Without it, the skill delivers the report or lead sheet that available evidence supports and marks any unresolved or inaccessible records.

The full memo includes a filing timeline, offer and ownership bridge, financial reconstruction, forensic scorecard, independent checks, valuation where supported, and a source register. It can also test a claim, compare issuers, or check an original prospectus against later disclosures. For a public post, it produces a draft alongside the evidence memo. The skill saves a Markdown report when it can write files and returns it in chat otherwise.

## Validate changes

The [validation workflow](.github/workflows/validate.yml) runs the Agent Skills reference validator, checks local Markdown links and the skill version, and installs the checkout into a clean project with Skills CLI. The version lives in `metadata.version` in `SKILL.md`. Update it when releasing changes to the skill.

## License

Copyright (c) 2026 djokester

IPO Adjudicator is licensed under [Creative Commons Attribution-NonCommercial 4.0 International](https://creativecommons.org/licenses/by-nc/4.0/). See the [license text](LICENSE). When sharing the skill or an adaptation, give appropriate credit to `djokester/ipo-adjudicator`, link to the license, and indicate changes. The installable package includes the [attribution notice](skills/ipo-adjudicator/NOTICE.md).

For commercial use requiring permission, contact the [repository owner](https://github.com/djokester) for a separate license.
