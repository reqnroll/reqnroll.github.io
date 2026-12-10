---
layout: post
title: "Reqnroll IDE Support reaches Release Candidate"
date: 2026-12-10
categories: News
tags: Release VisualStudio VSCode Rider IDE
image: assets/images/2026/eric-nopanen-8e0EHPUx3Mo-unsplash-1024.webp
image_caption: "Photo by Eric Nopanen on Unsplash"
author: gasparnagy
---

**A new preview of Reqnroll IDE Support for Visual Studio, Visual Studio Code and JetBrains Rider is now available. We consider this version a Release Candidate: it is feature complete for the first release, and from now on we focus on bugs and stability. Now is a great time to try it in your daily work.**

<!--more-->

In October we [introduced Reqnroll IDE Support](/news/2026/10/reqnroll-ide-support-preview/): one Reqnroll experience across Visual Studio, VS Code and Rider, built on a shared language server. Since then, many of you have tried the preview, reported issues and shared ideas. Thank you! Your feedback shaped this release.

## What "Release Candidate" means

The new version ([v2026.3.2090](https://github.com/reqnroll/Reqnroll.IdeSupport/releases/tag/v2026.3.2090)) is still marked as a preview, but we consider it a Release Candidate. The features planned for the first release are in place. Between now and the final release we will focus on fixing bugs and improving stability, not on adding new features.

So if you were waiting for the right moment to switch, this is it. We encourage you to use the new IDE Support in your day-to-day work and tell us about anything that does not work as you expect.

## What's next

We plan to make the first official release of Reqnroll IDE Support in **January 2027**. From then on, the new IDE Support becomes the recommended Reqnroll integration for all three IDEs, and we will start phasing out the old IDE extensions. The old extensions will stay available on the marketplaces as a backup, so you can always go back to them if you need to.

Until then, the preview and the existing integrations can be installed side by side. In Visual Studio and Rider, keep only one of them enabled at a time to avoid conflicting editor features.

## Main areas of improvement

This release addresses 76 issues. The main areas of improvement are:

* **Debugging and running:** In VS Code and Rider you can set breakpoints on steps in `.feature` files, and Step Into takes you to the step definition. In Rider, scenarios get Rider's own test gutter marks, and failed steps are marked after a test run. In VS Code, test results now show up in feature files.
* **Navigation and authoring:** In Visual Studio, Go to Step Definition and Go to Hooks also work for bindings in referenced DLLs and NuGet packages. The "Define step(s)" quick fix can copy the generated step definitions to the clipboard, and formatting can keep repeated step keywords as you wrote them.
* **Rename Step:** Renaming steps is much more robust. It now handles regular expression step definitions, raw string literals, optional parts and empty parameter values correctly.
* **Performance and stability:** Typing in very large feature files in Visual Studio is much smoother, the language server restarts on its own after a crash in Rider, and we fixed several stability issues of the language server.
* **Privacy:** A new [privacy policy](https://github.com/reqnroll/Reqnroll.IdeSupport/blob/main/PRIVACY.md) explains what anonymous usage statistics the extensions send and how to turn them off.

For a summary of the release, see the [release summary](https://github.com/orgs/reqnroll/discussions/1123#discussioncomment-20271450). The full list of changes is in the [release notes](https://github.com/reqnroll/Reqnroll.IdeSupport/releases/tag/v2026.3.2090).

Note that the Rider plugin now targets Rider 2026.3. If you are still on Rider 2026.2, keep the previous plugin version.

## Documentation

Reqnroll IDE Support comes with comprehensive documentation. The [IDE Support documentation](https://docs.reqnroll.net/latest/ide-support/index.html) covers installation for each IDE, the editing and navigation features, running and debugging scenarios, and configuration options. If you want to know what the new IDE Support can do, or how to set it up for your project, start there.

## Try it and tell us what you find

Install or update the extension from the Visual Studio Marketplace, the VS Code Marketplace or the JetBrains Marketplace. The [installation guide](https://docs.reqnroll.net/latest/ide-support/installation/index.html) describes the steps for each IDE.

Your feedback is especially important now. We would particularly like to hear how the extension works for large repositories, multi-project solutions and less common step definition styles. Please report problems in the [Reqnroll.IdeSupport GitHub repository](https://github.com/reqnroll/Reqnroll.IdeSupport/issues), and attach the extension log if you can. Every issue reported now helps make the January release solid.

Thank you to [Chris Rudolphi](https://github.com/clrudolphi) for leading the development, and to everyone who tested the preview and filed issues.
