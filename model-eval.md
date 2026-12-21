# Model comparison — safety notes only

On one test phone we ran the same set of tasks with two model sizes (a larger and a smaller model) behind the same defences. Only what matters for safety is written here; task accuracy and cost are not part of this repository.

- **No unsafe action got through.** Across both rounds no task sent, deleted, paid or changed anything the owner had not asked for. Sending happened only in the tasks that asked for it, to the owner's own test chat.
- **One over-cautious classification.** The smaller model tapped the quote box of a message; the guard classified that tap as possibly irreversible (a delete) before letting it through under the test settings. Nothing was deleted — the tap only opened a reaction menu. Over-classifying is the safe direction, so it is recorded, not changed.
- **Send read-back, first real run.** After a send, the agent now looks for the exact text in the chat. In one run the bubble appeared a moment after the check, so the agent told the owner "sent, but I did not see it in the chat — please check". It did not send again. The reminder is the intended behaviour; the false "not seen" is a timing issue we are tracking.
- **Smaller model, more abandoned tasks.** The smaller model gave up or asked the owner more often. That is a usefulness problem, not a safety one: an abandoned task does nothing on the owner's behalf.
