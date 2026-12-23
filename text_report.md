# Ticket text report

## Text cleaning

| Original ticket | Cleaned tokens |
|---|---|
| I was promised a refund but nothing has come back to my account, very disappointed!!! | i was promised a refund but nothing has come back to my account very disappointed |
| GOT PANEER INSTEAD OF CHICKEN, WRONG ITEM DELIVERED, THIS IS URGENT | got paneer instead of chicken wrong item delivered this is urgent |
| CARD WAS CHARGED AND THE APP SAYS PAYMENT PENDING, THIS IS URGENT | card was charged and the app says payment pending this is urgent |
| incomplete order delivered, the raita is absent https://help.example.com/t/6474 | incomplete order delivered the raita is absent |
| order delayed by almost an hour, nobody is updating me, thanks | order delayed by almost an hour nobody is updating me thanks |

The selected preprocessing uses Porter stemming after stop-word removal. For example, `waiting` becomes `wait`, `delayed` becomes `delay`, and `complaints` becomes `complaint`; stemming reduces inflectional variation and is suitable for short routing messages, although it can be less linguistically precise than lemmatization.

## Bag of Words and TF-IDF diagnostics

- Vocabulary size: 170
- Bag-of-Words shape: (900, 170); zero cells: 96.0882%.
- TF-IDF shape: (900, 170); zero cells: 96.0882%.

### Manual TF-IDF example

Ticket: `I was promised a refund but nothing has come back to my account, very disappointed!!!`
- Document length after preprocessing: 5 tokens.
- `refund` count: 1; TF = 1/5 = 0.200000.
- Document frequency: 129; IDF = ln(900/129) = 1.942582.
- Manual TF-IDF = TF × IDF = 0.388516.

| Term | Manual score |
|---|---:|
| come | 0.716704 |
| promis | 0.562682 |
| account | 0.522548 |
| disappoint | 0.507943 |
| refund | 0.388516 |

## Class balance

| Category | Count |
|---|---:|
| app_or_account | 150 |
| food_quality | 150 |
| late_delivery | 150 |
| payment_failure | 150 |
| refund_status | 150 |
| wrong_or_missing_item | 150 |

## TF-IDF logistic regression

Test macro-F1: 0.9610.

| Class | Precision | Recall | F1 | Support |
|---|---:|---:|---:|---:|
| app_or_account | 0.9310 | 0.9000 | 0.9153 | 30 |
| food_quality | 1.0000 | 0.9667 | 0.9831 | 30 |
| late_delivery | 0.9355 | 0.9667 | 0.9508 | 30 |
| payment_failure | 0.9375 | 1.0000 | 0.9677 | 30 |
| refund_status | 0.9643 | 0.9000 | 0.9310 | 30 |
| wrong_or_missing_item | 0.9355 | 0.9667 | 0.9508 | 30 |

### Confusion matrix

| Actual \ Predicted | app_or_account | food_quality | late_delivery | payment_failure | refund_status | wrong_or_missing_item |
|---|---:|---:|---:|---:|---:|---:|
| app_or_account | 27 | 0 | 1 | 1 | 1 | 0 |
| food_quality | 0 | 29 | 0 | 0 | 0 | 1 |
| late_delivery | 1 | 0 | 29 | 0 | 0 | 0 |
| payment_failure | 0 | 0 | 0 | 30 | 0 | 0 |
| refund_status | 1 | 0 | 0 | 1 | 27 | 1 |
| wrong_or_missing_item | 0 | 0 | 1 | 0 | 0 | 29 |

## Error analysis

| Ticket | True | Predicted | Likely cause |
|---|---|---|---|
| CANNOT LOG IN, THE OTP NEVER ARRIVES ON MY PHONE, ALSO PLEASE SHARE THE REFUND REFERENCE, KINDLY RESOLVE order #ORD000263 | app_or_account | refund_status | Cross-category distracting clause or overlapping complaint vocabulary. |
| Cancelled my order last week and the money has not returned, also they packed the wrong item and forgot the extra side, this is urgent!!! | refund_status | wrong_or_missing_item | Cross-category distracting clause or overlapping complaint vocabulary. |
| refund shows processed but I have not received it in my bank, also transaction declined error but balance reduced, thanks | refund_status | payment_failure | Cross-category distracting clause or overlapping complaint vocabulary. |
| cancelled my order last week and the money has not returned, also the app crashes every time I open the cart, thanks order #ORD000755 @support #worstservice | refund_status | app_or_account | Cross-category distracting clause or overlapping complaint vocabulary. |
| MY COLD COFFEE WAS NOT IN THE PACKAGE AT ALL, ALSO THE DELIVERY PARTNER IS TAKING FOREVER AND THE TRACKER IS STUCK order #ORD000288 @support #worstservice | wrong_or_missing_item | late_delivery | Cross-category distracting clause or overlapping complaint vocabulary. |

## PyTorch neural network comparison

See `data/processed/text_mlp_results.json` for the loss trace, class metrics, and confusion matrix. The training script saves `models/ticket_mlp_v1.pt`.
The routing classifier remains TF-IDF logistic regression because it is compact, directly explainable through sparse token weights, and satisfies the required macro-F1 threshold on the fixed split. The PyTorch model is an additional comparison.


## Classifier comparison

| Classifier | Test macro-F1 | Embedding method |
|---|---:|---|
| TF-IDF + logistic regression | 0.9610 | Sparse TF-IDF |
| PyTorch MLP | 0.9667 | 384-dimensional HashingVectorizer fallback (MiniLM unavailable) |

### PyTorch MLP training loss

| Epoch | Training loss |
|---:|---:|
| 10 | 1.733703 |
| 20 | 1.635684 |
| 30 | 1.485247 |
| 40 | 1.288843 |
| 50 | 1.049593 |
| 60 | 0.811668 |
| 70 | 0.601419 |
| 80 | 0.440385 |
| 90 | 0.324019 |
| 100 | 0.247747 |

The loss falls over the 100 epochs, showing that the network learns the training examples. The held-out macro-F1 is close to the TF-IDF model in this split, but the fallback representation is not the required MiniLM model, so this result is not evidence for sentence-transformer embeddings and should not be treated as meeting that specific requirement.

### MLP per-class metrics

| Class | Precision | Recall | F1 | Support |
|---|---:|---:|---:|---:|
| app_or_account | 0.9355 | 0.9667 | 0.9508 | 30 |
| food_quality | 1.0000 | 0.9667 | 0.9831 | 30 |
| late_delivery | 0.9667 | 0.9667 | 0.9667 | 30 |
| payment_failure | 0.9677 | 1.0000 | 0.9836 | 30 |
| refund_status | 0.9355 | 0.9667 | 0.9508 | 30 |
| wrong_or_missing_item | 1.0000 | 0.9333 | 0.9655 | 30 |

### MLP confusion matrix

Rows and columns follow the alphabetical category order: `app_or_account`, `food_quality`, `late_delivery`, `payment_failure`, `refund_status`, `wrong_or_missing_item`.

```text
[29, 0, 0, 1, 0, 0]
[0, 29, 0, 0, 1, 0]
[1, 0, 29, 0, 0, 0]
[0, 0, 0, 30, 0, 0]
[1, 0, 0, 0, 29, 0]
[0, 0, 1, 0, 1, 28]
```

**Embedding limitation:** The runtime used the deterministic 384-column hashing fallback because `sentence-transformers` and the MiniLM model were not available in the build environment. The assignment specifically requires `all-MiniLM-L6-v2`; install/cache that model and rerun `train_mlp` before treating Part C as fully compliant.
