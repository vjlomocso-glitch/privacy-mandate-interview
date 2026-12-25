# The theory: terms, dimensions and rules

A draft from December 2026. Where a part was still being argued about, it says so.

A ten-step interview produces a **privacy mandate**: a standing statement of what an AI agent may do in each part of someone's life. The agent then gives the most help the mandate allows. The mandate filters first, and convenience is sought only within it.

**Settled in this draft**

- The vocabulary: service map, mandate, tolerance, capacity, stakes, customary, delegation level, effort budget. "Safe" stays only as the verdict on an action.
- Five dimensions of an action (stakes, reversibility, custom, others affected, necessity), with lawfulness (the law itself, a company's terms, local rules) as a filter rather than a weight.
- Custom pulls toward convenience only weakly, and never raises the ceiling.
- In the Philippines the mobile number is the deepest root, so the interview maps services from it outward.

**Still open**

- The exact six to eight scenarios for step 7 of the interview, and a first trial run with a real person.
- How a mandate reaches an agent or a service. Global Privacy Control is prior art for a machine-readable signal, but it expresses only "do not sell or share" ([W3C](https://w3c.github.io/gpc/explainer)).
- Which basic rights belong on the list, and whether the three marked as never waivable are the right ones.
- Whether three levels of stakes are enough, and a drawn version of the service web.

## Terms

The theory needs two names for the person (what they will accept, and what they could absorb), one name for the standing statement the interview produces, and a scale for the help the agent gives. Four working words survive in some form; two change meaning.

| Working word | Problem found | Proposed term | Reason |
| --- | --- | --- | --- |
| Profile | Covers two different things: a description (what someone uses) and a norm (what an agent may do) | **Service map** for the description; **mandate** for the norm | A description can be true or false; a mandate can only be kept or broken. Keeping them apart stops the agent from reading permission off habit. |
| Appetite | Suggests a desire for exposure. In investing, appetite also blurs two things that profilers separate: willingness to bear risk and ability to bear it ([CFA Institute](https://rpc.cfainstitute.org/research/foundation/2017/new-vistas-in-risk-profiling)) | **Tolerance** (willingness) and **capacity** (ability to absorb harm) | The CFA review calls capacity "overwhelmingly more important" than tolerance for most investors. The same holds here: a single-income household with dependents can absorb less, whatever its willingness. |
| Safe | Names a verdict, not an input. It also folds together how bad a harm is and whether it can be undone | **Stakes** (low, moderate, grave) as the input, with reversibility kept apart; "safe" kept only as the verdict on an action inside the mandate | A verdict cannot be one of its own premises. The two come apart: a permission can be undone, shared training data cannot. |
| Typical | Ambiguous between how often something happens and what people expect to happen | **Customary**, defined as fitting the settled norms for that kind of flow in that setting; levels customary, emerging, unusual | Contextual integrity judges a flow by the norms of its context, not by secrecy ([Nissenbaum, Privacy in Context](https://en.wikipedia.org/wiki/Contextual_integrity)). "Emerging" replaces "becoming typical": the norms are not settled yet. |
| Mandate | None found | Keep | It names a grant of authority with limits, as an investment mandate does. The agent is the party bound by it. |
| Ideal | None found | Keep, with **delegation level** as its measure | An ideal is aimed at and never fully reached. The agent seeks the most delegation the mandate allows. |
| Chosen trust | None found | Keep | It names the stance behind a mandate: trust is given recipient by recipient, not refused across the board. |

The structure is lexical: the mandate filters first, and convenience is maximised only among what passes. Let A be the possible ways to help, M the subset the mandate permits, and D the delegation level of an action. The agent's choice is:

$$
a^{*} = \operatorname*{arg\,max}_{a \in M} D(a)
$$

The delegation scale runs from 0 to 4: 0 none, 1 read only, 2 prepare or draft, 3 act after approval each time, 4 act and report under a standing rule.

## Dimensions

Stakes and custom are not exhaustive. Five dimensions of an action, one boundary and two facts about the person are enough; each earns its place only if two actions alike on every other dimension can still deserve different recommendations because of it.

**Dimensions of an action**

| Dimension | Question it asks | Why it is independent | Example |
| --- | --- | --- | --- |
| Stakes | How bad is it if this flow goes wrong? | The base measure | An AI reading bill due dates (low) vs typing a card number (grave) |
| Reversibility | Can the flow be undone or stopped later? | Two flows of equal stakes differ if one can be revoked | Turning off an app permission vs chats already used for training |
| Custom | Does the flow fit the settled norms for that setting? | Equal-stakes flows differ in whether others expect them | Sending a bill photo to a spouse vs to an unknown chatbot |
| Others affected | Whose information rides along, and did they agree? | A flow can be harmless to you and still carry someone else's sensitive data | A family group chat summarised by an AI |
| Necessity | Is the flow a condition for something the person needs? | A required flow changes the question from whether to how little | SIM registration; a school that requires Facebook |

**The boundary: lawfulness.** Law is not weighed against convenience; it removes options before anything is weighed. Under the Data Privacy Act, processing of sensitive personal information (which includes health and government-issued identifiers) is prohibited except in listed cases, the first being consent "specific to the purpose prior to the processing" ([RA 10173, Secs. 3(l) and 13](https://www.privacy.gov.ph/data-privacy-act/)). PhilSys data may not be disclosed or used without the same kind of purpose-specific consent, with penalties of 6 to 10 years' imprisonment ([RA 11055, Secs. 17 and 19](https://lawphil.net/statutes/repacts/ra2018/ra_11055_2018.html)).

**Three layers of lawfulness.** Lawfulness is three different things: the law itself (such as RA 10173 and RA 12010), a company's terms, and local rules. For anything an AI does on the person's behalf, all three are hard limits. For the person's own acts, only the law itself is a hard limit; the mandate records their stance on a company's terms and on local rules, and the AI advises rather than enforces. The reasons and five worked cases are in [customary.md](customary.md).

**Permissiveness of authorities** is not a dimension of the action. Weak enforcement does not make a flow more acceptable; it means less recourse when a flow goes wrong. It belongs to the person's capacity, and it pulls toward caution.

**Effort of the step (open).** An open door has too often been taken as a yes, ever since a click, and then a tap carried with us everywhere, could open doors where more and more is at stake. Effort once gave people time to ask whether they should; an assistant can remove even the tap. So the low effort of a step is not a dimension of the flow itself but a reason to check it: when a step is high in stakes and takes almost no effort, a pause has to be put there on purpose. This differs from the effort budget below, which is the person's time for setup and upkeep; this effort is in taking one step. It weighs most where the step can't be undone.

**Facts about the person**

- **Tolerance:** what they are willing to let flow, measured with short scenarios.
- **Capacity:** what harm they could absorb: income, dependents, backup accounts, access to recourse.
- **Effort budget:** how much work they will put in to get the help, in two parts: a setup budget (time given once, such as one supervised session) and an upkeep budget (time given regularly). A heavy setup that never has to be repeated can buy convenience that no light setup reaches.

Two candidates were folded in rather than added. Recourse (complaints to the NPC, the right to erasure under Sec. 16(e)) is part of reversibility and capacity. Who performs the action (the AI reads, drafts or acts) is the delegation level itself, on the ideal's side, not a privacy dimension.

## Pull directions

Custom pulls toward convenience, but only weakly and only where stakes are low or the flow can be undone. Every other dimension pulls toward caution or acts as a filter.

| Dimension | Pulls toward | Strength | Limit |
| --- | --- | --- | --- |
| High stakes | Caution | Strong | None; it sets the ceiling |
| Irreversible | Caution: approval each time, or wait | Strong | A reversible trial is often the better first step |
| Customary | Convenience | Weak | Never raises the ceiling set by stakes and the person |
| Emerging | Neither | None | Norms are unsettled, so custom gives no guidance; decide on stakes alone |
| Others affected | Caution, and their consent | Filter | Their mandate governs their data, not yours |
| Necessary | Accept the required flow, minimise everything beyond it | Strong for minimising | Necessity covers the required flow only, never extras attached to it |
| Unlawful | Removed | Filter | Not weighed at all |
| High tolerance | Convenience | Moderate | Capped by capacity |
| Low capacity, weak recourse | Caution | Strong | None |

**Why custom pulls toward convenience.** Two reasons hold. First, a customary flow often carries data that already reaches the same kind of recipient, so refusing it buys less added privacy than it would for data that never left, though how much less isn't known, at real cost. Second, a customary flow is one other people understand, so it causes less surprise and less social friction.

**Why the pull stays weak.** Custom is a fact about what people do, and it cannot by itself show what anyone ought to do. Sending a photo of an ID to an online seller is common, yet the stakes stay grave because the copy cannot be recalled. So custom breaks ties among permitted options and sets defaults; it never makes an option permitted.

Most everyday uses of AI are still emerging, which is exactly the zone where custom says least.

## The web of services

In the Philippines the mobile number is the deepest root: the law ties it to a legal identity, and most other services use it to verify or recover an account. The interview maps the web from the roots outward, because the stakes of a root include the stakes of everything it unlocks.

| Layer | Services | What ties them to the layer below | Why it matters |
| --- | --- | --- | --- |
| 0. Legal identity | PhilID or PhilSys Number, passport, driver's license, UMID, other government IDs | Issued by the state | PhilID or PSN is "sufficient proof" of identity, subject to authentication ([RA 11055, Sec. 12](https://lawphil.net/statutes/repacts/ra2018/ra_11055_2018.html)) |
| 1. Mobile number | Globe, Smart, DITO and other SIMs | Registration with a government ID before activation ([RA 11934, Secs. 4 and 5](https://lawyerly.ph/laws/l17692)) | SMS codes recover most accounts; registration data is kept 10 years after deactivation (Secs. 6 and 10) |
| 2. Primary email and platform account | Gmail or Google account, Apple ID, Outlook, Proton | Usually recovered by the mobile number | Holds password resets, backups, the phone's app store and often a password manager |
| 3. Money | Banks, GCash, Maya, other e-wallets | Sign-up usually asks for the mobile number, a government ID and a selfie (observed practice, not checked against BSP rules here) | Direct loss of money; often linked to each other |
| 4. Required platforms | Facebook and Messenger, Viber, school systems, government portals (SSS, PhilHealth, Pag-IBIG, BIR, eGov) | Email and mobile number | Often a condition of school, work or benefits, so necessity applies |
| 5. Everything else | Shopee, Lazada, Grab, job sites, AI assistants | Email, mobile number, and often a wallet | Lower stakes one by one, but they collect the most behavioural data |

Two derived rules follow. A root's stakes are at least as high as the highest stakes downstream of it. And a single number or email that recovers many accounts is a single point of failure, so the interview asks what would recover the root itself if it were lost.

## Basic rights

**Where this comes from (open).** Some things about a person should be respected in virtue of being human, before they have said anything, unless they learn enough to waive them. So basic rights come first, then the credo (what the person holds to be true), then the mandate.

**Why they are needed.** When someone has few settled views, almost nothing an AI does can conflict with them. The lack of conflict then shows how little has been said, not how safe the act is. The AI's own view can also fill the gap and later feel like the person's.

Let Γ be everything that binds the agent, Γ₀ the basic rights, P what the person has said, W the rights they have waived, and C the rights nobody can waive:

$$
\Gamma = (\Gamma_0 \setminus W) \cup P, \qquad C \subseteq \Gamma_0, \qquad W \subseteq \Gamma_0 \setminus C
$$

Because C always has members, Γ is never empty, even when the person has said nothing yet.

**When a question is skipped.** Skipping grants nothing. In that domain the agent stays at delegation level 0 until the person asks for a specific step.

**Who can waive.** Only the person, and only once they understand what the waiver allows. An AI that knows someone well has evidence about them, not a waiver from them.

**Three rights nobody can waive (proposed):**

- **The truth about the adviser:** the person always knows that it is an AI.
- **Changing their mind:** any waiver can be taken back.
- **Other people's rights:** these are not the person's to give up, or the AI's to assume.

Rules 1 and 2 below (lawfulness, others' data) already work like rights, because they hold whatever the person answers.

## Sharing across platforms

**Four principles (open).** Each holds as long as doubt is reasonable.

1. I won't assume that what I shared on one platform hasn't reached the others.
2. I won't assume that it has reached the others.
3. I count something safe to share on one platform only if I also count it safe to share on the others.
4. The safest things to share with one are the ones I've already shared with the others.

"The others" means platforms of the same kind where you can make an account and log in, because what they are about is control. Either platform can stand in either place, as with Facebook and X.

**Comments on them (from the AI that helped, not settled)**

- **1 and 2 together** are suspended judgment: 1 guards against too much trust, 2 against "it's out already, so why hold back".
- **3 makes groups.** Because the places can be swapped, platforms of one kind form a group: safe on one, safe on the others. Chosen trust then picks groups rather than single platforms, so a doctor's platform stays in a group of its own, apart from social media.
- **A group needs more than the same control.** Who can see it counts too: a friends-only post and a public post are different flows even where you can log in to both.
- **Where the data goes by itself** (data brokers, ad partners, a breach) is a separate matter from where you can log in, and harder to watch.
- **4 and 2 are compatible.** 2 is about what you assume; 4 only compares. Knowing the data is already out somewhere tells you there is less left to add than with data that never left, without assuming it has reached any given place. 2 still limits 4: you can say "less", not "little left". Less added risk is still not the same as safe, and an old overshare shouldn't turn into permission.

**Fit with contextual integrity.** It holds if a group is read as one context: platforms whose flows share the same kind of recipient, audience and terms of sharing, which are the parameters contextual integrity judges a flow by ([Nissenbaum, Privacy in Context](https://en.wikipedia.org/wiki/Contextual_integrity)). On that reading, principle 3 applies within a group, and a flow that is fine in one group gives no licence in another.

## From mandate to recommendation

The rules apply in order: filters first, then the ceiling, then the most delegation under it. Each domain (mail, calendar, money, messages in their name, forms and government, health, location, training data) gets its own delegation level.

1. **Lawfulness.** Remove any option the law forbids. Sensitive personal information and PhilSys data need purpose-specific consent before processing. For acts an AI takes for the person, a company's terms and local rules are hard limits too; for their own acts, only the law is, and the mandate records their stance on the other two.
2. **Others' data.** Where another person's sensitive information rides along, their consent governs. Without it, cap the domain at level 2 (prepare or draft).
3. **Ceiling.** An action is permitted only if its stakes are at or below the person's threshold, and the threshold is the lower of tolerance and capacity.
4. **Irreversibility.** For a flow that cannot be undone, lower the threshold by one step and cap delegation at level 3 (approval each time). Where a step is high in stakes and takes no effort to take, add a deliberate pause before it, such as an approval or a short wait, even inside a higher delegation level (open).
5. **Roots.** Give a root (mobile number codes, primary email, PhilID) the stakes of the highest thing it unlocks. Acting on a root (level 3 or 4) needs an explicit line in the mandate.
6. **Necessity.** For a required flow, recommend the minimal compliant version and isolation (a separate alias or account) rather than refusal.
7. **Custom.** Among permitted options, prefer the customary one. Custom never raises the ceiling.
8. **Delegation.** Choose the highest delegation level that survives rules 1 to 7. Where the setup it needs exceeds the person's effort budget, offer the closest setup that fits, and name what one larger setup session would unlock.
9. **Review.** Re-run steps 7 to 10 of [the interview](interview.md) at the review date or after a major life change.

On a three-step scale (1 low, 2 moderate, 3 grave), with T for tolerance and K for capacity, rules 3 and 4 give the threshold for an action a:

$$
\theta(a) = \begin{cases} \min(T, K) & \text{if } a \text{ is reversible} \\ \min(T, K) - 1 & \text{otherwise} \end{cases} \qquad a \in M \iff L(a) \wedge O(a) \wedge s(a) \le \theta(a)
$$

Here L(a) says the action is lawful under the layers that apply to it (rule 1), O(a) says everyone else affected has agreed, and s(a) is its stakes.

**Sample output for an invented person** (tolerance moderate, capacity low because of one income and two children):

| Domain | Delegation level | Reason |
| --- | --- | --- |
| Calendar | 4: act and report | Low stakes, reversible |
| Email | 2: read and draft | Primary email is a root |
| Bills from GCash | 3: pay after approval each time | Moderate stakes, money cannot be recalled |
| Family group chat | 1: read only | Others' data, no consent asked yet |
| Forms needing PhilSys number | 2: fill all but the number | Grave stakes, purpose-specific consent required |

## Sources

- [Data Privacy Act of 2012, RA 10173](https://www.privacy.gov.ph/data-privacy-act/), National Privacy Commission
- [Philippine Identification System Act, RA 11055](https://lawphil.net/statutes/repacts/ra2018/ra_11055_2018.html), Lawphil
- [SIM Registration Act, RA 11934](https://lawyerly.ph/laws/l17692), Lawyerly
- [New Vistas in Risk Profiling](https://rpc.cfainstitute.org/research/foundation/2017/new-vistas-in-risk-profiling), CFA Institute Research Foundation, 2017
- [Contextual integrity](https://en.wikipedia.org/wiki/Contextual_integrity), summary of Helen Nissenbaum's Privacy in Context (2010)
- [Global Privacy Control explainer](https://w3c.github.io/gpc/explainer), W3C

* [Autonomy in Moral and Political Philosophy](https://plato.stanford.edu/archives/sum2026/entries/autonomy-moral/), John Christman, Stanford Encyclopedia of Philosophy

The legal points come from reading the statutes' text. They are not legal advice.
