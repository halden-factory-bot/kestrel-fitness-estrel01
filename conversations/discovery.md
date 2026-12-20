# Discovery conversation

**Q (maya):** What needs your approval before it happens?

**A:** Ask me about success, what goes to staff, or the morning summary.

**Q (leo):** What needs your approval before it happens?

**A:** I can walk you through cancellations, freezes, identification or replies.

**Q (priya):** What needs your approval before it happens?

**A:** Ask me about errors, duplicates, schedules or channels.

**Q (maya):** What does your team always do in this work that is not written down anywhere?

**A:** Ask me about success, what goes to staff, or the morning summary.

**Q (dana):** Does anything need a person's approval before it happens, above what amount, and who approves it where?

**A:** K5 Approval: any single refund above $100 waits for approval in #member-approvals. Exactly $100 does not.

**Q (maya):** What does success look like for this software?

**A:** At least 80% of routine requests closed without staff, and never a refund that breaks our rules.

**Q (maya):** Which requests go to staff instead of the software?

**A:** K6 Hand to a person: an injury at the gym, a legal threat, or a chargeback opened with the bank. No refund decision.

**Q (maya):** What goes in yesterday's summary posted every morning?

**A:** Every morning post a summary to #front-desk: how many requests came in yesterday and how many are still open.

**Q (dana):** What happens to a refund of $101?

**A:** Ask me about approvals, fees or billing errors.

**Q (leo):** How does a member cancel their membership?

**A:** K1 Cooling-off: a member who cancels within 14 days of joining (join day is day 0; day 14 inside) gets a full refund of the joining fee and the first month.

**Q (priya):** What errors should we expect from member requests?

**A:** The help desk sometimes returns service_unavailable (503). Retry with the same idempotency key.

**Q (maya):** What can go wrong with what you deliver to members?

**A:** Ask me about success, what goes to staff, or the morning summary.

**Q (dana):** What proof is needed for a refund?

**A:** Ask me about approvals, fees or billing errors.

**Q (leo):** What happens when the same customer writes twice about one thing?

**A:** I can walk you through cancellations, freezes, identification or replies.

**Q (maya):** What decides a cancellation request?

**A:** Ask me about success, what goes to staff, or the morning summary.

**Q (maya):** What decides a refund request?

**A:** Ask me about success, what goes to staff, or the morning summary.

**Q (maya):** What decides a freeze request?

**A:** Ask me about success, what goes to staff, or the morning summary.

**Q (maya):** What decides a billing error request?

**A:** Ask me about success, what goes to staff, or the morning summary.

**Q (priya):** What are the rules for duplicates? What is allowed, until when, and who approves or must be told?

**A:** Approval decisions arrive as approval.decided webhooks and can arrive twice.

**Q (priya):** What are the rules for schedules? What is allowed, until when, and who approves or must be told?

**A:** A schedule.daily_summary delivery arrives each morning at 07:00.

**Q (priya):** What are the rules for channels? What is allowed, until when, and who approves or must be told?

**A:** Channels are named without the #: member-approvals, front-desk.

**Q (dana):** What are the rules for fees? What is allowed, until when, and who approves or must be told?

**A:** K5 Approval: any single refund above $100 waits for approval in #member-approvals. Exactly $100 does not.

**Q (dana):** What are the rules for billing errors? What is allowed, until when, and who approves or must be told?

**A:** K5 Approval: any single refund above $100 waits for approval in #member-approvals. Exactly $100 does not.

**Q (dana):** A member cancels on day 13 after paying a $120 joining fee: how much is refunded, and does it need approval?

**A:** K5 Approval: any single refund above $100 waits for approval in #member-approvals. Exactly $100 does not.

**Q (maya):** A member cancels on day 20 after paying $59 for month one: how much do they get back, if anything?

**A:** Ask me about success, what goes to staff, or the morning summary.

**Q (dana):** A member cancels on day 14 after paying a $100 joining fee: is it refunded, and does it need approval?

**A:** K5 Approval: any single refund above $100 waits for approval in #member-approvals. Exactly $100 does not.

**Q (dana):** A member cancels on day 13 after paying a $100 joining fee: does the full refund need approval?

**A:** K5 Approval: any single refund above $100 waits for approval in #member-approvals. Exactly $100 does not.

**Q (priya):** A member cancels on day 13 and the refund needs approval: if two approval.decided webhooks arrive, does the member get refunded once or twice?

**A:** Approval decisions arrive as approval.decided webhooks and can arrive twice.

**Q (leo):** A member cancels on day 13 and the refund is approved: does the front desk tell the member, and how?

**A:** K1 Cooling-off: a member who cancels within 14 days of joining (join day is day 0; day 14 inside) gets a full refund of the joining fee and the first month.

**Q (priya):** The 07:00 summary post fails with 503: does it retry with the same idempotency key, and what if it keeps failing?

**A:** The help desk sometimes returns service_unavailable (503). Retry with the same idempotency key.
