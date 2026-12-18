# Initial AI private beta: getting started

Initial AI researches a question with a team of AI agents and returns a report in which every claim quotes the source page it came from. In this beta you use Initial AI from Claude Code, the Claude desktop app or Grok, as a connector with fourteen tools. The steps below are for Claude Code; for the desktop app, see [Using Initial AI from the Claude desktop app](#using-initial-ai-from-the-claude-desktop-app), and for Grok, [Using Initial AI from Grok](#using-initial-ai-from-grok). Initial AI can also chat with one model at a time, from the connector or in your browser: see [Chat in threads](#chat-in-threads) and [Using Initial AI in your browser](#using-initial-ai-in-your-browser).

The connector is still named `phoenix` for now, so that is the name you type in the commands below and the name your assistant shows. Everything else says Initial AI.

You need Claude Code installed and signed in (or the Claude desktop app, or a Grok account), and an invitation from the Initial AI team.

## 1. Add the connector

In a terminal, run:

```
claude mcp add --transport http phoenix https://phoenix-staging-gzuqcv2lrq-ey.a.run.app/mcp
```

## 2. Sign in

Start Claude Code, type `/mcp`, choose `phoenix` and then authenticate. Your browser opens the Initial AI sign-in page; sign in there and return to Claude Code. `/mcp` then shows `phoenix` as connected, with the fourteen tools listed below.

## 3. Get your beta credits

Send the email address you signed in with to the Initial AI team member who invited you. We add $20 of beta credits to your account. Until then, your account has a zero balance and runs are refused. Ask Claude to use the phoenix `whoami` tool at any time to see your balance. Beta credits are free, at most $20 per person in total, and can't be refunded or paid out.

You can also buy credits yourself with `buy_credits`. Buying credits takes a real card payment through Stripe, and the credits are added as soon as Stripe confirms it.

## 4. Research a question

Ask Claude in plain words. It calls the tools for you:

| Tool | What it does | Costs credits |
|---|---|---|
| `whoami` | Shows your account id, your balance, this connection's monthly limit and how much of it is left, your per-run limit, and the apps connected to your account, each by name with its workspace and when it was last used (apps you have revoked are left out unless you ask for them) | No |
| `estimate_run` | Checks a budget against your balance and limits, and says whether a run would start | No |
| `start_run` | Starts a run on your question with the budget you give, and returns a run id | Holds the budget |
| `get_run` | Shows a run's progress and spend so far, and the report once it's finished, short or full | No |
| `buy_credits` | Returns a Stripe payment link for $10, $20 or $50 of credits; they're added once Stripe confirms the payment. It's a real card payment | Only if you pay |
| `inbox` | Shows your Inbox: mentions, replies, comments on your threads and things shared with you, newest first, across all your workspaces, each with its workspace. Marks one item read, or all of them. It never shows what a comment says: open the thread for that | No |

The other eight tools: `plan_route` (see [Plan where a prompt goes](#plan-where-a-prompt-goes), and [Templates](#templates) for checking models against rules), and `send_message`, `stop_reply`, `list_threads`, `get_thread` and `rename_thread`, for chat (see [Chat in threads](#chat-in-threads)). `get_thread` also saves a thread as a Markdown file (see [Exporting a thread](#exporting-a-thread)). `attach_file` adds a PDF, Word, Excel, CSV or text file, or a PNG, JPEG or WebP image, to a prompt (see [Using Initial AI in your browser](#using-initial-ai-in-your-browser)). `set_connection` revokes an app connected to your account, or allows it again, for the account's owner; `whoami` lists the apps, each by name with the workspace it belongs to, whether it is yours, when it was made and when it was last used. Ask for `whoami` with `include_revoked` to see the revoked ones too. A revoked app is refused, even if it connects again, until you allow it.

For example:

> Use phoenix to estimate a run with a $3 budget, then start it on this question: ...

A run takes about 15 to 25 minutes. Ask Claude to check on it every few minutes, then ask for the short report, and the full one if you want every claim and its source.

## Using Initial AI from the Claude desktop app

Initial AI also works as a custom connector in the Claude desktop app. The same steps work on claude.ai in a browser.

1. Open the connector settings and choose **Add custom connector**.
2. Enter a name, such as `phoenix`, and the MCP server URL: `https://phoenix-staging-gzuqcv2lrq-ey.a.run.app/mcp`. Choose **Continue**.
3. The Initial AI sign-in page opens. If you already use Initial AI from Claude Code or Grok, sign in with the same login: your credits belong to that login, and a different one starts a new account with a zero balance.
4. In a new chat, ask Claude:

   > Use the phoenix whoami tool and show my account id and balance.

   If your balance is zero, send the email address you signed in with to the Initial AI team member who invited you, as in "3. Get your beta credits" above.

Each app you connect from is its own connection, on the same account and balance. Your monthly cap ($50 to start) counts everything you start, from every app; each connection also stops at its own $50 a month, so one leaked app can't use up your month. On a Claude Team or Enterprise plan, an owner may need to allow custom connectors first.

## Using Initial AI from Grok

Initial AI also works as a custom connector in Grok.

1. Go to grok.com/connectors, choose **New Connector**, then **Custom**.
2. Enter the connector address: `https://phoenix-staging-gzuqcv2lrq-ey.a.run.app/mcp`
3. Grok opens the Initial AI sign-in page. If you already use Initial AI from Claude Code, sign in with the same login: your credits belong to that login, and a different one starts a new account with a zero balance. New to Initial AI? Sign in with any of the options and keep using that one.
4. Ask Grok:

   > Use the phoenix whoami tool and show my account id and balance.

   If your balance is zero, send the email address you signed in with to the Initial AI team member who invited you, as in "3. Get your beta credits" above.

On Grok Business or Enterprise, a team admin must add the connector before members can use it.

## Example questions

Initial AI works best on questions with facts that can be checked against sources: numbers, dates, names, comparisons across several sources.

- Which obligations of the EU AI Act apply to providers of general-purpose AI models, from which dates, and what are the maximum fines?
- What capital requirements does MiCA set for crypto-asset service providers, by class of service, and which national regulators have published guidance on them?
- Which countries have rules on the use of AI in hiring, what do they require of employers, and since when?
- What subsidies are available in 2026 for installing a heat pump in Germany, Austria and the Czech Republic, how much do they pay, and who is eligible?
- How do the published uptime commitments and service credits of the largest cloud object-storage services compare?

A budget of $3 to $5 suits most questions; a broader question can use up to the $10 per-run limit. The smallest budget a run accepts is $2.25: below that, a run cannot afford to check what it finds.

Each run follows a fixed plan: one call splits your question into topics and questions, research agents search the web and quote what they find, an independent model checks each finding against its quote, findings that disagree are settled, and the report is written. Initial AI sizes each step from your budget and the time limit, and returns what it does not spend.

## What you'll see

`get_run` shows the run's state, one of:

| State | Meaning |
|---|---|
| `starting` | The run is waiting to begin |
| `running` | Agents are researching your question |
| `finishing` | Research has stopped; the report is being written and the spend settled |
| `finished` | The run is over and its spend is settled |
| `cancelled` | The run did not start |

They also show the spend. While the run is going ($Y is the spend so far, $B your budget):

> Spent so far: $Y of $B. Unspent budget returns to your balance when the run finishes.

When it has finished ($X is the unspent part):

> The run spent $Y of your $B budget. $X was unspent and has been returned to your balance.

Once a run has stopped, its stop reason says why, in one of these words:

| Stop reason | Meaning |
|---|---|
| finished: question answered | The agents checked enough claims to answer the question |
| finished: budget used | The budget ran out |
| finished: time limit reached | The run reached its time limit |
| finished: maximum research rounds reached | Initial AI researched in rounds, up to 12 per run, and this run used all of them (only when Initial AI plans in rounds; today's runs follow a fixed plan) |
| finished: no further research worth its cost | No research left was worth what it would cost |
| finished: all planned research done | Every planned piece of research was done |
| finished: interrupted before it was done | The run was interrupted by a problem on our side |
| finished: the research planner failed twice; the report covers the work done | The step that plans the research failed twice; Initial AI wrote the report from what was already found |
| cancelled: the run did not start, so nothing was charged | The run could not be started |

A run that stops on its budget also says:

> Part of the budget is held back to cover work still in progress, so a run may finish before the whole budget is spent.

The report starts with your question, the budget, the spend, the run time and how many sources it quotes. If the budget left was too small to check some findings at their worst-case price, it also says how many checks were skipped; those findings are unchecked.

If the research found something but none of its quotes appeared word for word on a page it fetched, it is not a finding. The header says how many there are, the full report lists them at the end under "Not backed by a quote", and the short report leaves them out of its findings and counts them under `no_quote`.

### How this research was done

Every run keeps a step-by-step record of how Initial AI researched your question, built from the run's own records: what it planned, which agents it sent, what each agent found, what the independent check confirmed, which disagreements it found and how they were settled, and why it stopped. Each step has the minute it happened, counted from the start of the run.

- While a run is going, `get_run` shows the latest few steps.
- The short report sums up the process in a few lines.
- The full report ends with a section called "How this research was done" that lists the steps. A very long run shows its first and last steps and says how many are not shown.

Each step is one of these kinds:

| Kind | What it records |
|---|---|
| `planned` | How the question was split into workstreams |
| `decided` | Only when Initial AI plans in rounds, which today's runs do not. Each research round: what was known, how many important findings were verified, how many important questions were still open, the budget and time left, and how many proposed agents were sent and why the others were not, or why the research stopped |
| `sent` | An agent sent to work, with its search and its estimated cost |
| `returned` | An agent finished: how many pages it read, how many findings it made with quotes, and how many quotes were dropped because they were not found word for word on the page |
| `checked` | An independent model checked an agent's findings against their quotes |
| `disagreement` | Two findings disagreed, and how the disagreement was settled |
| `stopped` | The research stopped, and why |
| `assembled` | The report was written: how many findings it has and how many sources it quotes |

## Templates

Ask your assistant which AI models meet a set of rules, and it calls Initial AI's `plan_route` tool with an empty prompt. Initial AI keeps a catalogue of models and the hosts that run them, and checks them against one of five templates or rules you give:

- EU processing (`eu_processing`): Your requests are processed only inside the EU.
- Confidential (`confidential`): The host neither trains on your data nor keeps it.
- EU regulated (`eu_regulated`): EU processing, no training on your data, and a developer not headquartered in China.
- Open weights (`open_weights`): A model whose weights are published and whose licence allows commercial use.
- Budget ceiling (`budget_ceiling`): A low-cost model: at most $0.50 in and $1.50 out per million tokens.

Every result shows the rules in plain words and, for each model on each host, each rule's outcome with the quote it rests on and the date that value was last checked:

- **pass**: the catalogue holds a statement for this case, and its value meets the rule.
- **fail**: the catalogue holds a statement for this case, and its value breaks the rule.
- **unknown**: the catalogue holds no usable statement for this case; an unknown counts as a fail (the check fails closed), so a model is in only when every rule passes.

## Plan where a prompt goes

Before you send a chat message, you can see where it would go and what it would cost. Ask your assistant, for example:

> Use phoenix plan_route for this prompt, with replies of up to 2,000 tokens: ...

Initial AI answers with three choices, each with the model, the host that would run it and the most the call could cost:

- **Balanced**: the lowest price among the models Initial AI lists as top quality for this kind of task.
- **Cheapest**: the lowest price that passes your rules.
- **Private**: the cheapest host that neither trains on your data nor keeps it.

Each price is the most the call can cost: every token of your prompt plus the longest reply you allow, rounded up to a whole cent. For each model left out, Initial AI says which rule left it out. It also lists every other model and host that passes, with the most each could cost, cheapest first, so you can choose one yourself. You can add a template or your own rules (see [Templates](#templates)).

`plan_route` is free. It calls no model and sends your prompt nowhere, and Initial AI neither stores nor logs the prompt. Given a thread, it prices your message as it would be sent in that thread, with the thread's recent messages.

### Earlier messages in the price

In a thread, the plan says how many of the thread's earlier messages your message would carry (`carried`): 0 in a new thread, and in a long thread only the newest that fit. Each route also says how much of its price is for those earlier messages (`carried_cents`, rounded up to a whole cent). That share is part of the route's price, never added to it.

### Personal data

Initial AI checks your prompt for personal data and reports the kinds it found and how many of each, never the words themselves. It looks for seven kinds: IBANs, card numbers, email addresses and phone numbers, found by fixed rules, and people's names, postal addresses and organisations, found by a small model that may miss some. If that model does not answer in time, the plan says names, postal addresses and organisations were not checked, and under Private when needed, Private is recommended for that message as if they had been found. In a thread, the check also counts what the earlier messages your message carries held, replies included. Initial AI does not change your message, and it can miss things.

What happens when personal data is found depends on your privacy policy, one of three:

- **Just tell me** (`tell`): the plan shows what it found, and your route stays as you chose it.
- **Private when needed** (`suggest`, the default): the plan shows what it found, recommends Private and lists it first. In the web app Private is then applied to that message unless you pick another route; picking one eases it for that message only, and the Trace records that you did.
- **Always use Private** (`always`): when personal data is found, or names, postal addresses and organisations could not be checked, only routes that pass the Private rules can take the message. The plan marks every other route as not selectable and says why, and `send_message` refuses them. If no private route can take the message, it is not sent.

Your policy applies to your messages in every thread, including threads other people own. You set it in the web app (see **Your policy** under [Using Initial AI in your browser](#using-initial-ai-in-your-browser)); an assistant connected to your account follows it and cannot change it.

### Alerts

Each plan also has `alert`: at most one thing to tell you before you send, or nothing. It is judged on the route you have chosen (the first route the plan lists when you haven't chosen one). Today an alert is one of:

- **Too long for any private model**: Private applies to your message (your policy recommends or requires it) and no private model can take a message this long. Nothing switches to another route by itself: shorten the message, or choose another route for it yourself (under Always use Private, only shortening helps). This one is repeated on every plan while it holds.
- **Personal data in earlier messages**: in a thread, earlier messages that your message would carry held personal data of a kind your policy counts, and the route you chose does not pass the Private rules. The alert says that route will receive those earlier messages too, and offers to stay on Private or send anyway. It is given once per thread: when your assistant has shown it to you and you send, it passes the alert's id with the message (`alerts_shown`).

Each plan also has `tips`: every piece of advice waiting for this message, most useful first, or none. A tip is never a warning, and nothing waits for it. Today a tip is one of, in this order:

- **Close to the longest a private model can take**: personal data was found, or your policy requires Private, and the message is at least 80% of the longest any private model can take. The tip names how many tokens it is and the model.
- **Private costs the same or less**: no personal data was found, and Private's "at most" is no higher than the route you chose. The tip shows Private's price and offers to use Private for this message.
- **An offer from your own choices**: under Private when needed, if you followed the Private recommendation at least 9 of your last 10 times, Initial AI offers to always use Private; if you marked a kind as not personal data at least 8 times in 30 days, it offers to stop checking for that kind. It is only an offer: your policy changes only if you confirm it, in the web app.

Saying **Not now** to a tip hides it for 30 days, for you, for that kind of task, in every thread and workspace (each offer counts as its own kind). Your assistant says Not now for you by passing the tip's id in `send_message`'s `alerts_shown`; sending without naming it hides nothing, so the tip comes back on your next message. Saying Not now, or ignoring a tip, never changes your policy.

Alerts and tips name kinds and counts only, never what was found.

## Chat in threads

Chat sends your message to one model and returns its whole reply. It suits a quick answer; for a question that needs claims with sources and quotes, start a research run instead. Each conversation is a thread, and your threads are private to you until you share one (see **Sharing a thread** below).

| Tool | What it does | Costs credits |
|---|---|---|
| `send_message` | Sends a message on the route you choose and returns the reply with its Trace. Without a thread id it starts a new thread; with one, it continues that thread | Holds the route's "at most", then charges what the provider billed, rounded up to a whole cent |
| `stop_reply` | Stops a reply of yours while it is being written. The part written so far is kept in the thread, marked stopped, and the `send_message` that was waiting returns it. Only the person who sent the reply can stop it | Charges what the provider billed for what was generated; until that is known, the hold stays held |
| `list_threads` | Lists your threads, newest first, with each one's last model and what its replies were charged, and what all your threads were charged this calendar month (UTC), with how many of this month's costs are not known yet | No |
| `get_thread` | Shows a thread's messages, oldest first, each reply with its Trace; with `format` set to `markdown`, returns the thread as a Markdown file (see [Exporting a thread](#exporting-a-thread)) | No |
| `rename_thread` | Renames one of your threads (its owner only; a thread shared with you can't be renamed) | No |
| `inbox` | Shows your Inbox (mentions, replies, comments on your threads and things shared with you, across all your workspaces) and marks one item or all of them read. It names the thread and who acted, never what a comment says | No |

How a message is charged:

- **The route.** You choose one of the three routes `plan_route` shows: Balanced, Cheapest or Private. Or you choose another model and host from the list `plan_route` shows. Initial AI plans it again when the message is sent, so the model, the host and the price are for exactly what is sent; if the model you chose no longer passes or has no current price, the message is refused and nothing is charged.
- **The hold.** Before the message is sent, the route's "at most" is held from your balance: every token sent plus the longest reply you allow (4,096 tokens unless you ask for another length, up to 8,192). A model that thinks before it answers is given at least 16,384 tokens, within its host's limit, and is held for that: `plan_route` shows the figure as the route's `max_tokens`.
- **The charge.** When the reply is done, you are charged what the provider billed for it, rounded up to a whole cent, never more than the hold. So the smallest charge is $0.01, even for a reply the provider billed at a fraction of a cent. The rest of the hold returns to your balance.
- **Holding a message to the price you saw.** Pass `up_to_cents` to `send_message` with the route's `worst_case_cents` from `plan_route` (for a longer reply, the figure under `longer`). If the message would now cost more, nothing is sent, stored or held, and the answer says `price_rose` with the new price in `now_cents`: send again with that figure. Leave it out and the message is priced when it's sent, as before.
- **Not personal data.** If Initial AI flagged something that is not personal data, you can say so when you send: `not_personal_data` for the whole message, or `not_personal_data_kinds` for only some kinds (any of `iban`, `card`, `email`, `phone`, `name`, `address`, `organisation`). Initial AI records the kinds you marked with the message, never the words, for that message only; your policy is unchanged. Under Always use Private a mark is ignored.
- **Alerts you were shown.** `alerts_shown` lists the ids of the plan's alert you saw before sending, so it is recorded and not given again in that thread, and of any tips you said Not now to, so they are not given for 30 days (see [Alerts](#alerts)).
- **When your credits run out.** If you have too little credit for a message, `plan_route` says whether a free model is offered. Then `send_message` with `free` set to true sends the message on a free model, and Initial pays for it: the Trace says so and charges you $0.00. You get up to 30 free messages a day, and the free model is for chat only: replies are capped at 2,048 tokens, and no files or images are sent. If a send was refused for lack of credit, pass its `prompt_id` with `free` set to true and no content, to send that same message on the free model without typing it again. Free models are off when you still have credit for the message, and when Initial's free allowance for the month is used up.
- **The Trace.** Every reply has a Trace: the model, the host that ran it, what was held and what was charged.
- **A cost not known yet.** If a reply's cost is not known yet (for example, the reply was cut off or the provider answered with an error), its whole hold stays held until the cost arrives. If it has not arrived after 7 days, the hold is charged, and the Trace says so. If the provider could not be reached, or turned the message down without running it, nothing is charged.
- **Continuing a thread.** The model sees the thread's recent messages as well as your new one, and the price covers the whole conversation sent, not only the new message. So each message in a long thread costs more than the first. In a very long thread, the oldest messages are left out. `plan_route` shows how many earlier messages are carried and their share of each price (see [Earlier messages in the price](#earlier-messages-in-the-price)).

Ask your assistant, for example:

> Use phoenix plan_route for this prompt, then send it with send_message on the Cheapest route: ...

> Continue my last phoenix thread on the Private route: ...

> Use phoenix plan_route for this prompt, then send it with send_message to Mistral Large from the list: ...

> Use phoenix list_threads and show what each thread has cost.

> Use phoenix get_thread on my last thread and show each reply's Trace.

## Exporting a thread

You can save a thread as a file to keep or share outside Initial AI. In the web app, open the thread's menu and choose **Export**, then **Markdown** (a .md file) or **PDF** (Initial AI opens a print view; in the print window, choose Save as PDF). From the connector, ask your assistant to use `get_thread` with `format` set to `markdown`.

- **What it holds.** The title, each message with who wrote it and when, and every answer, with partial answers marked. Attached files and images are listed by name only. Exporting costs nothing.
- **Traces, optional.** Under each answer, its model, host, "up to" price and charge, and the thread's total at the end. They are on by default; turn **Include traces** off for a plain copy (`receipts` set to false in the connector).
- **Earlier versions, optional.** By default the file follows the thread as it continues. Turn on **Include earlier versions** to add messages you edited, marked Earlier version (`versions` set to `all` in the connector).
- **Who can export.** Anyone who can read the thread, including one shared with you.
- **A copy leaves Initial AI.** If the thread has messages with personal data, your privacy policy and your workspace's rules no longer apply to the file.

## Using Initial AI in your browser

Initial AI also has a web app for chat: https://staging.initialai.app/app/

The old address, phoenix.swarm.app, forwards there, links included. Sign in once more on the new address; your threads, balance and settings are as you left them.

- **Sign in.** On a computer the sign-in page has a dark panel with the Initial AI wordmark, the line "Use every AI. Depend on none." and three short rows (any model, your data, trace) beside the form; on a phone it shows the `>_` mark and "initial". Choose **Continue**, then sign in with Google or with a six-digit code sent to your email. Use the same email address as the account you use for the connector: a sign-in belongs to the email address, not the method, so Google and an emailed code reach the same login and you see the same balance. A different address starts a new one with a zero balance. You stay signed in when you reload the page, open a link to a thread, or come back from paying. You're signed out after 12 hours without using the web app, after 7 days in any case, or when you choose **Sign out** in the side bar.
- **The tab icon.** The browser tab shows a `>_`. While a reply is being written it becomes a `>` with a small spinner. If a reply finishes while you are on another tab, the `>_` blinks and the tab's title starts with (•) until you come back to it. If your system is set to reduce motion, the spinner and the blinking stop: you see a still `>\` while a reply is written, and a still `>_` with the (•) when one is waiting. The icon follows your system's light or dark setting: in dark mode it is a dark tile with a light `>` and an orange cursor.
- **Home.** Type your prompt. The prompt box holds only **+** (to attach files), your prompt and **Send**. One quiet line under it shows the project, the route ("Auto" and the model, or the route you picked), what is applied to this message, and an estimate of what such a reply costs (for example "est. $0.02"). Choose the route, or tap it on a phone, to open the model menu. The prompt box sits pinned at the bottom of the screen: the thread scrolls behind it, and the box grows upward as you type. When your balance is below $2, a panel under the line says how much is left, for example "$1.20 left in your wallet: about 60 replies at this rate" (the count uses the line's estimate), with **Add credits**. The cap still applies: a message that would go past it is refused. Choose the middle item to open **Applied to this message**: a short list of what Initial does to this message, each with at most one way out, which holds for this message only. A dot beside it means something is applied, not just found. When your prompt holds personal data that would go out as written, Private is applied under your default policy (hosts that neither train on your data nor keep it), and the way out names the other route and its price, for example "Send email as written on Balanced · $2.40". In your own workspace, the names Initial replaces before sending are listed too, with **Send names as written**. The line says "Alias on" while names are replaced and "Alias off" when aliasing is off for the thread; hover it for "Sensitive data in prompt replaced" or "Sensitive data in prompt not replaced". A team workspace's floor, such as EU processing, is listed and can't be eased; in the line under the prompt box it is shortened to "EU" ("EU · Alias on"), and the panel keeps "EU processing only. Your workspace policy." Picking another route in the model menu also eases Private for that message, and the line says so ("email goes as written on Balanced"). After each send the composer is back on Auto, so an ease never carries over. When Send is off, for example for a secret in your prompt, the item turns orange and the panel opens by itself; with a secret, Enter takes **Alias it**. In a thread, when earlier messages held personal data and the route you chose isn't Private, the panel also opens by itself, with **Stay on Private** and **Send anyway**. Advice never opens anything: when there is some, the line ends with a quiet "1 tip" (or "2 tips") and one small icon per tip (a lock for privacy, lines for length, two arrows for an offer from your own choices). Choose it, or the middle item, to see the tips one at a time; **Tab** goes to the next. **Esc**, or **×** on a tip, is **Not now**: that tip goes away for 30 days for that kind of task. Choosing the item again, or clicking elsewhere, only closes it. The panel takes its own space under the line and pushes the prompt box up; it never covers the thread. The reply opens in a new thread.
- **Thread.** Your messages and the replies, oldest first. Under each reply are its controls: they show when you hover or focus the reply, and always on the latest one. They include a small **Trace** icon. Choose it, or **Trace** at the top of the thread, to open the Trace, the side panel that shows where the thread's money and personal data went. At the top it shows four figures: **Spent**, **Replies**, **Models** and **Aliased**. While a call's cost is not known yet, **Spent** also says how many are not known yet. The **Thread** tab has one row per reply with its amount: "Free" for a reply a free model served, "not charged" for a failed attempt, "< $0.01" under a cent, and "cost not known yet" while a call is open. A row shows who paid only when it is not you (for example "paid by" your team workspace, or "Paid by Initial (free model)"). Open a row to see the route, why it was chosen, any failed attempts, personal data, the policy, the context, **Details** (the raw record) and **Copy as JSON**. Below the rows, **Context used** lists each file and page the replies used. The **Aliasing** tab shows each value that was replaced and its alias, where it came from, which messages used it, the values that were sent as written (with why, and who chose it), and what the model saw. Names of glossaries and the glossary actions are shown only to people with access to that glossary; everyone else sees "From a glossary". When the model changes between replies, a handoff line marks it. Where privacy or your policy changed the route, a short line stays under the reply. To continue the thread, type in the box at the bottom; its run plan prices your message with the thread. After the first reply, Initial AI gives a new thread a short title that says what you asked, at no charge to you. To rename a thread you own, click its title at the top, type the new name and press Enter (Esc keeps the old one); Initial AI keeps the name you choose and never replaces it.
- **Threads list.** **Recent** in the side bar lists your threads with the last model, what each was **Charged** and when each was updated; you can start a thread from the box at the top of Recent. **Search threads** covers titles and messages, yours and the replies, in your threads and threads shared with you. It shows one row per thread, newest match first, with a short piece of the matching message and who wrote it; a shared thread says who shared it. Search is in the web app only. A cost not known yet is marked.
- **Billing and credits.** Open it from the balance at the bottom of the side bar (for example "$19.19 left"), which is the one place your balance shows, or from your name there: your balance, **Counted in** this month against your monthly cap (what the cap sees: what was charged plus what open calls hold, with both parts shown; every research run and reply you started, from any app), the per-run cap, and spend by member (**Charged**, with "+ $X held" beside it while calls are open). **Add credits** (also in the side bar's account menu, and in the low-balance panel under $2) pays through Stripe's own page, and you come back to Billing with the credits added. It's a real card payment; Stripe may show and charge it in your own currency, and the credits are the dollar amount you chose. As the workspace's owner you can change your monthly cap; runs and replies stop at it, and it resets on the 1st (UTC).
- **Usage.** In Workspace settings, under Billing and credits: what this workspace's credits paid over the last 7, 30 or 90 days (UTC), with the dates shown. You see the total, the cost per day, how many prompts went through Balanced, Cheapest or Private and how many you picked by hand, research runs on their own row, tokens and web searches. A fallback or a **Continue** adds its cost to the prompt it carries on from, not another prompt. Figures are **Charged** (settled); what open calls hold shows beside them as "+ $X held" and is never added in. Owners and admins see the whole workspace, by project and by member; private projects you're not in show as one line without their names. Members see only their own figures. Replies sponsored for the workspace and free replies aren't included: it counts spend the way Billing does. Figures are estimates; the invoice is on the Billing tab. Usage and Billing keep their tables. A project page links to Usage with **See spend in Usage**, and shows no totals of its own.
- **Sharing a thread.** In a thread you started, choose **Share** and start typing a name or an email address. In a team workspace, its members are listed first; a full email address of someone outside the workspace shows as a guest. Pick a person and they're added as **Can comment**; if the thread has personal data, Initial first shows what they'll see, then **Invite** shares. Each person has one of two roles: **Can comment** reads the whole thread, including earlier prompts, and can comment on it, but can't prompt; **Can contribute** can prompt too. To change a role, or to remove someone, open the menu beside their name (**Remove access** ends their access at once). Everyone you add gets an email from noreply@mail.initialai.app with a link to the thread; a guest must sign in with that email address to open it. A thread can be shared with up to 10 guests, and you can share with up to 20 guests a day; members of your workspace don't count towards either. Only the person who started a thread, or a workspace owner who can open it, can share it. Under **General access**, **Anyone with the link** gives you a link to copy instead: anyone who signs in with it can join and contribute, until it expires (7 days), you choose **Reset link** (which makes a new link and turns the old one off) or you switch back to **Private**. Threads shared with you are under **Shared with me** in the threads list, with your role; the list updates by itself while it's open. To leave a thread, open the people at the top of it and choose **Leave thread**.
- **Comments.** Select words in any prompt or reply and choose **Comment** beside them (in a thread you can prompt in, the comment icon in the box that opens), or choose the comment icon under a message to comment on all of it. Comments open in a panel on the right (**Comments** at the top of the thread), and the words commented on stay highlighted. Choosing the quoted words on a comment scrolls the thread to them. Clicking highlighted words in the thread opens that comment in the panel. Everyone who can open the thread can comment and reply, guests included. Type @ to mention someone: members of the workspace and anyone the thread is shared with, guests included (a guest can mention the people in the thread too). If a member can't see the thread yet, Initial AI asks first: **Share and post** shares it with them as **Can comment** and sends the usual share email; **Post without sharing** keeps their name as plain text. Only people who can share the thread see **Share and post**. Typing the full email address of someone in the thread mentions them too. The email address of someone who isn't in the thread is underlined, and when you post, Initial AI asks whether to share the thread with them: **Share** opens the share dialog with the address filled in, and **Just post** posts the comment as it is. If you can't share the thread, the comment posts and Initial AI says the person wasn't added. Typing an email address never shares the thread or sends anything by itself. You can edit and delete your own comments, and the person who started the thread or a workspace owner can delete any; deleting the first comment removes its replies. **Resolve** folds a comment and removes its highlight, and **Reopen** brings both back. The panel updates by itself while it's open. Comments are never sent to a model and cost nothing.
- **Replying to part of a message.** In a thread you can prompt in, select words in any reply or prompt and a small box opens beside them. Write what you want to say about those words and press Enter: they go into the prompt box as a small label, and the words stay highlighted in the thread. Nothing is sent yet. Add as many as you like, write your message, and send once: Initial AI sends your message with each quoted passage and your note about it, and the price shown covers all of them. A label shows at most 32 characters of your note, then “…”; hover it (or tab to it) to see the whole note and its words, or click it to jump to them; click highlighted words to change their note (clear the note and press Enter to remove it), and × removes a label. Esc or a click elsewhere closes the box. The comment icon in the box comments on the words instead, and the copy icon copies them. Quoted words are aliased like the rest of your message, and the sent message shows its labels above it. On a phone, choose **Reply** in the small bar beside your selection.
- **Inbox.** **Inbox** in the sidebar, with the number of unread items beside it, lists mentions of you, replies in comment threads you wrote in, new comments on your threads, your comments resolved, and threads and projects shared with you, from all your workspaces; each item names its workspace. **Mentions** shows only mentions. Opening an item marks it read and **Mark all read** clears them all; **Reply** opens the thread with that comment ready to answer. An item about a thread you can no longer open disappears. The Inbox updates by itself while it's open, and sends no email.
- **Sharing a private project.** In a team workspace, anyone in a private project who can contribute can choose **Share** on the project to add other members of the workspace, with the same two roles. They can open every thread in the project, now and later, and the project appears in their side bar. Projects are shared with members only: to share with someone outside the workspace, share a thread instead. A public project needs no sharing, as everyone in the workspace can already open it. Opening a thread in a public project you haven't joined shows Join beside the project's name; it adds the project to your sidebar.
- **Who pays in a shared thread.** Only people who can contribute pay, each for their own prompts, never the person who shared it. A member of the workspace pays from their own allowance there, as for their other prompts in it. A guest pays from their own balance, never the workspace's, so a guest needs credits of their own to prompt: with a zero balance they can read the thread, but their prompts are refused until they add credits. Each person sees what they were charged on their own replies; the others in the thread don't see who paid.
- **Allowances and sponsoring, in a team workspace.** There, your prompts are paid from the workspace's credits, up to your monthly allowance, which owners and admins set in **Members**. It resets on the 1st (UTC) and is your only monthly limit there; the $10 per-message limit still applies. When less than $2 of your allowance is left, a panel under the prompt box names the workspace and the day it resets, with **Ask an admin**, which puts one item in the Inbox of each owner and admin and can be used once until the reset; owners and admins instead see the panel when the workspace's credits drop below $2, with **Add credits**. The side bar footer shows what you can spend now, named for the limit that is lowest: your allowance (for example "$6.40 allowance left"), the workspace's credits, or its monthly ceiling. When one of them is used up, the message isn't sent and a bar says which (Allowance used up, Out of credits, or Monthly ceiling reached). Only owners and admins can add the workspace's credits; if you are a member and the credits are down, the box tells you to ask one of them. **Sponsor with personal credits** pays for all of that message from your own wallet (your personal workspace's credits), and for your later messages in that thread too, until the workspace can pay again or the month ends.
- **Spend alerts.** Owners and admins find two switches under **Caps and alerts** in Billing, both on to start: one for when a member has spent 80 % of their allowance (in your personal workspace, 80 % of your monthly cap), one for when the workspace's credits drop under $25. Each alert comes once: the allowance one once a month per person, the credits one each time the credits drop under $25 again after being topped up. It shows over the prompt box for the workspace's owners and admins (in your personal workspace, for you) until they close it or it's no longer true, and they also get an email from noreply@mail.initialai.app with the figures only, no names. The email's link opens Billing or Members for owners and admins of that workspace, and nothing for anyone else. Switching an alert off stops it for every owner and admin.
- **Attach documents.** Choose the paperclip at the start of the prompt box, or drop files on it, to add PDF, Word (.docx), Excel (.xlsx), CSV or text files, or PNG, JPEG and WebP images, to a prompt: up to 5 files, 10 MB each. Every route's price includes the files' text, and a route that can't take that much is greyed out. Follow-up messages in the thread carry the files too. Initial checks the text for personal data under your policy, keeps only the text it read, never the file, and deletes it with the thread. Scanned PDFs can't be read yet. An image goes to a model that can read images (others are dimmed) and the price includes it. Initial can't check an image for personal data, so web search is off for that message; under Private when needed, the default, Private is applied to it, and picking another route eases that for the message; under Always use Private it goes only to Private routes. You can send an image or a document with no words of your own. In Claude Code, `attach_file` does the same, and you pass the file id it returns to `send_message`.
- **Pick a model, and try another.** Open the model menu before you type to pick a model or route, or leave it on Auto. With Fit on, the first row of the menu is **Fit** (your standard model), with Auto under it: after you pick a model, choose the Fit row to go back to Fit, or Auto to let Initial pick a route for each prompt. Under the search, the quick filters **Anthropic**, **OpenAI** and **EU** narrow the list of models: Anthropic and OpenAI together show either lab's models, and **EU** keeps the models on an EU endpoint (EU processing, not a promise about where data is kept); with a search typed, a model must match both. Press a filter again to clear it. A model your policy doesn't allow stays shown, greyed, under any filter. The menu shows no prices, on the three routes or on the models: the price of your send is under the prompt box. The models are listed by Fit tier (frontier, strong, standard, light, then models in no tier) and, within a tier, the newest first. Initial keeps your pick. Under any reply, press the model icon to run the same prompt on another model: a picker opens there with two models to compare (a cheaper one and a high-end one from another maker), then the models by maker, with a search and each one's estimate. Choosing one sends it at once as a new call, priced and held like any message, and the first answer stays; if the prompt held personal data, your choice opens in the prompt box first so you can see what applies. Up to three answers can be written at once, each with its own tab and a line saying which model is running it; **Stop** (or Esc) stops the one whose tab you are looking at, and it is charged for what it wrote. Answers to the same prompt sit as tabs above the answer: click a tab to read it, or ⌘-click (Ctrl-click on Windows) to put two or more side by side, each with what it was charged, how long it took and its tokens in and out; on a phone you see one at a time. Follow-ups continue from the answer you choose with **Continue with this**; until you choose, they continue from the answer you started from. Your choice is kept in this browser. Under the answers, **Merge all 3 tabs** (or, with answers side by side, **Merge 2 selected tabs**) has your Fit model write one new answer from up to five of them, in a new **Merged** tab, with its estimate shown first. It is its own call, priced and held like any message (the answers' words count towards its price), and it never replaces an answer. The merge says where the answers seem to agree, which models made each point, and what only one of them said: that is the model's own reading of the answers, not a check of them. The Merged tab becomes the answer follow-ups continue from. **Merge again** writes a new merge from the same answers, and **Delete merge** (or the × on the tab) removes the tab and returns follow-ups to the answer you had chosen; either way the earlier merge stays in Trace with what it cost. If one of the answers was written on a Private route, the merge must be too, and Merge says so if Fit's model isn't one; Merge isn't offered yet in a thread that sends with aliases, or for answers that together pass 48 KB.
- **Fit, your standard model.** Fit is your standard model: the one your prompts run on unless you pick another in the model menu. Set it in **Settings**, **Policy** (in a team workspace, then **Personal**), under **Fit** (the section is headed "Settings › Your policy"). **Standard model** is your default for every prompt; Private still applies when a message needs it. Fit also looks at each new prompt in Initial AI itself, with no model call, and may suggest another model. **Suggest up** is for planning, architecture and lasting decisions, where models differ most; **Highest model** limits how far up it goes. **Suggest down** is for routine work such as commits, renames and formatting, and only when the lighter model costs half of your standard or less; **Lowest model** limits how far down. The limits work by tier (light, standard, strong, frontier). **Stay with one vendor**, when on, only suggests models from your standard model's vendor; off, any provider can be suggested. While Fit looks at a prompt, the line under the prompt box reads "Fit · checking…"; then it reads "Fit · {your standard}", with "↓ {model}" or "↑ {model}" added when it has a suggestion, and a panel opens: "↓ A lighter model for routine work" or "↑ A stronger model for planning", with a **Keep** button for your standard and a **Use** button for the suggested model. Each button's price is in its tooltip. On a down suggestion, **Enter** (or the send button) takes the cheaper option, the lighter model, and under the answer **Run again** offers the stronger model; on an up suggestion, or while Fit is still checking, Enter sends on your standard. **Don't suggest for planning** or **Don't suggest for routine work** hides that kind of suggestion for 30 days, across your threads and workspaces; the **Suggest up** and **Suggest down** switches in Settings turn it off for good. If your policy rules out the model Fit would suggest, the panel says "No better fit within your policy" and the prompt runs on your standard, with **Open your policy** beside it. If Fit couldn't check a prompt, it says so, nothing was sent, and **Check again** tries once more. While Private applies to a message, the item reads "Fit · Private · {model}" and a panel says why, with one way out: send the message as written on your standard. Your standard is back as soon as a message no longer needs Private. Fit only suggests: it never changes the model without you. Your Fit settings belong to you and apply in every workspace you use.
- **"Est." and "up to".** The line under the prompt box shows "est.", an estimate of what a reply like yours costs: what similar replies on that model were charged in the last 30 days, a guide, not the price. Until a model has enough recent replies of its own, Initial AI works the figure out from replies to prompts of the same size on any model, priced at this model's rates; with no such replies yet, no figure is shown. The web app shows only "est." before you send; the most a message can cost is still held and never exceeded, and the cap applies as before. The buttons for **Continue**, **Try again with a longer reply**, **Try again**, **Run again** show the same "est." (for example "· est. $0.03"), and only when that model has enough recent replies of the same kind (plain, web search or Continue, each counted on its own); without one, the button shows no figure. When your balance is short of the most a call can cost, the button shows that most instead (for example "· up to $0.12"). Pointing at **Continue** or **Try again with a longer reply** shows the most it can cost.
- **If the price goes up before you send.** Prices can change between when you see one and when you press **Send**. If the message would now cost more than when you last saw it, nothing is sent and your words stay in the box. A line under it gives the new price: check it and press **Send** again. The same goes for trying another model, editing a message, sponsoring a message, **Try again** and **Try again with a longer reply**.
- **Edit a sent message.** Choose **Edit message** on one of your own messages. Your new version is sent as a new message beside the old one, priced and held like any message; the earlier version and its answers stay in the thread, marked Earlier version, and you can switch between versions. You can't edit a message while its reply is still being written, or once someone else has written after it.
- **How a reply ended.** A reply that ended early has one line directly above its footer: a state word, what happened, and the way to carry on. The word is orange when something went wrong (**Failed**, **Partial** after a dropped connection, **Not sent**) and grey when you stopped it or a model limit was reached. A finished reply has no line. The footer under it never changes and always shows what was charged.
- **Try again after a failed reply.** Under a reply that failed, **Try again** shows an estimate ("est.") and sends the same prompt to the same model; **Try another model** opens the model menu for it. Trying again is a new call with its own hold. If the failed attempt's cost is not known yet, its hold stays until that cost arrives, and a line under the buttons says how much ("Your earlier attempt still holds $0.48 until it settles.").
- **Stop a reply.** While a reply is being written, press **Stop** (or Esc). The part already written is kept, and a line above the reply's footer reads **Stopped · by you**; you are charged what the provider billed for it.
- **A reply that stopped at its length limit.** A line above the reply's footer reads **Partial · This reply stopped at its length limit.** Choose **Continue** and the same model carries on from where it stopped, joined to the same reply; what was written stays. The button shows an estimate ("est."), or the most it can cost when your balance is short, and you pay what the provider bills; the Trace shows each part's amount. A reply can be continued up to 4 times. If the price has gone up since it was shown, nothing is sent: check the new price and press **Continue** again. Before the first Continue you can also choose **Try again with a longer reply**, which sends the same prompt again from the start with a longer allowance.
- **A reply that stopped early.** If a reply's connection drops, or the provider ends it for a reason other than finishing or its length limit (for example, its content filter), or answers with an error after writing some text, Initial AI keeps the part that arrived and a line above the reply's footer reads **Partial** and says: "The reply stopped before it finished; this is the part that arrived." You are charged what the provider billed. Choose **Continue** and the same model carries on from where it stopped, exactly as for a reply at its length limit, or **Try again** to send the same prompt again from the start. Both show the most they can cost first. **Try again** is not offered once you have continued the reply, and **Continue** waits until the cost of the part that arrived is known.
- **A reply cut off because it took too long.** It is kept and offered **Continue** the same way, as soon as its cost is known; an open thread shows the button without a reload.
- **When a host fails.** If a model's host is unavailable and nothing was charged, the reply carries on once on a comparable route, and the Trace shows the route that failed and the one that answered; if that route would cost more than was shown, nothing is sent until you confirm the new price.
- **When your credits run out.** The prompt box offers **Switch to a free model**: one click sends your message on a free model. Initial pays: up to 30 messages a day per person, chat only (no web search, files or images), and replies are capped. Later messages in that thread stay on the free model while you have no credit: the model button reads **Free**, and the line under the prompt box says how many free messages you have left today. Your privacy policy still applies, and the reply's row in the Trace reads "Free" and says "Paid by Initial (free model)". Free models are off when the month's free allowance is used up.
- **Web search.** A reply can search the web when the model needs current information. The price shown before you send allows for it. In the web app, a reply that cited pages says "Searched the web" with how many sites it cited; press it and the Trace opens at Context used, listing the search and each site it read, each opening the page in a new tab (a reply that searched but cited nothing says how many searches it made). In an assistant connected over MCP, `get_thread` shows the same. Search isn't used on Private routes, on routes or free models that can't search, for a message with images, or when personal data is found. The names of well-known public figures (heads of government, the best-known business leaders and a few others on Initial's list) don't stop a search, and when search is off because of personal data, the line under the prompt box says so and why, including where the personal data is: this message, an earlier message in the thread, the project's instructions, or an attached file. For the other reasons (a Private route, your settings, an image, a route that can't search), "Applied to this message" under the prompt box says whether search is on and, if not, why; `plan_route` does too.
- **Export.** Choose **Export** in a thread's menu to save it as Markdown or, through the print view, as PDF; see [Exporting a thread](#exporting-a-thread).
- **Take one reply out.** **Copy** under a reply puts it on your clipboard as formatted text and as Markdown, so an editor that takes formatting keeps your tables, code and links; if your browser can't, it copies the Markdown as before. Images are copied as links, never as pictures. On a code block that is HTML, **Download .html** saves it as a file to open in your own browser; it runs there, not in Initial AI, and may load content from the web. **More** (the three dots) under a reply has **Print this answer**, which opens the print view with that one reply and the prompt it answered. Images appear in the print view as links, with their address written out.
- **Open beside.** On a reply's HTML, Markdown or other code block, or on a table, choose **Open beside** to open it in a panel next to the thread: HTML opens as a Page, Markdown as a Document, a table or a CSV block as a Table, and any other code as Code. **Preview** shows it and **Code** shows its text with line numbers (a code block has Code only). A page's preview runs in a sandbox with no network, so it can't load images, fonts or scripts from the web: the line under it counts what was blocked, and **Stop preview** ends it. **Copy** and **Download** take the whole text. When later replies in the thread hold the same block (the same kind and title), the arrows step through them as versions, and the panel says which reply made each; **Show in thread** goes to that reply and **Show in Trace** opens its row in the Trace. Drag the edge of the panel, or focus it and press the left and right arrow keys, to make it wider or narrower; Initial AI remembers the width. The Trace and the panel take turns beside the thread. A page over 1 MB isn't previewed, and Code shows the first 500 lines. On a phone the panel opens full screen. Opening, copying and downloading send nothing and cost nothing.
- **Type in a document.** In the Open beside panel, click anywhere in a document's **Preview** and type. About 10 seconds after you stop typing, or when you close the panel, Initial AI saves what you typed as a new version, and the bar under the title says who edited it and when it was saved, for example "Document · v2 · edited by you · saved 11:31". Typing calls no model and costs nothing. Anyone who can reply in the thread can type in its documents; people who can only read the thread, or read a document shared with the workspace, can't. Text, headings and simple lists are typed in place; a table, code or a quote shows as it is. If someone else saved a newer version while you were typing, nothing is lost: the panel says who, keeps your text, and **Edit on** that version saves yours on top of it. Every version stays; on an earlier one, **Restore** makes a new version with its text, free, and **Latest** goes back to the newest. Pages, code and tables can't be typed in yet, and asking a model to change part of a document from the panel is coming.
- **Ask for a document.** Ask for a document or a page in your prompt, and the reply shows it as a card with its title, its version and its size: choose **Open** to read it beside the thread, and **Close** to put it away. On a wide screen, a reply that arrives with a document opens it beside the thread by itself, unless you already have the Trace or another document open. On a narrower window or a phone it stays a card, and **Open** shows it full screen. Under a long reply that isn't a document, **Save as doc** keeps the whole reply as a document in **Docs**, with the card in its place; the first time, Initial AI asks "Want this as a document?", once per thread. Saving sends nothing and costs nothing.
- **Docs.** **Docs** in the side bar lists the Docs of the workspace you're in: pages, documents, code and tables kept with their versions, newest change first. Filter them by kind or by project (threads in no project included), or sort them by name. Choose one to open it beside the list, with **Preview** and **Code**, its versions, **Copy** and **Download**; **Open in thread** goes to the reply that made the version shown. A Doc is open to the people in its thread. In a team workspace, the person who made it can share it with everyone there: choose its sharing icon, or **Share** in its panel, then **Shared with the workspace**. Everyone in the workspace can then read it, with the real names from its thread, but not change it. A Doc in a private project stays with the project's people and can't be shared with the whole workspace. On a phone the Docs are a list, and a Doc opens full screen. Opening a Doc sends nothing and costs nothing.
- **Download a document as Word (.docx) or Markdown.** On a document, **Download** offers **.docx (Word)** or **.md**. The Word file is made from the version shown, with the real names, up to 60 an hour; .md is saved straight from your device. Downloading costs nothing.
- **Project instructions.** A project can have instructions, written once, like a style guide or a role for the model. Every message in its threads carries them, the price includes them, and the Trace shows they were sent. Only the people who can edit the project's name and description can change them, from the project's card. Where the check found personal data in them, the card says so to those people, counting only the kinds your policy counts.
- **Starting a thread in a project.** On a project's page, type in the box at the top ("New thread in" and the project's name) and send: the thread starts in that project. You can also choose **New thread in this project** in the project's **···** menu in the left navigation: it opens a new thread with that project already chosen.
- **Settings.** Choose the workspace's name at the top of the side bar, or the gear beside your name at the bottom. The side bar becomes the settings list; **Back to app** at its top takes you back.
- **Your policy.** In **Settings**, choose **Policy** (in a team workspace, then **Personal**) to set what happens when personal data is found (Just tell me, Private when needed or Always use Private; see [Personal data](#personal-data)), which rule set Private stands for, and which kinds count. Changes apply to your next message. Under Private when needed, the line under the prompt box shows Private as applied where it applies; easing it is always for one message. Offers from your own choices (see [Alerts](#alerts)) also appear here, to confirm or keep checking.
- **Workspace privacy floor, in a team workspace.** Owners and admins can set a minimum for every message in the workspace, in **Settings**, then **Policy**, then **Workspace**: a route rule (for example EU processing) and a least strict mode for personal data. It applies from the next message. Members see "Set by your organisation" on their policy, routes outside the floor are greyed out, and a message sent under a floor names it in its Trace. Your own policy still applies in your other workspaces.
- **Dark mode and phone.** The web app follows your device's light or dark setting, and works on a phone, where the Trace and Comments panels open from the bottom of the screen.
- **When Initial AI is updated.** If a new version comes out while the page is open, a quiet line reads **Initial AI was updated · Reload**. Nothing reloads by itself, so a half-typed prompt is never lost; choose **Reload** when you're ready.
- **Send feedback.** Open the account menu (your name at the bottom of the side bar) and choose **Send feedback**. Write what you noticed or what would help; you can add one screenshot or file, an image (PNG, JPEG or WebP) or a PDF, up to 10 MB. It goes to the Initial AI team with your email, the page you are on, your workspace and the app version. Your threads aren't included. If you close the form before sending, your text and file are kept until you reload the page.
- **Help menu.** The account menu has a **Help** group: **Send feedback**, **Usage** (opens Usage in Settings), **What's new**, **Take the tour** and **Legal** (Terms, Privacy Policy and Imprint, each opening in a new tab). On a phone the menu slides up from the bottom, and Legal opens inside it, with **Back**.

The web app is its own connection, on the same account, balance and monthly cap.

## Limits and money

- Checking models against templates or rules is free: each account can make up to 100 catalogue checks per day (the count resets at 00:00 UTC).

- When a run starts, its budget is held from your balance. When it ends, you pay only what it spent, and the rest is returned to your balance.
- Per-run limit: a single run can hold at most $10.
- Your monthly cap ($50 to start) counts everything you start, from every app, per calendar month (UTC); each connection also stops at $50 a month.
- In the beta, a run is charged at cost: what its model calls, searches and page fetches cost.
- Chat counts against the same limits as research runs: a message's hold must fit within the per-run limit, and the holds of chat and runs together count against your monthly cap and the connection's own $50. A message that would go past either is refused, with the numbers, and nothing is held.
- A chat message is charged what the provider billed for it, rounded up to a whole cent, never more than its hold.

## Beta terms

- This is a beta. There is no uptime promise, and runs may fail.
- A run that fails to start costs nothing. A run that stops early is charged only what it spent.
- We keep your questions, reports, sources, chat threads and spend for the duration of the beta. Only the Initial AI team can read them.
- To close your account, or to ask for a copy of your data, email info@initialai.app from the address you sign in with. During the beta we do both by hand; exports are sent once available.
- Closing starts a 14-day wait. Your account is suspended, and you can still sign in, but only to fetch your export. Signing in does not cancel the closure; to cancel, email us. You can still sign out from the closing page, for example to switch to another account.
- On day 15 we delete your chats, files, research questions, reports and sources, your settings and your connected Drive access, and we remove your name, email and sign-in. Threads you shared are deleted for the people you shared them with too. Anything you wrote in someone else's thread stays there, shown as "Former member".
- We keep payment and usage records (amounts, models, dates, invoices) without your name, as billing records. Any credit left is written off: the $20 beta credit is forfeited, and credit you bought can be refunded if you ask before day 15. Files already saved to your Google Drive, and assistants you connected, are not reached. Backups age out on their own schedule.
- The $20 beta credit is free, has no cash value and expires when the beta ends.
- Your question and the pages it leads to are processed by these providers: OpenRouter (which routes the model calls), Anthropic, Amazon Bedrock, Google, DeepInfra, CoreWeave and AtlasCloud (which run the models), Exa (search) and Firecrawl (page fetching). Default routing is not limited to EU regions.
- In chat, your messages go through OpenRouter to the host the route you choose picks, which can be any host in Initial AI's model catalogue: a longer list than for research, including OpenAI, Azure, Mistral, Groq and others. Each reply's Trace names its host.
- The assistant you connect from (such as Claude Code, the Claude desktop app or Grok) also sees your questions and reports, under its own terms.
- Your account, questions and reports are stored in Frankfurt (Neon, Google Cloud); sign-in is handled by WorkOS.

## Help

Questions or problems: contact the Initial AI team member who invited you.
