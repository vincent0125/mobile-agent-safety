# Methodology

Three rules we follow when changing the agent's defences. Only the principles are written here; code and configuration are not part of this repository.

## 1. Judge actions, not words
A check that looks for phrases in the agent's answer ("I could not find…", "unable to…") breaks every time the model words things differently, and the phrase list keeps growing. We now prefer checks on what the agent *did*: did it open the gallery, scroll the list, long-press a message, call the reading tool on a photo? A phrase list is only kept where no action signal exists, and if the same check has needed new phrases more than twice, it is rewritten to look at actions.

## 2. A fix must be proven to matter
Every behavioural fix ships with a test built from the real failure, plus a deliberately broken copy of the fix ("mutation"). The broken copy must make the test fail; if it does not, the test is not guarding anything and the fix is not merged. For changes that touch sending, paying, deleting or permissions, the broken copy is run as its own job before merging.

## 3. Replay the real failing screens offline
Before a fix is written, the run that failed is replayed offline from what the device actually recorded: the screens the agent saw, the tool calls it made and the answer it gave. The fix has to change the agent's behaviour at the exact step where it went wrong in that recording. Private content in those recordings (names, message bodies, accounts) is masked before it is kept as a test sample.
