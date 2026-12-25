# What customary means

A draft from December 2026. The cases are from the Philippines, because that is where it was written.

## Where customary sits

Customary is a fact about how people in a community act, not a verdict on whether they act well. In the mandate it does one small job: among options that are already lawful and safe for a person, it favours the one the people around them already understand.

The other terms are in [theory.md](theory.md): the mandate sets the ceiling, tolerance and capacity measure what someone can bear, stakes is an input, safe is the final verdict on an action, and lawfulness is a filter. This page tests whether lawfulness can stay one filter in ordinary life.

## A definition you can check

A practice is customary in a community when most people there do it, expect others to do it, and nobody remarks on it. A practice here is one kind of information flow: who sends what, to whom, in what setting.

Write P for the practice, C for the community, and three conditions:

1. **Prevalence:** most members of C who meet the situation do P.
2. **Expectation:** members of C expect one another to do P.
3. **Unremarkability:** doing P draws no comment or sanction in C. Declining P is what gets noticed.

$$
\mathrm{Cust}_C(P) \;\leftrightarrow\; \mathrm{Prev}_C(P) > \tfrac{1}{2} \;\wedge\; \mathrm{Exp}_C(P) \;\wedge\; \neg\,\mathrm{Sanct}_C(P)
$$

The three levels follow from it. A practice is customary when all three hold, emerging when prevalence or expectation is rising but the third is not settled, and unusual when none holds.

Each condition has a question the interview can ask you, and an outside check:

| Condition | Question to the person | Outside check |
| --- | --- | --- |
| Prevalence | Do most people you know do this? | The service or office makes it the default |
| Expectation | Would people be surprised if you did not? | Institutions ask for it as a matter of course |
| Unremarkability | Would anyone comment if you did it? | Nobody is penalised for it in practice |

Two features keep the definition lean. It holds no ought, so it cannot quietly turn into safe or lawful. And it is indexed to a community: the same flow can be customary among your relatives and unusual at your university. The interview should name the community each time.

This follows the line of thought in Lewis on convention and Bicchieri on social norms, and it matches what contextual integrity calls entrenched norms: they carry some weight, but that weight can be outweighed.

## Customary, safe and lawful are three kinds of fact

The three terms answer different questions, so none can stand in for another.

| Term | Kind of claim | Who settles it | Whose interests it weighs |
| --- | --- | --- | --- |
| Customary | Descriptive: what people here do | The community, by its practice | Nobody's in particular |
| Safe | Evaluative: whether this act is acceptable for you | Your mandate, given the stakes | Yours, and those the flow touches |
| Lawful | Institutional: what a rule permits | A legislature, a regulator, or a contract | Whoever the rule was written to protect |

They vary independently. A practice can be customary and unsafe (SMS codes for large transfers), lawful and unusual (refusing to leave an ID at the gate), or customary and against a rule (sharing a streaming login across homes). The cases below show each of these.

In the mandate they act in a fixed order. Lawfulness and safety decide what is permitted, and custom only ranks within that set:

$$
\mathrm{Perm}(a) \;\leftrightarrow\; \mathrm{Lawful}(a) \wedge \mathrm{Safe}_M(a), \qquad a^{*} \in \arg\max_{a \,:\, \mathrm{Perm}(a)} \mathrm{Cust}_C(a)
$$

That is the rule already in the draft: custom never raises the ceiling. The open question is whether Lawful is one filter or several.

## Five everyday Philippine cases

The definition sorts all five cleanly, and in every case custom alone would have given the wrong answer at least once. Whether each is customary is a judgment from what is widely reported; the interview would check it with the person.

| Case | Customary? | Safe? | Lawful? |
| --- | --- | --- | --- |
| 1. Bank and e-wallet codes by SMS | Yes, now receding | Weak for large transfers | Yes |
| 2. Streaming login shared with relatives in other homes | Yes | Low stakes | Breaks the service's terms |
| 3. Leaving or photographing your ID at a gate or desk | Yes | Risky for you | The collector carries the duty |
| 4. Forwarding a screenshot of a private chat | Yes | Depends on who is in it | Unsettled for private chats |
| 5. Lending your e-wallet to a relative | Yes | High stakes for you | Breaks the terms; crime only if proceeds are known criminal |

