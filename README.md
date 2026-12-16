# Obsidian

**A virtual environment for workloads that need an explicit boundary.**

Obsidian is a Lucid Studios project exploring how to run a workload in its own virtual machine, control what crosses the boundary and recover from an unexpected stop.

**Project status — experimental.** This repository contains the project overview and design notes. There is no public installer, executable or source release yet.

![Obsidian design with one inbound passage and one outbound passage, both closed around an empty virtual machine](boundary.svg)

## What would you use it for?

Imagine running a build with only the inputs you approved. You want to know what entered, what came out, and whether a restart changed those conditions. That is the use case guiding Obsidian. The first prototype starts one step earlier, with an empty environment and both passages closed.

## What happens when it stops?

| Situation | Intended behavior |
| --- | --- |
| An operator requests a stop | Keep the environment stopped until a new start is requested. |
| The virtual machine exits unexpectedly | Check the inputs before attempting a bounded recovery. |
| The supervisor cannot establish what happened | Pause recovery and surface the uncertainty for review. |

Read the [prototype notes](PROTOTYPE.md) for the scope of the current work and how to interpret the results.

## Follow the project

- [Releases](https://github.com/Lucid-Studios/Obsidian/releases) will list public builds when available.
- [Issues](https://github.com/Lucid-Studios/Obsidian/issues) are open for general questions and documentation feedback. Keep credentials, personal information, logs and security-sensitive details out of public issues.
- [Project Sanctuary](https://github.com/Lucid-Studios/Project-Sanctuary) is a related Lucid Studios project. Obsidian is designed to stand alone.

Obsidian is an independent Lucid Studios project unrelated to the Obsidian note-taking application.
