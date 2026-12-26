In an open poll, any member asks a question, and the other members answer. They see the result while the poll runs or, if its creator chose so, after its end. It is not a secret ballot and not a formal resolution (Beschluss).

During the pilot there are two forms side by side. Neither is a fallback for the other.

| | Votes poll | Chat poll |
|---|---|---|
| Where | the votes module, built on Nextcloud Polls | the council's chat room, as a Matrix poll |
| Kept in the register | yes | no, it is an informal sounding |
| Good for | an indicative decision you want on record | a quick question |

The pilot measures which form members actually use. The standard form is chosen after that.

## The chat poll

- One question with 2 to 20 answers, one or several choices. A vote can be changed or withdrawn until the end.
- The result shows counts only. The creator can choose that it also names who voted for what; the poll says so before anybody votes.
- The creator can set an end date, a day and time at most a year ahead. The poll then closes by itself, also when nobody is online, and the date cannot be changed afterwards. The server's clock decides, and votes after the date are not counted. Other chat apps do not know the date and may still take votes, which Gremion does not count.
- The creator can keep the result hidden until the end. When a room is archived, a hidden result of a poll that has not ended is shown. If the room is restored, it is hidden again, unless the end date has passed: then the poll stays ended.
- In Gremion only the creator ends a poll by hand, also before its end date. A new poll counts as unread, a vote does not.
- The chat server knows each vote with its sender, also when the page shows counts only. What is stored is in [compliance.md](https://github.com/Hello-N00del/gremion/blob/main/docs/compliance.md), section 1.3.

A new poll, like a chat message, that is sent again after a lost answer appears once in the room. The limits of this and how the poll is built: [messaging module](https://github.com/Hello-N00del/gremion/blob/main/modules/messaging/README.md).

### A date poll that enters the meeting

In the room of a committee or sub-committee, a member of it can choose "Termin in den Kalender eintragen" (enter a date into the calendar) instead of a plain poll, when the calendar is switched on. Guests cannot.

- The creator gives 2 to 20 dates, a title, a length and, if wanted, a place. Such a poll needs an end, at least two minutes before the first date. Several answers and visible names are on in advance.
- Before sending, the dialog says in which committee's calendar the date will be entered, who can read it, and that nobody confirms it again.
- After the end, the date with the most votes is entered, of tied dates the earlier one. It takes at least two voters, and the creator must still be a member of the committee.
- A line on the card in the room says what will happen, what happened or why nothing was entered. That line names no person; who voted for what is shown on the card when the poll shows names. Where the meeting may already be in the calendar, it asks to look.
- Dates in the room are German time.

## What texts may and may not say

As built, neither form is anonymous and neither checks who may answer. No screen, portal page, offer or demo may describe them as:

- anonymous, secret or "geheim"
- limited to eligible voters, "stimmberechtigt" or checked against a member list

What may be said:

- an open poll among the council's members
- in a votes poll other members can see the answers; in a chat poll only when its creator chose names
- an indicative decision, not a Beschluss
- the votes poll is recorded in the register, the chat poll is not

The rules for elections and secret ballots are in [Elections scope](https://github.com/Hello-N00del/gremion/blob/main/docs/compliance/elections-scope.md) and apply here too.

## How use is measured

Measuring starts when a council begins using Gremion for its own business. Polls from setup, rehearsal or operator tests do not count, and nothing is estimated for the time before.

For each form and period, for one body or the whole council, two numbers are counted: polls opened and answers recorded. No question, option, answer or person is stored.

- **Votes polls** are counted from the register.
- **Chat polls** are counted by the chat server where it can. In encrypted rooms the server cannot read polls, so the operator counts them by hand. Each record says which of the two it was.

The counts are kept until the standard form is decided, plus a grace period.

**Not built yet:** the table for chat poll counts and the code that fills it. Until then the operator's count is used, in the format of the [record schema](https://github.com/Hello-N00del/gremion/blob/main/docs/pilot/poll-usage/record.schema.json) ([example](https://github.com/Hello-N00del/gremion/blob/main/docs/pilot/poll-usage/record.example.json)).
