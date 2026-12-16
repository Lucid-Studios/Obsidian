# Obsidian

**What should a virtual machine be allowed to read, write and recover?**

Obsidian is a Lucid Studios experiment in running workloads inside a virtual machine with explicit rules for input, output and recovery. The host supervises the machine and checks the conditions for starting or resuming work.

**Experimental · Documentation only.** No public installer, executable or source package is available.

## Latest experiment · 16 December 2026

We moved a set of 32 runtime files between two test environments on one computer. A tool on the host wrote encrypted synthetic records to a selected directory. The running guest kept the same boot and had no storage drive attached.

[Read the storage and transfer results](STORAGE.md) · [Explore the original prototype](PROTOTYPE.md)

## The starting point

![The original prototype has an empty virtual machine between closed input and output passages](boundary.svg)

Imagine giving a build system a source archive and asking for one compiled package back. Which files can it read? Where can it write? If the build stops halfway through, how do you know whether it already delivered the package?

We started with an empty virtual machine and both passages closed. That let us study how the supervisor responds to a stop before introducing a workload.

## What happens when it stops?

| Situation | Intended behavior |
| --- | --- |
| An operator requests a stop | Keep the environment stopped until a new start is requested. |
| The virtual machine exits unexpectedly | Check the expected inputs and the retry limit before attempting recovery. |
| The supervisor cannot establish what happened | Pause recovery and show the operator what remains uncertain. |

## Alpha access

The first Alpha will be invitation only. A Lucid Studios team member will verify each tester by email before granting private access to a specific build. Invitations are not open yet.

If you receive an invitation, reply privately from the address that received it. Keep your email address and invitation out of public issues. Do not send passwords, recovery keys or one-time sign-in codes.

## Follow the project

- [Releases](https://github.com/Lucid-Studios/Obsidian/releases) will list public builds when available.
- [Issues](https://github.com/Lucid-Studios/Obsidian/issues) are open for general questions and documentation feedback. Keep credentials, personal information, logs and security-sensitive details out of public issues.
- [Project Sanctuary](https://github.com/Lucid-Studios/Project-Sanctuary) is a related Lucid Studios project. Obsidian is designed to stand alone.

Obsidian is an independent Lucid Studios project unrelated to the Obsidian note-taking application.
