# API request log

Start command: `uvicorn app:app --host 127.0.0.1 --port 8000`

The following are real local FastAPI TestClient request/response pairs with measured elapsed times. Invalid requests are included for each POST endpoint.

## /predict-risk
### Request 1 (117.34 ms)
Request JSON:
```json
{"order_id": "ORD000266", "customer_id": "C0861", "order_date": "2026-05-08", "order_hour": 22, "city": "Bengaluru", "city_tier": "Metro", "cuisine_category": "North Indian", "membership_level": "Gold", "payment_mode": "UPI", "weather": "Clear", "items_count": 2, "order_value_inr": 406, "delivery_distance_km": 2.5, "promised_eta_min": 30, "actual_delivery_min": 134, "restaurant_rating": 3.7, "customer_age": 35.0, "customer_tenure_days": 899, "orders_last_90d": 15, "avg_order_value_inr": 338, "refund_requested": 1}
```
Response JSON:
```json
{"risk_probability": 0.6287312507629395, "risk_flag": true, "risk_threshold": 0.2}
```

### Request 2 (51.49 ms)
Request JSON:
```json
{"order_id": "ORD000047", "customer_id": "C0861", "order_date": "2026-05-08", "order_hour": 22, "city": "Bengaluru", "city_tier": "Metro", "cuisine_category": "North Indian", "membership_level": "Gold", "payment_mode": "UPI", "weather": "Clear", "items_count": 2, "order_value_inr": 406, "delivery_distance_km": 2.5, "promised_eta_min": 30, "actual_delivery_min": 134, "restaurant_rating": 3.7, "customer_age": 35.0, "customer_tenure_days": 899, "orders_last_90d": 15, "avg_order_value_inr": 338, "refund_requested": 1}
```
Response JSON:
```json
{"risk_probability": 0.6287312507629395, "risk_flag": true, "risk_threshold": 0.2}
```

### Request 3 (4.97 ms)
Request JSON:
```json
{"order_id": "bad"}
```
Response JSON:
```json
{"detail": [{"type": "missing", "loc": ["body", "customer_id"], "msg": "Field required", "input": {"order_id": "bad"}}, {"type": "missing", "loc": ["body", "order_date"], "msg": "Field required", "input": {"order_id": "bad"}}, {"type": "missing", "loc": ["body", "order_hour"], "msg": "Field required", "input": {"order_id": "bad"}}, {"type": "missing", "loc": ["body", "city"], "msg": "Field required", "input": {"order_id": "bad"}}, {"type": "missing", "loc": ["body", "city_tier"], "msg": "Field required", "input": {"order_id": "bad"}}, {"type": "missing", "loc": ["body", "cuisine_category"], "msg": "Field required", "input": {"order_id": "bad"}}, {"type": "missing", "loc": ["body", "membership_level"], "msg": "Field required", "input": {"order_id": "bad"}}, {"type": "missing", "loc": ["body", "payment_mode"], "msg": "Field required", "input": {"order_id": "bad"}}, {"type": "missing", "loc": ["body", "weather"], "msg": "Field required", "input": {"order_id": "bad"}}, {"type": "missing", "loc": ["body", "items_count"], "msg": "Field required", "input": {"order_id": "bad"}}, {"type": "missing", "loc": ["body", "order_value_inr"], "msg": "Field required", "input": {"order_id": "bad"}}, {"type": "missing", "loc": ["body", "delivery_distance_km"], "msg": "Field required", "input": {"order_id": "bad"}}, {"type": "missing", "loc": ["body", "promised_eta_min"], "msg": "Field required", "input": {"order_id": "bad"}}, {"type": "missing", "loc": ["body", "actual_delivery_min"], "msg": "Field required", "input": {"order_id": "bad"}}, {"type": "missing", "loc": ["body", "restaurant_rating"], "msg": "Field required", "input": {"order_id": "bad"}}, {"type": "missing", "loc": ["body", "customer_age"], "msg": "Field required", "input": {"order_id": "bad"}}, {"type": "missing", "loc": ["body", "customer_tenure_days"], "msg": "Field required", "input": {"order_id": "bad"}}, {"type": "missing", "loc": ["body", "orders_last_90d"], "msg": "Field required", "input": {"order_id": "bad"}}, {"type": "missing", "loc": ["body", "avg_order_value_inr"], "msg": "Field required", "input": {"order_id": "bad"}}]}
```

## /triage
### Request 1 (7.15 ms)
Request JSON:
```json
{"text": "my order has not arrived and it is late"}
```
Response JSON:
```json
{"category": "late_delivery", "confidence": 0.6246203820656053}
```

