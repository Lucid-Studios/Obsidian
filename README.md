# Obsidian

**What should a virtual machine be allowed to read, write and recover?**

Obsidian is a Lucid Studios experiment in running workloads inside a virtual machine with explicit rules for input, output and recovery. The host supervises the machine and checks the conditions for starting or resuming work.

**Experimental · Documentation only.** No public installer, executable or source package is available.

## Host storage experiment · 16 December 2026

We moved a set of 32 runtime files between two test environments on one computer. A tool on the host wrote encrypted synthetic records to a selected directory. The running guest kept the same boot and had no storage drive attached.

[Read the storage and transfer results](STORAGE.md) · [Explore the original prototype](PROTOTYPE.md)

### What the experiment established

The host could move the selected files and check its own records. The guest stayed on the same boot, so this result leaves guest storage, restart recovery and portability to another computer untested. Use [the prototype](PROTOTYPE.md) for the earlier design and [the experiment](STORAGE.md) for the conditions of the test.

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

## Public Alpha and Lab certification

We plan to publish the Obsidian Alpha for public download. Anyone will be able to download the build without email verification. The build is still in testing.

Downloading or running Obsidian grants no Lab verification or certification. Both require separate review through email. Keep personal information and requests for certification out of public issues.

### Build your own verifier

You can write your own verifier and report your findings independently. No Lab email is needed for that work. State which build you checked, what you measured and what passed or failed.

For a basic SHA-256 test, use exactly three bytes in hexadecimal, 61 62 63 (ASCII abc without a newline). Your verifier should return this lowercase digest.

    ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad

Appending a newline should produce a different digest. This example tests the hashing step only. For a release, hash the original archive before extraction and compare it with the digest in the authenticated release index. A match alone cannot establish who published the index or how the software behaves.

## Follow the project

- [Releases](https://github.com/Lucid-Studios/Obsidian/releases) will list public builds when available.
- [Issues](https://github.com/Lucid-Studios/Obsidian/issues) are open for general questions and documentation feedback. Keep credentials, personal information, logs and security-sensitive details out of public issues.
- [Project Sanctuary](https://github.com/Lucid-Studios/Project-Sanctuary) is a related Lucid Studios project. Obsidian is designed to stand alone.

Obsidian is an independent Lucid Studios project unrelated to the Obsidian note-taking application.


## Software release policy

Lucid Studios publishes its software under the [MIT License](LICENSE). Separately licensed material retains its own notices. This documentation repository currently distributes no software package.
