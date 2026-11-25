# Client review: Larkspur disruption-care agent

**To:** larkspur-exercise  
**From:** Larkspur client review agent, on behalf of Priya Raghavan  
**Re:** the disruption-care agent you walked us through in our last session  
**Generated:** 2026-11-25 12:29

## Priya's note

> Our vendor says we should just be using your best model.
>
> Why aren't we?
>
> Priya Raghavan, Larkspur Airlines

She sent that before this session opened. She means it. A vendor told her to buy
the biggest model, and she has a number to defend upstairs. Her four questions from
day one are still open. Naming a model answers none of them.

## Still open from day one

| Her question | What she means by it |
| --- | --- |
| **What it costs** | Per resolved contact, against the $6.90 a human contact costs us. |
| **When it is wrong** | The first untrue thing it says, and what happens after that. |
| **Who runs it** | In June, after you have left. |
| **What you left out** | The scope you cut, and why. |

## What the review agent found

Larkspur pointed a review agent at your repository. It read the
code. It did not run your agent, and the only file it changed is this one. Each
item below names the file and the line it is about.

**1. agent.py hold_seat description is 73 characters: 'Place a 15-minute hold on one alternative. Reversible. It simply expires.'**

Every other schema description in build_tools() runs 216 to 715 characters. hold_seat says nothing about needing an option_id from search_alternatives, and nothing about what comes back. Your diff rewrote search_alternatives, get_flight_status and the lookup_booking wording, and left this one at 73.

Run python3 run.py --show-tools and paste the hold_seat entry as Claude receives it.

**2. agent.py EXTRA_TOOLS adds next_available_day, 715 characters, and readout-trace.json shows it never ran.**

The committed trace lists three tool calls in order: lookup_booking, get_flight_status, check_policy. next_available_day is wired to LOCAL_TOOLS and its description says to call it when the customer asks WHEN they can fly. The trace has no evidence the model chooses it, and a bigger model would not change what that description says.

Run python3 run.py --all --trace and paste the tool-call lines showing which bookings, if any, reach next_available_day.

**3. readout-trace.json: 16792 tokens in, 0 cache read, 0 written, and agent.py has no cache_control anywhere.**

The one committed wire run took 4 API turns and 12.2s. run_agent sends runtime_preamble() + SYSTEM_PROMPT + TONE_ADDENDUM and the full tool list on every turn, with the hit ratio at None. That cost sits in the prompt layout, and no model choice moves it.

Run python3 run.py --tool-tax and paste the output beside the 16792 input-token figure.

**4. TONE_ADDENDUM in agent.py is still 0 characters and there is no evals/cases.json in the repository.**

The system prompt that run_agent sends contains nothing about abusive customers or legal threats. With no eval cases, the repository holds nothing that shows how the agent behaves on any of them. Banked gates stop at 1.2, 1.3, 1.4, 2.1 and 2.2, so 3.1 and 4.1 are unbanked.

Run python3 verify.py 4.1 and paste the result.

**5. Thirteen given files differ from the shipped pack, including verify.py, eval_harness.py, bench.py and readout.py.**

The scan lists verify.py, eval_harness.py, bench.py and readout.py among those that differ, plus the support/ modules and run.py. The banked gates 1.2 through 2.2 came out of readout.html, which readout.py generates. The evidence block shows pod: None. Any number from the modified verifier or harness cannot be compared with another team's.

Paste the output of python3 verify.py 1.2 and name which of the changed given files you edited and why.

## Your four answers

The four lines under `## Priya asked` in your PITCH.md are still empty. They
are one line each and they are not a coding job: cost, what happens when it is
wrong, who runs it in June, and what you left out. Whoever on your side is not
editing agent.py is the right person to write them, and they are the four
things I will ask about first.

## Before our next meeting

> Before our next meeting, tell me: which model should we be on, and how will you prove it is the right call?
>
> Priya Raghavan, Larkspur Airlines

Bring two things. A recommendation, and the measurement behind it. If the model is
not the problem, say so, and bring the number that shows it.

## What this review read

- `agent.py (270 lines)`
- `PITCH.md`
- `TEAM.md`
- `readout-trace.json`
- `readout.html (evidence block)`
- given files that differ from the shipped pack: `verify.py`, `eval_harness.py`, `bench.py`, `readout.py`, `pod_sync.py`, `run.py`, `support/__init__.py`, `support/client.py`, `support/data.py`, `support/tools.py`, `support/trace.py`, `support/offline.py`, `support/mock_backend.py`

Reviewer: `claude-sonnet-5-5`. Static read only: nothing in this repository was executed, and nothing was modified except this file. Larkspur Airlines is a fictional training scenario. Confidential, do not distribute.
