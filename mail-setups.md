# Letting an AI help with your email: eight setups

A catalogue from December 2026, written around Proton's paid plans because that is what was at hand. Most of it carries over to other providers. **None of these was set up and tested here**, and prices and plan limits go out of date: check them first.

Each is written for what it does best. Delegation levels run from 0 (none) to 4 (act and report), as in [theory.md](theory.md).

| Setup | What it does best | How far the AI gets into your main inbox | Your effort |
| --- | --- | --- | --- |
| 1. An assistant's address | A whole desk for the services you hand over, openly named | 0 | one setup, then approvals |
| 2. Full access | The most help on day one, for every account | 4 | one setup |
| 3. Scheduled visits | Deep cleanups with you nearby | 3 to 4, during visits only | about 30 minutes a visit |
| 4. One-time filters | Lasting order with no AI afterwards | 0 after setup | one session |
| 5. The assistant's own account | A full desk with encryption all the way to your machine | 0 | one upgrade and setup |
| 6. Conditional forwarding | Bills and receipts straight from the source | 1, named senders only | minutes |
| 7. One alias per service | Handing over, or taking back, one service at a time | 0 | minutes per service |
| 8. A token for one small vault | Letting a program sign in with a log of every use | none, it is about logins | minutes |

## 1. An assistant's address

Give the assistant an address of its own under your plan, one that says plainly it is an assistant. Services you hand over move to it. Your inbox stays as it is.

- Forward everything that address receives to where the assistant can read it.
- To let it send, make an SMTP token for that address. Proton issues these for addresses on your own domain ([SMTP submission](https://proton.me/support/smtp-submission)).
- **Good:** anyone who writes to it knows an assistant reads it. Password resets for everything else never pass through it. Deleting the token stops sending at once.

## 2. Full access

A mail bridge on an always-on machine you own serves your mail as ordinary IMAP and SMTP, and the assistant reads and writes through it.

- You type the bridge password into that machine yourself. It never goes into a chat.
- **Good:** covers every account at once. A bridge carries mail only, so account and recovery settings stay out of reach.
- **Mind:** your main inbox is a root. Sign-in codes and password resets land there, so its stakes are those of everything it unlocks.

## 3. Scheduled visits, like a gardener

The assistant gets the mailbox for one session, does a checklist you approved while you are nearby, and leaves a note. Then you close the door: bridge off, or browser signed out.

- **Good:** nothing persists between visits, and letting a trusted helper in for a set job is easy to explain to the people you live with.

## 4. One-time filters

In one supervised session the assistant studies a sample of your senders and drafts filters, folders and labels. You read and approve them. Then its access ends, and the filters go on sorting without any AI.

- **Good:** the lowest ongoing stakes of all, and every rule stays readable in your own settings. It makes every other setup lighter. If you try only one, try this one.

## 5. The assistant's own account

One seat of a family plan becomes the assistant's own account, named openly as yours. You forward to it all your mail or only some senders. Proton says mail forwarded between Proton accounts stays end-to-end encrypted ([email forwarding](https://proton.me/support/email-forwarding)).

- **Good:** your own account never enters the bridge. Removing the seat ends everything.
- **Mind:** what the assistant works on still goes to the company that runs the AI, as with every setup here.

## 6. Conditional forwarding

Auto-forwarding can take conditions, so only bills from the senders you name reach the assistant.

- **Good:** it sees exactly those senders and nothing else. Bank codes never match a rule for bills.

## 7. One alias per service

Each service gets its own alias. Where the alias tool can deliver to more than one mailbox, it delivers to you and to the assistant ([adding mailboxes](https://proton.me/support/pass-add-mailbox)).

- **Good:** trust at its finest grain: hand over a shop today, take it back tomorrow, by editing one alias. You see everything the assistant sees. A unique address also shows who leaked it.
- **Check first:** whether your plan allows several mailboxes, and which address a reply goes out from.

## 8. A token for one small vault

Some password managers can issue a token that reaches only the vaults you pick, expires on a date you set, and logs each access ([Pass access tokens](https://proton.me/support/pass-access-tokens)).

- **Good:** "the assistant can log in for me" becomes trust with a receipt.
- **Mind:** a tool may hide the password from the assistant's text by habit, but whoever holds the token can usually read it. Put only low-stakes logins in that vault, and keep the expiry short.

## A combination that grows

1. **Filters first (4).** No cost, and no AI in the loop afterwards.
2. **Then forwarding and aliases (6, 7),** one sender or service at a time.
3. **A visit a few times a year (3)** for what filters can't do.
4. **The assistant's own account (5)** if you want more, and the fee is comfortable.

Each step can be undone on its own.

## Is the interview enough to choose one?

No. The interview finds what someone will accept and could absorb: what *ought* to happen. A setup also depends on what *can* happen: which plan has which feature, which machine is always on. Most people can't be expected to know that, so whoever advises them has to bring the catalogue. An investment adviser works the same way: the risk questionnaire never asks the client which funds exist.

So the adviser's work has five phases:

1. **Interview:** the ten steps.
2. **Discovery:** check the catalogue against the person's plans and devices. Never ask for a password, token or code.
3. **Proposal:** two or three setups and a pick, each written for what it does best.
4. **Setup session:** together, once, one small step at a time, with every password typed by the person's own hand.
5. **Review:** at the mandate's review date, or when a plan or device changes.

And there are **two doors in**. Someone who doesn't know what to ask for starts with the interview. Someone who does picks a setup straight from the catalogue; the adviser then works out which mandate that setup implies, and reads it back for confirmation.
