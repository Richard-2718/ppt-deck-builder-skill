# Academic PowerPoint deck builder

Turn a research paper into a slide outline, figure references and separate speaker notes. The `ppt-deck-builder` skill also supports group meetings, thesis defenses, engineering presentations and CFD or COMSOL results.

[Read the workflow](SKILL.md) · [Download the example deck](examples/paper-reading-v0.4-balanced-polished.pptx) · [Install the skill](#install-the-skill)

| Cover | Method | Analysis |
|:---:|:---:|:---:|
| [![Cover of the example paper presentation](examples/example1.png)](examples/example1.png) | [![Method slide from the example presentation](examples/example2.png)](examples/example2.png) | [![Analysis slide from the example presentation](examples/example3.png)](examples/example3.png) |

The example shows how to introduce a paper, explain the method and use an original figure to support a finding. Select any slide to inspect it at full size.

**Source paper**

刘明坤, 徐辰, 曾荆州, 等. 水下航行体尾流演化特征的数值模拟研究[J]. 舰船科学技术, 2024, 46(04): 27-34.

## Plan a presentation

1. **Define the talk.** Provide the source material, audience, slide count and any template you have permission to use. When a template is available, start with its layouts.
2. **Choose evidence.** Identify the claim on each results slide, select the original figure that supports it and record its source. Reserve conceptual illustrations for explaining ideas.
3. **Write for the audience.** Keep the titles, figures and key findings on the slide. Put the longer explanation in the speaker notes.
4. **Review the deck.** Check title consistency, text size, whitespace, figure legibility and attribution. Look for missing Chinese characters and encoding errors such as `????`.

Choose a [presentation template](templates/) with layouts for a cover, contents, section dividers, figure-heavy results and conclusions. “BIT-style” describes a green and white design inspired by presentations at Beijing Institute of Technology. This is an independent project without institutional endorsement. The skill does not distribute official BIT templates, logos or seal source files. Supply your own authorized institutional materials.

## Install the skill

From the repository root, run the following in PowerShell to install the Markdown workflow for Codex. The command copies the skill file only.

```powershell
$target = "$env:USERPROFILE\.codex\skills\ppt-deck-builder"
New-Item -ItemType Directory -Force -Path $target
Copy-Item -Force .\SKILL.md $target
```

Restart Codex or refresh skills so it can discover `ppt-deck-builder`. Supply your template and source material with the assignment.

### Use another agent

Claude Code, Cursor and other agents that can read Markdown can follow [SKILL.md](SKILL.md) directly. The available outputs depend on the agent’s PDF analysis, file handling and PowerPoint capabilities.

```text
Read SKILL.md and follow the ppt-deck-builder workflow.
Use the authorized template I supplied. Build a presentation from the paper,
track the source of each figure and keep the speaker notes separate.
```

## Example prompts

| Task | Prompt |
|---|---|
| Outline | Use ppt-deck-builder to outline a paper presentation from the current PDF. |
| Group meeting | Create a BIT-style group meeting deck. Use the paper’s original figures for evidence and limit generated illustrations to concepts. |
| Full report | Use my template to create a 15-slide paper presentation with separate speaker notes. |
| Review | Check title consistency, text size, whitespace, figure readability, source tracking and Chinese text rendering. |

## Sharing and reuse

Keep private papers, thesis drafts, unpublished results, official university templates, logo source files, credentials, `.env` files and local caches out of public commits. Share a paper, extracted figure, deck or preview only when you have permission to redistribute the material it contains.

Check the applicable license before reuse. In the absence of a license, all rights are reserved by default.
