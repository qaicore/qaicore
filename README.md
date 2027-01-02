# Hi, I'm qai

I learn computer science in public, and I learn the most by fixing real software. I'm working my way down from web apps to the systems below them: databases, build pipelines, and programs that run on many computers at once.

## Merged into open source

| Project | What I changed |
| :-- | :-- |
| **[REA](https://github.com/morluto/rea)** ![stars](https://img.shields.io/github/stars/morluto/rea?style=flat&label=%E2%98%85&color=30363d)<br>takes programs apart to see how they work | When somebody splits a command with `\` in PowerShell, the error now says what went wrong and how to retry. [#26014](https://github.com/morluto/rea/pull/26014) |
| **[Astryx](https://github.com/meta/astryx)** ![stars](https://img.shields.io/github/stars/meta/astryx?style=flat&label=%E2%98%85&color=30363d)<br>Meta's design system | The menu button on phones keeps its icon when an app passes an empty value. Before, the button was invisible. [#15741](https://github.com/meta/astryx/pull/15741)<br>`changeset:new` finds the changed packages on Windows too. [#15745](https://github.com/meta/astryx/pull/15745)<br>The avatar counter and the selector keep their default when an app passes an empty value. Before, they were blank. [#15746](https://github.com/meta/astryx/pull/15746) |
| **[Recharts](https://github.com/recharts/recharts)** ![stars](https://img.shields.io/github/stars/recharts/recharts?style=flat&label=%E2%98%85&color=30363d)<br>charts for React, used in 890,000+ projects | Removed an `any` from the tooltip code, so TypeScript checks that code instead of skipping it. [#8801](https://github.com/recharts/recharts/pull/8801) |
| **[commitlint](https://github.com/conventional-changelog/commitlint)** ![stars](https://img.shields.io/github/stars/conventional-changelog/commitlint?style=flat&label=%E2%98%85&color=30363d)<br>checks commit messages, used in 33,000+ projects | When PowerShell saves a config file as UTF-16, the error now says so. [#5267](https://github.com/conventional-changelog/commitlint/pull/5267)<br>The setup commands in the docs work in new npm projects again. [#5258](https://github.com/conventional-changelog/commitlint/pull/5258) |
| **[Dreamshift](https://github.com/dreamshiftdev/dreamshift)** ![stars](https://img.shields.io/github/stars/dreamshiftdev/dreamshift?style=flat&label=%E2%98%85&color=30363d)<br>AI agents that work in the background | On Windows, the app opens invite links again. Before, it ignored them. [#9344](https://github.com/dreamshiftdev/dreamshift/pull/9344)<br>The copied setup text has a command that works in PowerShell. [#9345](https://github.com/dreamshiftdev/dreamshift/pull/9345) |

**In review:** more fixes for Recharts. See [everything that is open](https://github.com/search?q=author%3Aqaicore+is%3Apr+is%3Aopen+-user%3Aqaicore&type=pullrequests) and [everything that got merged](https://github.com/search?q=author%3Aqaicore+is%3Apr+is%3Amerged+-user%3Aqaicore&type=pullrequests).

## Things I built

- **[Inkwell](https://github.com/qaicore/inkwell)**: draw on one frame of a video, and the drawing moves with you through the clip. My entry for Meta's AI developer hackathon in 2026.
- **[pattern-log](https://github.com/qaicore/pattern-log)**: counts my LeetCode tries by pattern and shows me what I get wrong most often. Built with Node, MongoDB and Recharts.
- **[threat-detection-api](https://github.com/qaicore/threat-detection-api)**: an API where security analysts save threats and work on cases. Built with FastAPI, PostgreSQL and Docker.
