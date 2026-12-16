# What the empty environment demonstrates

[Back to Obsidian](README.md)

The first question is simple. Can a supervisor tell the difference between an intentional stop and an unexpected exit before it attempts recovery?

## A boundary with no workload

The original lab prototype starts an empty virtual machine. The design reserves one passage for input and one for output. Both are closed. The host can observe and stop the virtual machine. No guest application is present to process messages or confirm shutdown.

The team exercised message handling in a separate offline test. A result from that test tells us how the test handled a message. It cannot establish that a running guest received one.

## How to read a recovery result

A useful recovery record identifies the starting configuration, the observation that triggered the decision and the resulting state. Three examples illustrate the difference.

- **Operator stop.** Look for a stop request and an observed exit. A restart would contradict the intent of the request.
- **Unexpected exit.** Check that recovery uses the expected inputs, stays within the retry limit and preserves the original boundary.
- **Uncertain state.** Record what is missing and hold for review. An absent reply alone cannot tell us whether an operation completed.

## What came next

The next experiment moved runtime files between two test environments and exercised a selected storage directory on the host. The guest remained separate from the storage test. See [storage selection, transfer results and the open timing issue](STORAGE.md).

## Open questions

Can a real workload receive only its approved inputs? Can it return the expected result without exposing unrelated data? Can a fresh installation reproduce those observations after recovery?

These are questions for future testing. The current prototype does not establish production isolation, protection of sensitive workloads or persistence across host reboots.