1. **SMS codes.** Customary for years, and the case shows custom can move by decree. [BSP Circular 1213](https://www.gmanetwork.com/news/money/economy/992561/no-more-sms-email-otps-for-high-risk-financial-transactions-starting-june-25/story/) required larger banks and e-wallets to replace SMS and email codes for high-risk transactions by June 25, 2026. So the practice is customary and lawful but not safe at high stakes, and it is now receding.
2. **Shared streaming logins.** Netflix told Philippine members in May 2023 that [an account is for use by one household](http://about.netflix.com/en/news/update-on-sharing-may-ph). Breaking that is breaking a promise to a company, not a statute. This is the case that most clearly asks whether lawfulness should include contracts.
3. **IDs at the gate.** The [National Privacy Commission warned in August 2023](https://philstar.com/headlines/2023/08/06/2286615/businesses-taking-photos-clients-ids-endangers-data-npc) that staff photographing IDs on personal phones risks breaches, and named condominium associations that hold residents' IDs. The duty to give notice, get consent and dispose of copies sits with the collector. Your compliance is not your violation, so the filter does not block it; stakes and safety decide how much you hand over.
4. **Forwarded screenshots.** The NPC's [January 2024 reminder](https://privacy.gov.ph/?p=45135) says sharing content with personal data needs a lawful basis, and a [law-firm commentary](https://www.respicio.ph/commentaries/data-privacy-violation-for-sharing-private-messages) treats forwarding chats as processing. Whether a private group chat counts is not settled in what I read. Here the deciding dimension is the people affected, not custom or law.
5. **Lending an e-wallet.** [GCash's terms](https://gcash.com/terms-and-conditions) say the wallet "may not be assigned, transferred, or used by any person other than the User", and that any transaction with your MPIN or code is presumed yours. [RA 12010](https://lawphil.net/statutes/repacts/ra2024/ra_12010_2024.html) makes allowing the use of your account a crime only when the proceeds are known to come from crime or scams. Innocent family use breaks the terms, not the statute, but it is the pattern scammers recruit for. Filter and stakes agree, and custom loses.

## When custom and law pull apart

The social cost of keeping a rule that most people break is real, and it is general. It follows from the definition itself, so it is not a sign that something is wrong with the person who keeps it.

**Keeping the rule becomes the remarkable act.** Where a rule is broken without comment, the third condition runs the other way: declining is what gets noticed. A custom protects itself by making its exceptions visible. So even quiet compliance reads to others as a judgment on them, though you meant none.

**People speak in two registers.** Asked seriously, people say "be lawful", because a serious question puts them on the record, and on the record only the rule can be defended. In practice they follow the custom. Both answers are sincere in their own register. The gap between the norms people avow and the norms they practise is old and widely studied.

**The acts do not feel like acts.** Tapping send or pressing a shutter shows no victim and no nearby harm. Moral sense responds most to visible harm to someone close, and these acts offer neither. That is why the people uneasy around a rule-keeper are not being careless; the wrong simply does not register for them.

A Filipino frame helps here. Virgilio Enriquez's Sikolohiyang Pilipino treats pakikisama, going along with the group, as a surface value and kapwa, the shared self, as the core one. A customary violation asks for pakikisama. The distance you feel when you decline is felt as a breach of kapwa. But the two can come apart: you can decline the act and keep the kapwa, by declining for yourself, without reproach, and staying close in other ways.

### What the mandate should say when they pull apart

1. **Lawful has layers.** A statute that protects people (the Data Privacy Act, RA 12010), a contract with a company (terms of service), and a local rule are different things. For anything an AI does on your behalf, all three stay hard filters. For your own acts, only the statute is a hard filter; the mandate records your stance on the other two and the AI advises rather than enforces.
2. **The mandate governs your conduct, not other people's.** The AI does not point out others' customary violations to you, or yours to anyone, unless someone faces real harm.
3. **Decline in an ordinary-looking way.** When you decline a customary practice, the AI offers a lawful option that looks unremarkable: an extra-member slot, a relative's own wallet, showing an ID instead of handing it over.
4. **Give your own reason, not the law's.** "I'm careful with my own accounts" invites no comparison. "That's against the rules" does.
5. **Custom is evidence about stakes and enforcement, never about permission.** This is already folded into capacity in the draft.

Rule 1 in symbols, with s for statute, k for contract and l for a local rule:

$$
\mathrm{Lawful}_{\text{agent}}(a) \leftrightarrow L_s(a) \wedge L_k(a) \wedge L_l(a), \qquad \mathrm{Lawful}_{\text{own}}(a) \leftrightarrow L_s(a) \wedge \mathrm{Stance}_M(a)
$$

## Open questions

- **Name the community every time.** Should the interview fix one community per area of life (family, church, school, online), or ask per practice?
- **Add "receding" as a fourth level** for practices like SMS codes that are customary but being withdrawn.
- **Count others affected before custom.** Case 4 suggests custom should rank only after the people-affected dimension has spoken.
- **Test rules 2 to 4 with real people.** They are about how declining feels, so only a trial run can tell whether they lower the cost.

## Sources

- [GMA News on BSP Circular 1213](https://www.gmanetwork.com/news/money/economy/992561/no-more-sms-email-otps-for-high-risk-financial-transactions-starting-june-25/story/)
- [Netflix, update on sharing (Philippines, May 2023)](http://about.netflix.com/en/news/update-on-sharing-may-ph)
- [Philstar on the NPC's ID-photo warning (August 2023)](https://philstar.com/headlines/2023/08/06/2286615/businesses-taking-photos-clients-ids-endangers-data-npc)
- [NPC reminder on sharing photos and videos (January 2024)](https://privacy.gov.ph/?p=45135)
- [Respicio and Co. on sharing private messages (June 2025)](https://www.respicio.ph/commentaries/data-privacy-violation-for-sharing-private-messages)
- [GCash terms and conditions](https://gcash.com/terms-and-conditions)
- [RA 12010, Anti-Financial Account Scamming Act](https://lawphil.net/statutes/repacts/ra2024/ra_12010_2024.html)
- Lewis, Convention (1969); Bicchieri, The Grammar of Society (2006); Nissenbaum, Privacy in Context (2010); Enriquez, From Colonial to Liberation Psychology (1992). Named from general knowledge, not opened for this page.