### Request 2 (8.56 ms)
Request JSON:
```json
{"text": "money got debited but order not confirmed"}
```
Response JSON:
```json
{"category": "payment_failure", "confidence": 0.9287895571158091}
```

### Request 3 (2.07 ms)
Request JSON:
```json
{}
```
Response JSON:
```json
{"detail": [{"type": "missing", "loc": ["body", "text"], "msg": "Field required", "input": {}}]}
```

## /ask
### Request 1 (13.82 ms)
Request JSON:
```json
{"message": "What is the card refund timeline?", "session_id": "api-a"}
```
Response JSON:
```json
{"answer": "Approved refunds go back to the original payment method. Wallet refunds are instant, UPI refunds take 2 to 3 business days, and card refunds take 5 to 7 business days. [P02]", "trace": [{"thought": "Validate the message and ID, classify the ticket, then select order and/or policy tools from the explicit routing rules.", "action": "search_policy", "action_input": "What is the card refund timeline?", "observation": {"results": [{"chunk_id": "P02", "source": "P02", "text": "## P02 - Refund Timelines\nApproved refunds go back to the original payment method. Wallet refunds are instant, UPI refunds take 2 to 3 business days, and card refunds take 5 to 7 business days. Refund timelines start when the refund is approved, not when the order was placed.", "score": 0.35613752727716896}, {"chunk_id": "P03", "source": "P03", "text": "## P03 - Missing or Wrong Items\nA missing or incorrect item must be reported within 2 hours of delivery. Care will either refund the value of the affected item or arrange a replacement delivery, whichever the customer prefers.", "score": 0.23606063777657893}, {"chunk_id": "P04", "source": "P04", "text": "## P04 - Food Quality Complaints\nComplaints about cold, stale, spilled or unhygienic food must be raised within 1 hour of delivery. Verified complaints receive a refund of up to 100 percent of the affected item value and the restaurant is flagged for review.", "score": 0.23034465394583903}]}}]}
```

### Request 2 (7.69 ms)
Request JSON:
```json
{"message": "Can I use two promo codes?", "session_id": "api-b"}
```
Response JSON:
```json
{"answer": "Only one promo code can be applied to an order. Expired or minimum-value-not-met codes are rejected at checkout. [P08]", "trace": [{"thought": "Validate the message and ID, classify the ticket, then select order and/or policy tools from the explicit routing rules.", "action": "search_policy", "action_input": "Can I use two promo codes?", "observation": {"results": [{"chunk_id": "P08", "source": "P08", "text": "## P08 - Promo Codes and Discounts\nOnly one promo code can be applied to an order. Expired or minimum-value-not-met codes are rejected at checkout. Discounts are not combinable with wallet cashback offers.", "score": 0.3959370677837322}, {"chunk_id": "P05", "source": "P05", "text": "## P05 - Failed Payments with Amount Deducted\nIf money is deducted but the order is not confirmed, the amount is reversed automatically within 48 hours. If the reversal has not appeared after 48 hours, the customer should contact care with the transaction reference.", "score": 0.10441851275732486}, {"chunk_id": "P02", "source": "P02", "text": "## P02 - Refund Timelines\nApproved refunds go back to the original payment method. Wallet refunds are instant, UPI refunds take 2 to 3 business days, and card refunds take 5 to 7 business days. Refund timelines start when the refund is approved, not when the order was placed.", "score": 0.06788257233228963}]}}]}
```

### Request 3 (4.28 ms)
Request JSON:
```json
{}
```
Response JSON:
```json
{"detail": [{"type": "missing", "loc": ["body", "message"], "msg": "Field required", "input": {}}, {"type": "missing", "loc": ["body", "session_id"], "msg": "Field required", "input": {}}]}
```

## Batch versus real-time

Measured locally on the current CPU runtime (synthetic 4,000-row file): average of 100 `predict_one` calls = **70.90 ms**; one `predict_batch` over 4,000 orders = **660.30 ms** total; batch per-order time = **0.1651 ms**. For the first 20 rows, maximum absolute difference between batch and single-order probabilities = **0.0** (within the required 1e-9).

| Mode | Workload | Total / average time | Per-order time |
|---|---:|---:|---:|
| Real-time `predict_one` | 100 calls | 70.90 ms average/call | 70.90 ms |
| Batch `predict_batch` | 4,000 orders | 660.30 ms total | 0.1651 ms |

`predict_one` is suitable for a live chat message because it returns one order's risk immediately. `predict_batch` is suitable for a nightly proactive review queue because it scores all current orders in one model call. The batch path amortises preprocessing and model overhead across the full file. Both modes use the same feature contract and model version.
