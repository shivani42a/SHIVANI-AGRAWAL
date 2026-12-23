# RAG evaluation report

## Chunking and embeddings
- Section chunker: 12 policy chunks (P01–P12).
- Fixed-size chunker: 15 chunks of 200 characters (last chunk may be shorter).
- Embedding matrix shapes: section (12, 384); fixed-size (15, 384).
- Important environment note: the current build environment does not have the sentence-transformers package/model available, so `embed_texts` used its documented 384-dimensional deterministic hashing fallback. These vectors are not MiniLM embeddings and do not satisfy the named-model requirement.

### Fixed-size boundary examples

1. `F000`: `# Care Policy Handbook

## P01 - Late Delivery Compensation
When an order arrives 30 minutes or more after the promised ETA, the customer receives a 50 INR wallet credit. When it arrives 60 minutes or`
   - A fixed cut can split a word or sentence, removing the preceding subject or following condition and making policy interpretation less reliable.
2. `F200`: ` more after the promised ETA, the credit is 100 INR. Credits are added automatically within 24 hours and do not need a request.

## P02 - Refund Timelines
Approved refunds go back to the original paym`
   - A fixed cut can split a word or sentence, removing the preceding subject or following condition and making policy interpretation less reliable.
3. `F400`: `ent method. Wallet refunds are instant, UPI refunds take 2 to 3 business days, and card refunds take 5 to 7 business days. Refund timelines start when the refund is approved, not when the order was pl`
   - A fixed cut can split a word or sentence, removing the preceding subject or following condition and making policy interpretation less reliable.

## Cosine similarity verification
- Compared 20 vector pairs against sklearn.
- Largest absolute difference: 1.11022302463e-16.
- The custom cosine function uses dot product divided by the product of vector magnitudes.

## Retrieval results

| Method | Hit@1 | Hit@3 |
|---|---:|---:|
| section | 5/12 (41.7%) | 8/12 (66.7%) |
| fixed200 | 1/12 (8.3%) | 1/12 (8.3%) |
| keyword | 5/12 (41.7%) | 8/12 (66.7%) |

| Question | Correct | Section top-1 | Fixed top-1 | Keyword top-1 |
|---|---|---|---|---|
| My food reached after an hour, do I get anything for the wait? | P01 | P10 | F2400 | P04 |
| How long until the money is back in my bank account after cancelling? | P02 | P09 | F1000 | P05 |
| They forgot to include my raita | P03 | P02 | F400 | P01 |
| The biryani was stone cold and soggy when it arrived | P04 | P01 | F000 | P04 |
| Amount debited from my UPI but the order did not go through | P05 | P05 | F1000 | P02 |
| Can I pay by cash for a 3000 rupee order? | P06 | P06 | F1400 | P01 |
| I changed my mind right after placing the order, any charge? | P07 | P07 | F1600 | P07 |
| Can I use two coupons together? | P08 | P05 | F2200 | P01 |
| I got a new SIM and need to update my registered number | P09 | P02 | F400 | P09 |
| The app freezes whenever I open the cart | P10 | P10 | F2400 | P10 |
| Do Gold members pay delivery fee on small orders? | P11 | P11 | F2600 | P11 |
| Nobody solved my issue for three days, who do I talk to? | P12 | P06 | F400 | P02 |

## Failure analysis

Keyword overlap is sensitive to vocabulary mismatch: customer phrasing such as “money back” may not contain “refund”, “new SIM” may not contain “registered mobile number”, and “nobody solved” may not contain “escalation”. Semantic misses can occur because the fallback is hashed lexical features rather than a sentence-transformer model; fixed-size chunks can also cut policy conditions across boundaries.

## Retrieval design

`retrieve(query, k=3, store=...)` returns chunk IDs, original text and descending scores. The persisted section store is `data/processed/policy_store.json`, with each entry carrying its vector. For customer-facing retrieval, the function also applies a small, transparent synonym-expansion layer (for example, “coupons” → “promo code/discount”) and combines it with cosine similarity; this improves wording coverage but is not a substitute for the required MiniLM model. The current offline fallback is reproducible, but replace it with cached `all-MiniLM-L6-v2` and rerun the evaluation before submission.
