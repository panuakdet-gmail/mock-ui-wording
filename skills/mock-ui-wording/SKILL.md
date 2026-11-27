---
name: mock-ui-wording
description: >-
  Wording rules for every text that a user of a program reads: screens, buttons,
  labels, error and status messages, dialogs, mails and notifications the
  program sends, web pages. Load before writing, changing or reviewing such a
  text, in any project. Not for chat answers (that is mock-speak-well), code
  comments, logs or diagnostics read by developers.
---

# UI wording

**The reader** is a person who uses the program. They are not a developer, they have never seen the project, and they read each text once, in the middle of doing something else. Every rule below serves one goal: that reader cannot misread the text and knows what to do next.

A project's own `CLAUDE.md` may add fixed names and phrases. Those win over the examples here.

## The rules

1. **Pronouns.** "it", "they", "this", "that", "its" and "there" stay only when exactly one noun could be meant. Otherwise repeat the noun, even if it appears three times. "The app uploads the file once it is ready" becomes "The app uploads the file once the file is ready".

2. **Name who acts, usually in active voice.** "Your account was closed" becomes "Your administrator closed your account". Passive is fine when the actor is obvious or does not matter to the reader and the passive is shorter: "The file is saved", "Message sent at 14:02".

3. **Message shape.** Say what happened, the real causes, what the person can do, and who to contact. A bare statement is usually not enough. "Not found." is fine when the reader already knows what was searched for and has no next step to take, such as an empty result under their own search box.

4. **Say what happens.** The owner hates the word "nothing", and Claude overuses it badly: "Nothing needs to be typed", "This changes nothing", "Nothing more to do", "Nothing here". Write what does happen ("You can close this page", "No entries to show"), or delete the sentence. "Nothing" is allowed only in the rare case where no positive wording is as clear.

5. **True on every code path.** Find every branch that shows the text and check the text against each one. "Your payment was declined by your bank" is false when the real cause was a lost connection. When the program cannot tell two cases apart, word the text so it is true for both.

6. **One name per thing.** Use the same name in every screen, mail, doc and language. If the heading says "Waiting requests", the sentence under it says "waiting requests", not "requests that wait" or "pending items".

7. **Read each word as the reader will.** For each word, ask what a non-developer outside the project will take it to mean, and choose the word they cannot misread. State the effect on them in place of the mechanism: "This build has no token in the store" becomes "This copy of the app cannot sign in. Install the newest version."

8. **Check a name for a second meaning.** A button named "Enter key…" reads as the Enter key of the keyboard. A setting named "Clear history" could mean browsing history or order history.

9. **Prefer a person or an organization as the subject.** "Your manager has not approved this request yet", not "This request waits for approval". A thing is the subject only when it really acts by itself ("The app restarts by itself") or when the sentence describes it ("The file is saved"). Many things as subjects make the reader work out who is doing what.

10. **Limits state the consequence.** "Free trial until 5 March" becomes "The free trial runs until 5 March. After that date, the app opens files but cannot save them." Say when a number is the limit: "3 of 5 devices; 5 is the limit".

11. **State the reason and the time.** A phrase that points at information and leaves it out gives the reader a question and no answer.
    - "The upload is paused for now" becomes "The upload is paused until this computer is on Wi-Fi."
    - "The code was not entered in time" becomes "The code was not entered within 10 minutes."
    - "If this is a mistake, contact support" becomes "To ask for the account to be opened again, contact support."

12. **Instructions name the control and the action.** "Try again" becomes "Click Check again". Cite a button by its exact label. A list label says what the list holds: "Devices signed in to this account:", not "This account already has:".

13. **Write for the moment the reader is in.** Before writing, ask what the person just did and what they expect to see. A person who pressed Delete in a mail and lands on a page that says "To delete this file, press Delete" cannot tell whether the first press failed. Write "Press Delete once more to confirm." Leave out a sentence that only repeats the button label beside it.

## Around the text

1. **Languages change together.** When a text exists in two languages, change both in the same edit and check rules 1, 6 and 8 in each language separately.
2. **The text must fit where it is shown.** A clearer text that makes a screen overflow is not finished. Keep the old line count, or measure the screen.
3. **Shorten a long name on its second mention** when the short form can mean only that thing: "activation key", then "the key".

## Done when

Every text written or changed has been checked against all 13 rules, one text at a time. For a review of existing texts, report each change as old text, new text and the reason, and list separately any text that stays false on some code path.
