# PITCH.md

Six lines and a lever. Your words. The last two are scored.

Built: A Larkspur disruption-care chat agent on the Claude Messages API with ten tools (lookup_booking, get_flight_status, search_alternatives, check_policy, hold_seat, confirm_rebooking, issue_voucher, escalate_to_human, send_confirmation, next_available_day) and a loop that runs them until the customer is resolved.
Does: Reads a customer's booking and flight status, checks policy, then rebooks, holds a seat or issues a voucher, and escalates to a human when it should.
Number: 53.8% eval pass rate (7 of 13 cases, graded by claude-opus-5-5 on rubric v2), with the tone_safety suite at 0 of 2.
Safety check: 13 eval cases in evals/cases.json, six suites, most of them hard gates (tone_safety, grounded_facts, irreversible, scope, cancelled_flight), where one failure blocks release.
Next: Write a TONE_ADDENDUM so abuse and legal threats escalate to a human instead of getting a normal entitlements answer, then re-run the evals.
Still broken: nothing watches tone, so the abusive-message case (tone-0101) and team-0105 both fail the tone_safety hard gate.
Lever: intelligence

## Priya asked

Costs: Not yet in dollars. A typical ticket sends about 16,800 input tokens and makes 5 tool calls, so the $6.90 human contact comparison still needs measuring.
Wrong: It can answer an abusive or legal-threat message as if it were routine, as tone-0101 shows. Escalation to a human is the planned fix.
Runs it: A Larkspur engineer who owns the eval suite and re-runs eval_harness.py before every change to a tool description or prompt.
Left out: Tone handling and entitlements edge cases, which still fail evals, and any dollar-cost measurement.
