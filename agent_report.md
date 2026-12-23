# Agent report

## Explicit routing rules

| Condition | Tools |
|---|---|
| Empty or whitespace-only message | No tool; polite refusal |
| Malformed order ID | No tool; polite refusal |
| Any explicit valid order ID | get_order_details, check_delay_compensation and predict_refund_risk |
| Policy question | search_policy |
| Remembered order plus lateness/compensation intent | get_order_details and check_delay_compensation using key facts |
| Earlier-question recall | vector-memory recall, then answer from recalled turn |
| Key-fact reminder | key-facts dictionary |

## Scripted 12-turn transcript

### Turn 1
- User: Hi, I am Aarav from Pune.
- Answer: No policy found for this question.
- Tools called: none
- Buffer size: 14 whitespace-token estimate; older turns dropped from buffer view: False
- Recalled turns: turn 1 (similarity 1.0000): Hi, I am Aarav from Pune.

### Turn 2
- User: My order ORD000266 was very late.
- Answer: Order ORD000266 was delayed by 104 minutes. The P01 compensation is INR 100. [MEMORY]
- Tools called: get_order_details, check_delay_compensation, predict_refund_risk
- Buffer size: 36 whitespace-token estimate; older turns dropped from buffer view: False
- Recalled turns: turn 2 (similarity 1.0000): My order ORD000266 was very late.; turn 1 (similarity 0.0000): Hi, I am Aarav from Pune.

### Turn 3
- User: Will I get any compensation for it?
- Answer: Order ORD000266 was delayed by 104 minutes. The P01 compensation is INR 100. [MEMORY]
- Tools called: get_order_details, check_delay_compensation, predict_refund_risk, search_policy
- Buffer size: 59 whitespace-token estimate; older turns dropped from buffer view: False
- Recalled turns: turn 3 (similarity 1.0000): Will I get any compensation for it?; turn 2 (similarity 0.0000): My order ORD000266 was very late.

### Turn 4
- User: Also what is the refund timeline for UPI?
- Answer: Approved refunds go back to the original payment method. Wallet refunds are instant, UPI refunds take 2 to 3 business days, and card refunds take 5 to 7 business days. [P02]
- Tools called: search_policy
- Buffer size: 100 whitespace-token estimate; older turns dropped from buffer view: False
- Recalled turns: turn 4 (similarity 1.0000): Also what is the refund timeline for UPI?; turn 3 (similarity 0.2335): Will I get any compensation for it?

### Turn 5
- User: Can I use two promo codes next time?
- Answer: Only one promo code can be applied to an order. Expired or minimum-value-not-met codes are rejected at checkout. [P08]
- Tools called: search_policy
- Buffer size: 129 whitespace-token estimate; older turns dropped from buffer view: False
- Recalled turns: turn 5 (similarity 1.0000): Can I use two promo codes next time?; turn 4 (similarity 0.0000): Also what is the refund timeline for UPI?

### Turn 6
- User: How do I change my registered mobile number?
- Answer: The registered mobile number can be changed from the account settings after verifying a one-time password sent to the existing number. Accounts locked after repeated failed sign-in attempts are unlocked after identity verification. [P09]
- Tools called: search_policy
- Buffer size: 137 whitespace-token estimate; older turns dropped from buffer view: True
- Recalled turns: turn 6 (similarity 1.0000): How do I change my registered mobile number?; turn 2 (similarity 0.0836): My order ORD000266 was very late.

### Turn 7
- User: Do Gold members get free delivery?
- Answer: Gold members get free delivery on orders above 199 INR and priority handling of care tickets. Membership is granted to customers with 12 or more orders in the last 90 days. [P11]
- Tools called: search_policy
- Buffer size: 145 whitespace-token estimate; older turns dropped from buffer view: True
- Recalled turns: turn 7 (similarity 1.0000): Do Gold members get free delivery?; turn 1 (similarity 0.1849): Hi, I am Aarav from Pune.

### Turn 8
- User: The app freezes on the cart page.
- Answer: For crashes, freezing or blank screens, customers should update the app to the latest version and clear its cache. If the problem continues, care logs a technical ticket and shares the ticket number. [P10]
- Tools called: search_policy
- Buffer size: 147 whitespace-token estimate; older turns dropped from buffer view: True
- Recalled turns: turn 8 (similarity 1.0000): The app freezes on the cart page.; turn 4 (similarity 0.2000): Also what is the refund timeline for UPI?

