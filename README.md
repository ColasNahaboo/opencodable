# opencodable

![banner](.github/assets/banner.png)

**Find the best compromise of price, speed and quality among the models of your
OpenCode subscription — right now, in your terminal.**

[MIT licensed](LICENSE) · [releases](https://github.com/ColasNahaboo/opencodable/releases) · single Go program · no dependencies · Go 1.26+

---

## What it does

An OpenCode Go subscription does not work like a pay-per-token account. Each
model gets its own **monthly budget**, and every request spends part of it.
The cheapest-looking model is therefore not always the one that lets you get
the most done.

Also, how Opencode Go plan work is opaque, ambiguous, and changes are not obvious, see for instance [the changes in V2](docs/OPENCODE_GO_MODEL_V2.md). 

Every `$` figure in this tool (and below) is an **OpenCode Go credit**: the
plan's internal allowance unit, priced at Go rates. Your subscription buys a
fixed credit budget; the real money behind it never enters any computation.

`opencodable` puts the numbers side by side, in one table:

- what a typical coding request costs on each model, and how many requests your budget covers;
- how smart and how fast each model is, from public benchmarks and from measurements on your own subscription;
- how much of your budget you have used, and which models you can still use right now;
- whether a model may train on your prompts.

In a terminal you get a readable table. If you write scripts, the same data
comes out as tab-separated lines or as JSON (see [Output for scripts](#output-for-scripts)).

## Quick start

**1. Install.** You need Go 1.26 or newer:

```sh
go install github.com/ColasNahaboo/opencodable/cmd/opencodable@latest
```

`@latest` installs the newest release. Use `@master` for the newest code, which may be ahead of it.

The program lands in `$(go env GOPATH)/bin`, so make sure that folder is on your `PATH`, or copy `opencodable` there in your PATH.
Without Go, download the archive for your system from the
[releases page](https://github.com/ColasNahaboo/opencodable/releases) and put the
program somewhere on your `PATH`.

**2. Add your keys.** This is optional, but recommended. [Configuration](#configuration) says where to put them.

- Your **OpenCode Go key** unlocks what you can use right now (`-now`, `-full`), your remaining allowance (`-usage`) and speed measurements (`-probe`).
- A **free Artificial Analysis key** (from artificialanalysis.ai) unlocks the Intelligence Index and AA speed columns. A **Pro key** with `-aa-pro` adds the per-benchmark columns.

Without any key you still get prices, budgets and cost per request.

**3. Run it.**

```sh
opencodable
```

Models are listed best quality first. Here is an excerpt, with a few columns
selected by `-cols` so that it fits on the page. The numbers in every example
are illustrative.

```sh
opencodable -paid -privacy -cols name,cost_task,r_quota,p_tok_s,aa_int,pareto
```

```
#name            cost_task  r_quota   p_tok_s  aa_int  pareto
Kimi K3.1 Pro    $0.0204    735.3     34.5     46.0    yes
GLM-5.3-Flash    $0.0019    31578.9   96.5     31.7    yes
GPT-5.6 Luna     $0.00146   10245.9   120.4    27.8    yes
GLM-5.2          $0.01516   3957.8    64.2     -
Kimi K2.7 Code   $0.01208   4968.3    44.8     -
MiMo V2.5 Pro    $0.00092   16291.1   -        29.9    yes
```

A `-` means there is no data for that cell. The Free Artificial Analysis tier
publishes the Intelligence Index and AA speed. Per-benchmark scores (`term_b`,
`if_b`, `aa_lcr`) need a Pro key and `-aa-pro`. Artificial Analysis no longer
publishes the Coding, Math or LiveCodeBench scores, so `aa_code`, `aa_math` and
`code_b` stay empty. `-doctor` shows which models it could not match at all.

## Which command answers my question?

| I want to know… | Run |
|---|---|
| which models are the best compromise (cost, speed and quality together) | `opencodable -pareto -paid` |
| which model is the smartest | `opencodable` (the default order) |
| which models cost the least per request | `opencodable -sort price` |
| which models give me the most requests a month | `opencodable -sort reqs` |
| which models I can use right now, and how many requests | `opencodable -now` |
| how much of my allowance is left | `opencodable -usage` |
| everything in one wide table | `opencodable -full` (add `-cols` to choose columns) |
| which models do not train on my prompts | `opencodable -privacy` |
| which models are fast enough for me | `opencodable -min-speed 60` |
| how fast they really are on my subscription | `opencodable -probe` (about a cent per model) |
| what changed in the plan since I last checked | `opencodable -news` |
| the same data, for my own script | `opencodable -json`, or the piped output |

## Reading the table

Each row is one model. Column titles are short. These are the ones most people
look at first; the [Columns](#columns) section lists them all.

- **`cost_task`**: estimated cost of one typical coding-agent request, in dollars, based on OpenCode's own figures.
- **`r_quota`**: roughly how many such requests your monthly budget covers for that model.
- **`aa_int`**: overall intelligence score, from 0 to 100 (Artificial Analysis). Higher is better. `aa_code`, `aa_math` and `code_b` are no longer published and stay empty; `term_b`, `if_b` and `aa_lcr` need a Pro key with `-aa-pro`.
- **`p_tok_s`**: output speed measured on your own subscription, in tokens per second. Run `-probe` to fill it in. `tok_s` is the speed reported for other hosts.
- **`pareto`**: `yes` when no other visible model is at least as cheap, as fast and as good, and better in at least one way. These are the strong compromises.
- **`privacy`**: `safe` (the provider does not train on your requests), `trains` (it may), or `unknown` (not in our data).
- **`avail`**: `no` when the model refuses to serve your country ("this model is not available in your country") and you marked it with `-unavail`; `yes` otherwise.

### Key words

- **Token**: a chunk of text that a model reads or writes, roughly a word or part of one. Prices are quoted per million tokens; `cost_tok` is the retail output price.
- **Allowance**: your monthly budget (in credits) for one model. Each request uses part of it.
- **Window**: a model's budget also comes in a 5-hour window (20% of its monthly budget) and a weekly window (50%). A burst of work can use up a window before the month runs out.
- **Probe**: a short test request, sent through your subscription, that measures real speed. It costs about one cent per model.
- **Peak hours**: DeepSeek V4.1 Flash and V4 Pro cost double on weekdays from 01:00–04:00 and 06:00–10:00 UTC (all other hours, including weekends, are off-peak). The table shows a second row for them, named `[peak]`, unless you use `-peak`.
- **Arena (`elo`, `btr`)**: the public Arena leaderboard (formerly LMArena), where people compare answers without knowing which model wrote them. A higher rating means people preferred that model more often. Typical `elo` values are 1400 to 1550; `btr` uses the Bradley–Terry log-odds scale (around -0.2 to +0.2, where 0 is average).

## Your allowance

OpenCode Go budgets are **per model**. Each model has its own monthly budget
(for example $15 for Kimi K3.1 Pro on the Go plan, $60 for GLM-5.3-Flash), and
its 5-hour and weekly windows are shares of that budget (20% and 50%).

The current docs define the limits per model but no longer say whether the
windows are pooled; the older wording, removed on 2026-09-28, described a single
"across models" allowance. A logged run on 2026-10-29 settles it for the current
regime: one model's 5-hour allowance was exhausted while another model kept
serving requests inside the same 5-hour window, so budgets are not pooled. The
evidence, console cross-check and reproduction steps are in
[docs/OPENCODE_GO_MODEL_V2.md](docs/OPENCODE_GO_MODEL_V2.md).

Four views help:

- **`-now`**: for each model, how many requests fit in each window, given what you have already spent this month. Spending is fetched with your OpenCode key.
- **`-usage`**: the account-wide percentages OpenCode reports for the 5-hour, weekly and monthly windows, with their reset times and a `forecast` column projecting how each window ends at the current pace.
- **`-full`**: the main table and `-now` in one wide table.
- **`-window-estimate`**: also takes out what you have probably used in the current 5-hour and weekly windows. OpenCode reports one aggregate percentage (an average of the per-model burn ratios), not per-model window spend, so the split across models is a heuristic; the method appears on stderr and, in JSON, as `window_method`. Without this flag, the 5-hour and weekly counts assume fresh windows, which gives an upper bound.

The `-now` columns:

- **`burn_req`**: dollars one request really uses. Measured from your own usage once a model has at least 50 requests this month; before that, the official `cost_task`. For a `[peak]` twin, the measured figure is scaled by the official peak/base price ratio, because the console does not tag tokens by regime.
- **`spent_mo`**: dollars spent this month on the model (blank if unknown). If you turned on extra usage in the console, this figure can include traffic billed to your pay-as-you-go balance, so it is then an upper bound on the allowance consumed.
- **`reqs_5h`** and **`reqs_wk`**: requests that fit in the model's 5-hour and weekly windows.
- **`reqs_mo`**: requests left in the month after what you have spent.
- **`usable`**: the smallest of those three, that is, how many requests you can make right now.
- **`limit`**: the binding limit: `5h`, `week`, `month`, `unlimited` (free models) or `unknown` (not in our plan data).

```
#name           cost_task  burn_req  spent_mo  reqs_5h  reqs_wk  reqs_mo  usable  limit     p_tok_s
GLM-5.3-Flash   $0.0019    $0.0019   $12.4     6315     15789    25052    6315    5h        96.5
Kimi K3         $0.0306    $0.0306   $13       98       245      65       65      month     71.0
MiMo V2.5       $0.0004    $0.0004   $3.1      30000    75000    142250   30000   5h        89.0
Beam Free       -          -         -         -        -        -        -       unlimited 310.0
```

Without the OpenCode key, `-now` and `-full` still run, but they assume you have
spent nothing yet, and they say so on stderr. If you cannot use the key, paste
the "usage by model" table from the OpenCode console into a text file and pass
it with `-spent <file>`. A pasted table has no request counts, so the official
per-request cost is used.

`-usage` needs the network and your key. Live allowance data is cached for 10
minutes by default. `-ttl <seconds>` changes that (`0` turns the cache off), and
`-refresh` forces an update.

```
#window  status  used  remain  resets_at                  resets_in    forecast
5h       ok      95    5       2026-11-12T17:00:00+01:00  2h           throttle=1h 51m
week     ok      50    50      2026-11-16T03:00:00+01:00  3d 12h       on pace
month    ok      9     91      2026-12-07T14:56:00+01:00  24d 23h 56m  used=54%
```

The `forecast` column projects the end of each window at the average rate
consumed so far. The window's start is inferred from its nominal length (5
hours, 7 days, 30 days) minus the time left before the reset, and the pace is a
straight-line average over what has already elapsed. Four values:

- **`used=N%`** — at this rate the window ends N% consumed. Shown while the
  projection stays under 95%. The month row spent 9% in its first 5 days;
  25 more days at that pace bring it to roughly `used=54%` — comfortable.
- **`on pace`** — the projection lands on 100% around the reset itself. The
  week row spent 50% in exactly half its 7 days, so it is heading straight for
  the reset: no throttling expected, but no headroom either.
- **`throttle=X`** — at this rate the window reaches 100% X **before** its
  reset, and requests would be throttled from then until the window ends. The
  5h row burned 95% in 3 of its 5 hours, so the last 5% is gone `1h 51m` before
  the reset and the final 1h 51m would refuse requests. A window that is
  already exhausted reads `throttle=now`.
- **`-`** — no pace signal: the window has just started (nothing has elapsed
  to average over), or its reset is already past.

The projection assumes the future matches the past: a heavy session can
exhaust a window long before its forecast, and quiet days pull the projection
down. Treat `forecast` as a trend, and use `-now` for the binding per-model
caps, which already subtract what the current windows really consumed.

## What's new (`-news`)

The plan is opaque and changes quietly: a model appears or disappears, a price
moves, a monthly budget grows, a peak-hour premium is added. `opencodable
-news` compares the plan's public data (catalog, budgets, token profiles, peak
prices, privacy) with the snapshot taken by the previous `-news` run and prints
one line per change:

```
MODEL_ADD glm-5.2 cost_task=$0.01516 plan=paid tier=unknown quality=- "GLM-5.2"
COST_UP kimi-k3.1-pro cost_task=$0.018->$0.0204 (+13.3%) tier=frontier quality=46.5 "Kimi K3.1 Pro"
TIER_UP kimi-k3.1-pro tier=high->frontier quality=44.0->46.5 "Kimi K3.1 Pro"
```

The first run only records the baseline and prints nothing. After the keyword,
the fields are space-separated `key=value` pairs and the display name comes
last, quoted, so a script can split on spaces up to the name. `cost_task` is
the official cost of one coding-agent request (the `cost_task` column).
`tier` is a coarse quality bucket from the AA Intelligence Index: `frontier`
(45 and up), `high` (35), `mid` (25), `low` below, or `unknown` when
Artificial Analysis has no score. Quality tiers are informational; without an
AA key they stay `unknown`, and previously cached scores are reused. Every
line about a model you marked with `-unavail` also carries an `unavail=yes`
field just before the quoted name, and adding or removing a model from that
list reports `UNAVAIL_ON` / `UNAVAIL_OFF`.

The changes reported are (cost lines only when the printed amounts actually
differ: a derived cost can drift ~0.1% between refreshes, which on cheap
models stays invisible at 5 decimals and is not news):

| Keyword | Meaning |
|---|---|
| `MODEL_ADD`, `MODEL_DEL` | the model joined or left the models.dev catalog |
| `PLAN_ADD`, `PLAN_DEL` | the model joined or left the plan's budget table |
| `COST_UP`, `COST_DOWN` | cost per request changed (with `price_out` when the retail output price moved too) |
| `PEAK_COST_UP`, `PEAK_COST_DOWN`, `PEAK_ON`, `PEAK_OFF` | peak-hour premium changed, appeared or disappeared |
| `PRICE_UP`, `PRICE_DOWN` | a token price moved without changing the cost per request |
| `ALLOWANCE_UP`, `ALLOWANCE_DOWN` | the monthly budget changed, for `plan=go` or `plan=go-plus` |
| `UNLIMITED_ON`, `UNLIMITED_OFF` | the model became free/unlimited, or stopped being |
| `CONTEXT_UP`, `CONTEXT_DOWN` | context window or maximum output moved (`ctx_k=old->new`, optional `out_k=old->new`) |
| `PRIVACY_CHANGE` | the privacy verdict moved (`safe`, `trains`, `unknown`) |
| `UNAVAIL_ON`, `UNAVAIL_OFF` | you added the model to, or removed it from, the `-unavail` country-availability list |
| `NAME_CHANGE` | the display name changed |
| `TIER_UP`, `TIER_DOWN` | the AA quality tier moved |

### Running `-news` from cron

```sh
# crontab: every morning at 08:00; the tool mails, so drop its stdout
0 8 * * * opencodable -news -email you@example.com,team@example.com >/dev/null
```

When `-email` is set (or `email=` in the configuration file) and the change
list is not empty, the lines are mailed through the local transport:
`sendmail -t` when available, otherwise `mail -s`. The lines are also printed,
so redirect stdout when cron would otherwise mail it a second time. Nothing is
mailed when there is nothing to report, and the first run never mails.
Diagnostic notes on stderr (a missing AA key, a suppressed mail) print only on
a terminal, so a cron run stays quiet unless something really failed.

A broken source prints `ERROR <source>: <message>` — the sign that a site or
API changed shape (or that a refresh failed and an expired cache was used) and
the code needs a tweak. To keep a persistent breakage
from paging forever, a run whose output is **only** ERROR lines is not mailed
when the previous run's output was also only ERROR lines. Recovery reports
every change accumulated since the last successful run.

The baseline lives in the cache directory (`news-state.json`); deleting it
starts over with a silent first run. `-news` uses the normal caches (24h
catalog, one-week plan snapshot), so add `-refresh` to the cron entry if you
want changes detected as soon as they appear. `-json` and `-vertical` do not
apply: `-news` is a line log. Filters (`-exclude`, `-include`, cost and quality
bounds), column selection and `-sort` are ignored too: news always covers every
model and both plans (`-plan` is not used).

## Configuration

### Keys

| Key | What it unlocks | Needed? |
|---|---|---|
| `OPENCODE_API_KEY`: your OpenCode Go key | `-now`, `-full`, `-usage`, `-window-estimate`, `-probe` | for those views |
| `AA_API_KEY`: Artificial Analysis key | Intelligence Index, AA speed, and (with a Pro key and `-aa-pro`) per-benchmark columns | recommended |

Each key is looked up in this order: an environment variable, then
`opencodable.conf`, then a dot-file in the folder you run the command from
(`.opencode-go.key` or `.artificialanalysis.key`).

Without the OpenCode key, `-now` and `-full` assume zero spending (and say so),
while `-usage` and `-probe` stop with a message. Without the Artificial Analysis
key you get a warning, and `aa_int`, the AA speed columns and the benchmark
columns stay empty. A free key fills `aa_int` and the AA speed columns; a Pro key
with `-aa-pro` also fills `term_b`, `if_b` and `aa_lcr`.

### The configuration file

`opencodable.conf` is a plain text file with one `name=value` per line. Lines
starting with `#` are comments; a comment must be on its own line.

| OS | Location |
|---|---|
| Linux | `~/.config/opencodable/opencodable.conf` (or `$XDG_CONFIG_HOME/opencodable/`) |
| macOS | `~/Library/Application Support/opencodable/opencodable.conf` |
| Windows | `%AppData%\opencodable\opencodable.conf` |

Names in upper case are keys. Names in lower case are default options, so you
can keep your usual choices there. The command line always wins.

```ini
OPENCODE_API_KEY=your-key
AA_API_KEY=your-key

# Default options
plan=go-plus
paid=yes
privacy=on
probe-max-allowance=1
# aa-pro=yes          # only with an Artificial Analysis Pro key

# -news by mail (cron): leave empty to print changes only
#email=you@example.com

# Filters and columns
exclude=grok*
unavail=crouton-alpha-free     # models that say "not available in your country"
avail=yes                      # and hide those everywhere
max-cost=0.02
min-quality=aa_int=35,lb_code=60
#cols=cost_task,p_tok_s,aa_int,swe_b
```

For a single run, `-config FILE` uses another file instead (it must exist; an
empty file drops every default). To turn a default off for one run, write
`-name=false`, for example `opencodable -paid=false`.

`opencodable -doctor` shows where each key was found (`env`, `config`, `dotfile`
or `none`), and warns about setting names it does not know, which are usually
typos.

## Options

Every option is optional, and `opencodable -h` lists them all with their
defaults. Every option except `-config` can also be set in the configuration
file, under its lower-case name.

### Views

Pick one at a time; combining two is an error. Without a view, the main table is shown.

- `-main`: the main table, with cost, budget and quality. This is the default.
- `-now`: what you can use right now, per model.
- `-full`: the main table and `-now` in one wide table.
- `-usage`: your remaining allowance in the 5-hour, weekly and monthly windows, with an end-of-window forecast at the current pace.
- `-doctor`: a coverage check: missing data per model, Arena and benchmark coverage counts, a warning for each catalog cache that is missing or older than 24 hours, a hint when a model may have an Arena entry under another name, where keys were found, typos in your configuration file. It runs no probes.
- `-news`: what changed in the plan since the previous `-news` run — models, costs, budgets, context windows, privacy, quality tier, and the country-availability list you maintain with `-unavail`. See [What's new](#whats-new-news).

### What to show, and in what order

- `-sort <key>`: `quality` (the default: the AA Intelligence Index; models without one sort last), `price` (cheapest request first), `speed` (measured speed when available, otherwise the reported one), `reqs` (most requests a month first), `usable` (most usable right now, for `-now` and `-full`), or `name`.
- `-pareto`: keep only the models that no other visible model beats on cost, speed and quality together.
- `-paid`: hide free models.
- `-privacy`: hide models that may train on your prompts, and models whose status is unknown.
- `-avail`: hide models you marked as not available in your country (see `-unavail` below).
- `-plan go|go-plus`: which plan's budgets to use. The default is `go`; Go Plus has larger budgets.
- `-provider <name>`: the models.dev provider to rank. The default is `opencode-go`, the only provider with plan (budget) data; any other name works only for the main table, and `-now`, `-full` and `-doctor` stop with an error.
- `-aa-pro`: use the Artificial Analysis Pro endpoint (needs a Pro key); fills `term_b`, `if_b` and `aa_lcr`.
- `-peak`: price DeepSeek at its peak-hour rates everywhere, without the separate `[peak]` rows.

### Filters

- `-exclude <patterns>`: hide models whose ID or name matches. Separate patterns with commas. Matching ignores case; `*` stands for any run of characters and `?` for one character. A plain word matches anywhere, so `-exclude grok` hides every Grok model.
- `-include <patterns>`: show only the models that match.
- Bare arguments: `opencodable gem qwen` is shorthand for `-include gem,qwen` —
  an OR grep over the model ID and name, case-insensitive, same matching as
  `-exclude`. Arguments merge with `-include` when both are given.
- `-unavail <patterns>`: mark the models that refuse to serve your account — the API answers "this model is not available in your country". Same matching as `-exclude`. Marked models keep showing with `avail=no` until you add `-avail` (which is also a config-file default, so the marker survives cron runs). `-news` reports the marking and its notices carry `unavail=yes`.
- `-max-cost <usd>`: hide models whose estimated cost per request is higher.
- `-min-speed <tok/s>`: hide slower models (measured speed when available, otherwise the reported one).
- `-min-quality <metric>=<score>,...`: hide models below a score, for example `aa_int=40,swe_b=30`; a model must meet every bound. The metric names are column titles; `aa_code`, `aa_math` and `code_b` are no longer published, and `term_b`, `if_b` and `aa_lcr` need a Pro key. A bare number (e.g. `-min-quality 40`) applies to the composite quality score — the AA Intelligence Index (`aa_int`), the same metric `-sort quality` uses by default.
- `-missing keep|drop`: what to do with a model that has no value for a filtered metric. `keep` (the default) keeps it; `drop` removes it.

Filters work in every view, with one exception: `-now` loads no benchmark data, so
it ignores the quality bounds and says so on stderr.

### Column flags

- `-cols <titles>`: show only these columns, comma-separated; repeatable. `name` is always shown.
- `-excols <titles>`: hide these columns, comma-separated; repeatable.
- `-l`: add a legend that explains each column.

### Output flags

- `-json`: machine-readable output. Keys are the column titles.
- `-nohead`: leave out the header row.
- `-vertical`: one model per block of `name: value` lines. Easier with a screen reader, and easy to search with `grep`.

### Allowance flags

- `-window-estimate`: estimate what you have used in the current windows (see [Your allowance](#your-allowance)).
- `-spent <file>`: use a pasted console table instead of fetching your spending. The file holds the console's "usage by model" rows — each line starts with the model ID or display name and ends with its `$cost` (tab- or multi-space-separated; `#` comments allowed).
- `-ttl <seconds>`: how long live allowance data stays cached (default 600; `0` turns caching off).
- `-plan-ttl <seconds>`: how long the refreshed plan snapshot stays valid (default one week).
- `-refresh`: ignore the caches and fetch everything again. With `-offline`, `-offline` wins: a cached copy is served and nothing is fetched.
- `-offline`: use only what is cached, with no network. `-usage` refuses this, and `-now` then assumes no spending unless you pass `-spent`.

### Measurement flags

- `-probe`: measure every model's speed on your subscription. This spends allowance. Results are kept for 24 hours.
- `-probe-max-allowance <usd>`: stop a `-probe` run once this much allowance has been spent.
- `-probe-model <id>`: measure one model and print the details as JSON. The ID is the `id` field of `-json` (for example `kimi-k3.1-pro`).

### Settings

- `-config <file>`: use this configuration file for the run.
- `-email <addresses>`: mail `-news` changes to these comma-separated addresses, through `sendmail` or `mail`. Empty prints only. Nothing is mailed when there is nothing to report.
- `-name=false`: turn off a default that your configuration file sets to yes.

## Columns

`-json` keys are the column titles below, without the leading `#`. JSON adds
`id` (the model's catalog ID) and `unlimited` (true for free models). `-now`
and `-full` add `known` (false when the plan snapshot has no entry for the
model), `spent_known` (false when spending was assumed to be zero),
`window_estimate` (true when window spend was estimated) and `window_method`
(how it was estimated: `full`, `proportional` or `ledger`). Missing numbers
become 0. The exact contract is in [TITLES.md](TITLES.md).

| Column | Meaning |
|---|---|
| `#name` | model name |
| `cost_tok` | retail price per million output tokens |
| `cost_task` | estimated cost of one typical coding-agent request |
| `allowance` | your monthly credit budget for the model (`unlimited` for free models) |
| `r_quota` | roughly how many requests that budget covers each month |
| `tok_s`, `ttft_s` | output speed (tokens per second) and wait before the first word, as reported by Artificial Analysis for other hosts |
| `p_tok_s`, `p_ttft_s` | the same two, measured on your own subscription with `-probe` |
| `aa_int` | Artificial Analysis Intelligence Index, 0 to 100 |
| `aa_code`, `aa_math`, `code_b` | deprecated: AA no longer publishes Coding, Math or LiveCodeBench scores, so these stay empty |
| `term_b`, `if_b`, `aa_lcr` | Terminal-Bench, IFBench and AA-LCR pass rates; need a Pro key with `-aa-pro` |
| `swe_b` | percent of real GitHub issues solved in SWE-bench Verified (best recorded run) |
| `lb_agent`, `lb_code` | LiveBench scores, 0 to 100, for long agentic tasks and for coding |
| `elo`, `btr` | Arena ratings: `elo` from a daily snapshot of the Arena text leaderboard, `btr` from the official Arena dataset. Only models on those leaderboards have a value. |
| `avail` | `no` = you marked the model as refusing to serve your country (`-unavail`); `-avail` masks those rows. `yes` otherwise. |
| `pareto` | `yes` when no other visible model beats it on cost, speed and quality together |
| `src` | `aa:<effort>` when the speed comes from a reasoning-effort variant of the model |
| `privacy` | `safe`, `trains` or `unknown` (see [Reading the table](#reading-the-table)) |
| `ctx_k`, `out_k` | context window and maximum output, in thousands of tokens |

`-now` adds `burn_req`, `spent_mo`, `reqs_5h`, `reqs_wk`, `reqs_mo`, `usable`
and `limit` (see [Your allowance](#your-allowance)). `-full` shows the main
columns followed by these, 34 in total, so use `-cols` to narrow it down. In
`-full`, `r_quota` is the full-month figure and `reqs_mo` is what remains.

Choose columns with `-cols` or `-excols` (both repeatable). The order always
follows the view. A column name that exists in another view is silently
ignored, so one preset in your configuration file works in every view. A name
that exists nowhere is an error.

## Output for scripts

- **In a terminal** you get an aligned table. **Piped or redirected**, you get tab-separated values: one row per model, one tab between fields, an empty field for missing data, and a header line that starts with `#name`.
- **JSON** with `-json`, for example `opencodable -json | jq -r '.[] | select(.pareto) | .name'`. It works in every table view (`-news` is a line log). Flags that read `yes`/empty in the table (`pareto`, `unlimited`, `known`, `spent_known`, `window_estimate`) are JSON booleans, and missing numbers become 0.
- **Two columns without a header:** `opencodable -pareto -paid -nohead -cols name,r_quota`.
- **Legends** are added only with `-l`, so parsing stays simple.
- Since `v1.0.0` the output contract is frozen: column titles never change; new columns are only ever appended. [TITLES.md](TITLES.md) is the contract.

## Measured speed (probes)

Speeds reported by public sites are measured on their own servers. `-probe`
measures your own subscription instead: it sends one short, fixed coding prompt
to each model and times the answer. A longer prompt is used for models that
answer too quickly to time reliably.

- **Cost**: about one cent per model. In our last run, 29 models cost about $0.34 in total. `-probe-max-allowance 0.50` stops a run once half a dollar has been spent.
- **Caching**: results are kept for 24 hours. `-refresh` measures again, which spends allowance again.
- **Trust**: a measurement that is too short to time, or implausibly fast, is marked `suspect` and left out of the speed rankings. `-probe-model` shows the raw numbers.
- **Thinking models** take time before their first visible word. `ttft_s` and `p_ttft_s` include that thinking time, so some models wait tens of seconds and then stream quickly.

`-probe-model` prints the full details of one measurement:

```json
{
  "model_id": "kimi-k3.1-pro",
  "tok_s": 72.1,
  "ttft_s": 2.31,
  "e2e_s": 8.05,
  "window_s": 5.7,
  "prompt_tokens": 104,
  "output_tokens": 411,
  "reasoning_tokens": 96,
  "cached_tokens": 0,
  "allowance_burned": 0.0184,
  "list_cost": 0.0046
}
```

## Things that surprise people

- **Price per request is not the whole story.** Budgets differ a lot between models. In the same table, `r_quota` ranged from a few hundred to a few hundred thousand requests a month. Look at `r_quota` and `usable` as well as the price.
- **Cheap can mean less private.** Contributor models (`trains`) are often much cheaper per request, because the provider may use your requests for training. `-privacy` hides them, along with models whose status is unknown.
- **Public speed numbers may not match yours.** Routing can differ by model and by time of day. `-probe` is the only way to know your own speed.

## Data sources

| Source | What it provides | Key |
|---|---|---|
| [models.dev](https://models.dev) | the model catalog: prices and context sizes | none |
| [OpenCode Go](https://opencode.ai/v2/docs/console/go/) | plan budgets, cost per request, peak prices, privacy | none (refreshed from the docs weekly; a built-in snapshot is the fallback) |
| [Artificial Analysis](https://artificialanalysis.ai) | Intelligence Index and reported speed (free key); per-benchmark scores with a Pro key and `-aa-pro` | free or Pro key |
| [LiveBench](https://livebench.ai) | agentic and coding scores (pinned release) | none |
| [SWE-bench Verified](https://www.swebench.com/) | percent of GitHub issues solved | none |
| Arena text leaderboard, [daily snapshot](https://github.com/oolong-tea-2026/arena-ai-leaderboards) (third-party mirror, MIT) | `elo` | none |
| [Arena leaderboard dataset](https://huggingface.co/datasets/lmarena-ai/leaderboard-dataset) (CC-BY-4.0) | `btr` | none |
| OpenCode console and usage endpoints | your spending and allowance windows | your OpenCode Go key |
| Your subscription (probe) | your measured speed and allowance per request | your OpenCode Go key |

The plan data (budgets, per-request token profiles and peak prices) is
refreshed from OpenCode's public documentation and models endpoint once a week
(`-plan-ttl` seconds; `-refresh` forces it). Every refresh passes sanity gates
— prices cross-checked against models.dev, budgets against the docs' own
request estimates, changes capped against the previous snapshot — and a
rejected scrape falls back to the snapshot built into the program. `-doctor`
shows which source is active (`live (date)` or `builtin (date)`). Privacy
flags stay in the built-in snapshot.

## Keys and privacy

- Each key is sent only to the service it belongs to: the OpenCode key to OpenCode, the Artificial Analysis key to artificialanalysis.ai. Keys are never printed; `-doctor` only shows where each one was found.
- Fetched data and results are cached in your user cache folder (`~/.cache/opencodable` on Linux, `~/Library/Caches/opencodable` on macOS). On Linux and macOS, the folder is readable only by you.
- A probe sends one short coding prompt through your subscription, and nothing else of yours.

## How it works

- **Catalog and prices** come from models.dev, the same catalog OpenCode uses.
- **Your plan** comes from OpenCode's public Go plan data, refreshed weekly and validated before use, with the built-in snapshot as fallback.
- **Benchmarks** come from the public sources listed above, matched to your models by name. A built-in alias table handles common naming differences, such as `mimo-v2.5` and `mimo-v2-5-0424`.
- **Caching**: catalog and benchmark data is kept for 24 hours. When a refresh fails, the old copy is used silently, and `-doctor` warns about copies older than 24 hours. Live allowance and spending data is kept for `-ttl` seconds (10 minutes by default); when a refresh fails, the old copy is used with a warning that gives its age.
- **Trust**: a speed measurement that is too short to time, or implausibly fast, is flagged rather than ranked. Estimates say which method produced them.
- **Dependencies**: the program uses only Go's standard library.

## Possible enhancements

Ideas under consideration — no promises, no timeline.

- Measured (not estimated) per-model 5h/weekly spend — blocked on the
  console API, which serves period totals only (verified Oct 2026: date
  params are ignored or rejected)
- Multi-provider comparison (`-provider any`)
- Recoding in Rust with same functionalities

## Contributing

The interesting places to contribute: `internal/normalize/normalize.go` (name
matching and the alias table), `internal/goplan/goplan.go` (subscription
snapshot — update when OpenCode changes plans), `internal/bench/` (new
benchmark feeds). Any output change must respect [TITLES.md](TITLES.md).

Before sending a change, `gofmt -l .`, `go vet ./...` and `go test ./... -count=1`
should all come back clean. The architecture and the project rules are in
[AGENTS.md](AGENTS.md).

## License

[MIT](LICENSE) © Colas Nahaboo 2026. https://github.com/ColasNahaboo/opencodable

## AI Co-Design Disclosure

![Co-Designed with AI](https://img.shields.io/badge/Co--Designed%20with-AI-blueviolet?style=flat-square&logo=openai)

This repository is developed by me, a human hobbyist in my personal time, acting as a project manager and tech lead of a team of various AI agents whose contributions are committed under their model name.

## History

Version v1.1.2-dev.2 2026-12-03.
See [HISTORY.md](HISTORY.md).
