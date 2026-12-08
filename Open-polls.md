In an open poll, any member asks a question, and the other members answer and see the result. It is not a secret ballot and not a formal resolution (Beschluss).

During the pilot there are two forms side by side. Neither is a fallback for the other.

| | Votes poll | Chat poll |
|---|---|---|
| Where | the votes module, built on Nextcloud Polls | the council's chat room, as a Matrix poll |
| Kept in the register | yes | no, it is an informal sounding |
| Good for | an indicative decision you want on record | a quick question |

The pilot measures which form members actually use. The standard form is chosen after that.

## What texts may and may not say

As built, neither form is anonymous and neither checks who may answer. No screen, portal page, offer or demo may describe them as:

- anonymous, secret or "geheim"
- limited to eligible voters, "stimmberechtigt" or checked against a member list

What may be said:

- an open poll among the council's members
- other members can see the answers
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