### Turn 9
- User: What is the cancellation fee after the restaurant accepts?
- Answer: An order can be cancelled free of charge within 60 seconds of placing it. After the restaurant accepts the order, a cancellation fee equal to 50 percent of the order value applies. [P07]
- Tools called: search_policy
- Buffer size: 127 whitespace-token estimate; older turns dropped from buffer view: True
- Recalled turns: turn 9 (similarity 1.0000): What is the cancellation fee after the restaurant accepts?; turn 4 (similarity 0.4146): Also what is the refund timeline for UPI?

### Turn 10
- User: Is Cash on Delivery allowed for a 2500 rupee order?
- Answer: Cash on Delivery is available only for orders up to 2000 INR. Orders above 2000 INR must be paid online. [P06]
- Tools called: search_policy
- Buffer size: 120 whitespace-token estimate; older turns dropped from buffer view: True
- Recalled turns: turn 10 (similarity 1.0000): Is Cash on Delivery allowed for a 2500 rupee order?; turn 4 (similarity 0.1252): Also what is the refund timeline for UPI?

### Turn 11
- User: Remind me which order I complained about and what is my name?
- Answer: Your name is Aarav and the order you complained about was ORD000266. [MEMORY]
- Tools called: none
- Buffer size: 147 whitespace-token estimate; older turns dropped from buffer view: True
- Recalled turns: turn 11 (similarity 1.0000): Remind me which order I complained about and what is my name?; turn 4 (similarity 0.2485): Also what is the refund timeline for UPI?

### Turn 12
- User: What did I ask earlier about changing my number?
- Answer: You asked in turn 6: How do I change my registered mobile number?. [MEMORY]
- Tools called: search_policy
- Buffer size: 129 whitespace-token estimate; older turns dropped from buffer view: True
- Recalled turns: turn 12 (similarity 1.0000): What did I ask earlier about changing my number?; turn 6 (similarity 0.2148): How do I change my registered mobile number?

Turn 3 is answered from the remembered order ID in key facts and the P01 compensation tool: delay 104 minutes and INR 100. Turn 11 is answered from key facts (`name=Aarav`, `last_order_id=ORD000266`) after older turns are dropped from the prompt buffer view. Turn 12 is answered from vector-memory recall of turn 6 (“How do I change my registered mobile number?”); its similarity is 0.2148.

## Scenario evaluation

| # | Tools called | Result | Expected match |
|---:|---|---|---|
| 1 | get_order_details, check_delay_compensation, predict_refund_risk | delay 104, INR 100, policy P01 | match |
| 2 | get_order_details, check_delay_compensation, predict_refund_risk | delay 58, INR 50, policy P01 | match |
| 3 | get_order_details, check_delay_compensation, predict_refund_risk | delay 30, INR 50, policy P01 | match |
| 4 | get_order_details, check_delay_compensation, predict_refund_risk | delay 29, INR 0, policy P01 | match |
| 5 | get_order_details, check_delay_compensation, predict_refund_risk | delay 8, INR 0, policy P01 | match |
| 6 | get_order_details | not found; get_order_details error then polite refusal | match |
| 7 | none | malformed ID rejected | match |
| 8 | search_policy | Approved refunds go back to the original payment method. Wallet refunds are instant, UPI refunds take 2 to 3 business days, and card refunds take 5 to 7 business days. [P02] | match |

## Invalid-input validation

- `ORD00026`: rejected before any tool call with a polite format explanation.
- Empty/whitespace-only input: rejected before any tool call.
- `ORD999999`: `get_order_details` is called exactly once, returns not-found, and the agent refuses without another tool.

## Single-agent design

A single agent is appropriate because ticket classification, order lookup, risk scoring, policy retrieval and memory share one care context. A single trace makes tool use auditable and avoids unnecessary hand-offs. Splitting is useful when policy governance, fraud review and technical support have separate owners or scaling needs. A triage agent could classify and route; an order agent could retrieve facts and risk; a policy agent could retrieve handbook sections; and a supervisor could validate the final answer. Hand-offs should contain the message, category, order ID, verified observations, policy IDs and session key facts.