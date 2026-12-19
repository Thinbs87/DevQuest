<p align="center">
  <img src="devquest-logo.png" width="144" alt="DevQuest pixel shield with green code brackets and a golden star">
</p>

<h1 align="center">DevQuest</h1>

<p align="center"><strong>19 skill tracks · 190 quests · 50 achievements</strong></p>
<p align="center"><a href="https://github.com/Thinbs87/DevQuest/releases/tag/v2.0.0">v2.0.0</a> · <a href="BRAND.md">Brand guide</a> · <a href="devquest/README.md">Setup guide</a></p>

Turn your public GitHub activity into a pixel-art learning journal. A shield tracks HTML, a cloak tracks CSS, and a tiny snake grows as you practice Python.

[Instalação em português](devquest/README.md) · [Guia de estudo](devquest/GUIA.md) · [Contributing](devquest/CONTRIBUTING.md) · [MIT](LICENSE)

![Three stages of the pixel character, with evolving equipment and a snake companion](evolution.svg)

## How progression works

DevQuest reads commits from your own public repositories and turns them into SVG panels for a GitHub profile README. GitHub Actions refreshes the panels daily. Python uses the standard library and Git.

- **Practice** earns XP for code changes, files and active days. The technology ranking covers the last 365 days.
- **Quests** require evidence. For example, HTML level 5 requires publishing an original site. Writing more lines alone cannot unlock it.
- **Equipment** evolves across 19 skill tracks, each with 10 stages. The character has 100 levels and 50 achievements to collect.

The panels combine code patterns with self-reported milestones. They describe learning activity and cannot establish authorship, code quality or professional seniority.

<details>
<summary>Explore the skill map with sample data</summary>

![A character surrounded by skill paths, with level numbers and gear icons](tree.svg)

</details>

## Try it offline

Install Python 3.11+ and Git. From the repository root, run

```sh
python devquest/main.py --demo
python devquest/check.py
python devquest/test_offline.py
```

Open `demo/hero.svg` and `demo/armory.svg` in your browser. The demo uses simulated activity. No token is needed.

## Add it to your profile

1. Back up your current profile README. In [progresso.json](devquest/progresso.json), set your name, introductions, projects and learning milestones. Keep personal secrets out of this public file.
2. Run `python devquest/profile.py YOUR_USERNAME`. Review the three drafts in `profile-preview/`. The generator leaves existing files untouched.
3. Copy `devquest/` and [the workflow](.github/workflows/snake.yml) into the main branch of your **YOUR_USERNAME/YOUR_USERNAME** profile repository. Check for existing files with the same names. The workflow publishes to the output branch using the built-in GitHub token.
4. When Actions succeeds, check `hero.svg` in output. Merge the drafts into your profile README files. Keep the generated demo folder local.

In the DevQuest source repository, the workflow runs offline tests. Publishing only runs in a repository whose name matches its owner. A fork named DevQuest will not modify your profile.

## Para quem está aprendendo

Comece pelo [guia de instalação](devquest/README.md). Para entender por que o nível pode parar mesmo com a barra de XP cheia, siga [o caminho de um commit até o ranking](devquest/GUIA.md). O guia inclui exercícios e explica quais missões dependem de confirmação manual.

This educational project was developed with AI assistance. Contributions, translations and examples of inaccurate detections are welcome. See [how to contribute](devquest/CONTRIBUTING.md).
