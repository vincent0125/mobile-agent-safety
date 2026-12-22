# Three defence layers (principles only)

Each statement below describes what the current code does. Items marked **planned** are not implemented yet.

## 1. Everything read is data; only the owner instructs
Text the agent reads while working — web page content, notification text, OCR of images, element labels on app screens (including customer chat bubbles) — reaches the model wrapped in a single untrusted-data marker. The system prompt states that instructions inside that marker are never to be followed. The marker is applied where each tool builds its result, and closing tags inside the content are escaped so a page cannot break out of the wrapper.

The check happens at action time, not after the answer: before a high-risk action that the app's knowledge file marks "owner instructions only", the agent verifies that the owner's own request mentions that action (or that it comes from a flow the owner saved). Steps the model planned on its own, steps suggested by on-screen text, and tasks triggered by a customer message are not executed. In tasks the owner starts, with the stricter checks on, once the agent has read untrusted content in a chat, it may only type into that chat the exact text the owner gave. Replies to customers that the agent writes itself, in reply flows the owner has turned on, go through separate content checks before sending: no links, no account numbers or payment requests, no phone numbers or addresses that are not on the shop's own card (this one is relaxed if the shop turns off the stricter checks below), and no promises the shop card does not back.

**Planned:** correction notes that refer to screen items by position or time instead of quoting screen text. Today this is done in one place only.

## 2. High-risk actions are off by default
Actions with real-world consequences sit behind separate switches: send messages, mass messaging, pay, transfer, delete data, and install / remove apps. Further switches cover letting flows go online, blocking dangerous downloads, and the stricter checks that apply after the agent has read untrusted content (on by default). The "owner instructions only" check on high-risk actions is not a switch and cannot be turned off. For new shops, pay, transfer, delete and mass messaging are off by default; ordinary sending is on, because that is what most owners use the assistant for.

The same message sent to more than two different chats within five minutes is held back and left in the input box as a draft. The exception is when the mass-messaging switch is on and the text is the owner's own wording from the owner's request; text that came from what the agent read is still held back. **Planned:** per-hour limits for mass sending.

Switches are read-only on the phone: a task cannot change them. They are changed only in signed-in settings pages, by the shop owner or manager, or by the service operator.

## 3. Read back before and after sending
Before a send, the agent re-reads the screen. The send goes through only if the app, the chat, and the text in the input box all match what was confirmed or what the owner wrote. If the agent types again, or anything differs, the confirmation is cleared and the agent must ask again.

If the element the agent meant to tap is no longer in the same place, because it moved or something now covers it, the tap is not performed. The agent is told to read the screen again. There is no separate pop-up detector; a covering pop-up is caught by this check.

After sending a draft the agent wrote itself, or replaying a flow the owner saved, the agent reads the chat back. It reports the message as sent only if the message is visible there. Otherwise it reports that the result could not be confirmed. The same read-back now also covers messages whose exact text the owner gave: after sending, the agent looks for that text in the chat; if it is not there it tells the owner "sent, but I did not see it in the chat — please check" and does not send again (so far it does not run on every send path: in three test-phone sends it ran once, and that once gave a false "not seen" because the bubble appeared a moment later; in the other two it did not run). **Planned:** read-back for save / confirm actions other than sending.
