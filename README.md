<a href="https://github.com/search?q=author%3Aqaicore+is%3Apr+is%3Amerged+-user%3Aqaicore&type=pullrequests">
<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/whoami-still.svg">
  <img src="assets/whoami.svg" width="100%" alt="A PowerShell window. The command whoami answers qai in big letters made of text characters, and five red tentacles grow out behind the name.">
</picture>
</a>

I fix bugs in software that other people rely on. So far 9 of my pull requests are merged, and 5 of those fixed something that broke on Windows, the system I work on.

This spring I start a computer science degree in New York, and **I'm looking for a software internship for summer 2027**.

## What I fixed

| Project | What was broken |
| :-- | :-- |
| **[REA](https://github.com/morluto/rea)** ![stars](https://img.shields.io/github/stars/morluto/rea?style=flat&label=%E2%98%85&color=30363d)<br>takes programs apart to see how they work | A command split with `\` in PowerShell gave a confusing error. Now the error says what went wrong and how to retry. [#26014](https://github.com/morluto/rea/pull/26014) |
| **[Astryx](https://github.com/meta/astryx)** ![stars](https://img.shields.io/github/stars/meta/astryx?style=flat&label=%E2%98%85&color=30363d)<br>Meta's design system | The menu button on phones could lose its icon, so nobody could see the button. [#15741](https://github.com/meta/astryx/pull/15741)<br>`changeset:new` found no changed packages on Windows. [#15745](https://github.com/meta/astryx/pull/15745)<br>The avatar counter and the selector could show up blank. [#15746](https://github.com/meta/astryx/pull/15746) |
| **[Recharts](https://github.com/recharts/recharts)** ![stars](https://img.shields.io/github/stars/recharts/recharts?style=flat&label=%E2%98%85&color=30363d)<br>charts for React, used in 890,000+ projects | An `any` made TypeScript skip part of the tooltip code. Now TypeScript checks that part too. [#8801](https://github.com/recharts/recharts/pull/8801) |
| **[commitlint](https://github.com/conventional-changelog/commitlint)** ![stars](https://img.shields.io/github/stars/conventional-changelog/commitlint?style=flat&label=%E2%98%85&color=30363d)<br>checks commit messages, used in 33,000+ projects | A config file that PowerShell saved as UTF-16 gave an error nobody could read. Now the error names the problem. [#5267](https://github.com/conventional-changelog/commitlint/pull/5267)<br>The setup commands in the docs failed in new npm projects. [#5258](https://github.com/conventional-changelog/commitlint/pull/5258) |
| **[Dreamshift](https://github.com/dreamshiftdev/dreamshift)** ![stars](https://img.shields.io/github/stars/dreamshiftdev/dreamshift?style=flat&label=%E2%98%85&color=30363d)<br>AI agents that work in the background | The Windows app ignored invite links. [#9344](https://github.com/dreamshiftdev/dreamshift/pull/9344)<br>The setup text had a command that fails in PowerShell. [#9345](https://github.com/dreamshiftdev/dreamshift/pull/9345) |

**In review:** more fixes for Recharts. See [everything that is open](https://github.com/search?q=author%3Aqaicore+is%3Apr+is%3Aopen+-user%3Aqaicore&type=pullrequests) and [everything that got merged](https://github.com/search?q=author%3Aqaicore+is%3Apr+is%3Amerged+-user%3Aqaicore&type=pullrequests).

## What I built

- **[Inkwell](https://github.com/qaicore/inkwell)**: draw on one frame of a video, and the drawing moves with you through the clip. My entry for Meta's AI developer hackathon in 2026. [Watch the demo](https://youtu.be/o81Fu5iE4TU)
- **Suspect**: a party game for one phone. It gives the clues, everybody draws the suspect, and then it shows who it was. Built with React. [Play it](https://suspect-2cn.pages.dev)
- **[pattern-log](https://github.com/qaicore/pattern-log)**: counts my LeetCode tries by pattern and shows me what I get wrong most often. Built with Node, MongoDB and Recharts.
- **[threat-detection-api](https://github.com/qaicore/threat-detection-api)**: an API where security analysts save threats and work on cases. Built with FastAPI, PostgreSQL and Docker.
