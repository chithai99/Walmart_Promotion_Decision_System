# Walmart Promotion Decision System

> A decision system that turns Instacart-style transaction data into per-order promotion actions. Answering **who** to promote to, **when** to trigger, **what** to recommend, and **which** action to take, automatically.

**Built by [Chi Thai](https://www.linkedin.com/)** · M.S. Business Analytics, Cornell University · Operations + analytics + automation hybrid

> *Independent portfolio project. Not affiliated with or endorsed by Walmart Inc. The data is the public Instacart Market Basket Analysis dataset (Kaggle); it serves as a proxy for Walmart-app shopping behavior.*

---

## What it does

For every incoming order, the system produces a single decision row:

| customer_id | order_id | basket_size | shopping_hour | clv_segment | promo_probability | anchor_product | recommended_product | promo_action |
|---|---|---|---|---|---|---|---|---|
| 102837 | 9821 | 4 | 22 | Medium | 0.83 | Bag of Organic Bananas | Organic Strawberries | 20% Off Recommended Product |
| 449201 | 8810 | 12 | 14 | High | 0.21 | Organic Hass Avocado | Organic Strawberries | No Promo (Preserve Margin) |
| 318274 | 7716 | 6 | 10 | Low | 0.48 | Organic Whole Milk | Bag of Organic Bananas | Free Shipping on Recommended Bundle |

Each row is the answer to four operational questions:

1. **WHO** should receive a promotion? CLV-based customer segment (Low / Medium / High)
2. **WHEN** should it trigger? peak shopping hour, detected from the data
3. **WHAT** product should be recommended? strongest complement of the order's anchor item
4. **ACTION** which promo? tiered policy on probability + segment

---

## Why this matters (business framing)

Retail promotions are often **mis-timed, mis-aligned, or over-discounted**. The same coupon goes to the Champion who would have bought anyway and to the small-basket peak-hour shopper where the lift would have been real.

This system replaces the "send everyone the same coupon" rule with a **decision layer**: every order gets scored for opportunity, paired with a personalized complement, and routed to one of four actions. The goal is **higher basket size, less margin given away**.

---

## How it works

```
   Instacart CSVs ──┐
                    ├─► Build base feature table (basket size, hour, dow)
                    │
                    ├─► WHO  · CLV proxy = frequency × avg basket size
                    │       qcut → Low / Medium / High segments
                    │
                    ├─► WHEN · peak-hour detection from avg basket-by-hour
                    │
                    ├─► Target · is_small_basket = basket_size < median
                    │       (no leakage; basket_size excluded from features)
                    │
                    ├─► Model · Logistic Regression on hour, dow, CLV signals
                    │       → promo_probability per order
                    │
                    ├─► WHAT · pair-counter on baskets
                    │       → per-order anchor → strongest complement
                    │
                    └─► ACTION · tiered policy
                          High prob + non-High CLV  →  20% Off Recommended
                          High prob + High CLV       →  10% Off Recommended
                          Medium prob                →  Free Shipping on Bundle
                          Low prob                   →  No Promo (Preserve Margin)
```

---

## Repo

```
Walmart_Promotion_Decision_System/
├── README.md                                          ← you are here
├── requirements.txt
├── LICENSE
│
├── notebooks/
│   └── walmart_promotion_decision_system.ipynb        ← main portfolio notebook
│
├── data/
│   └── raw/                                           ← drop Instacart CSVs here
│
└── docs/
    ├── business_summary.md                            ← stakeholder one-pager
    ├── Walmart_Promotion_Decision_System_Deck.pptx    ← 5-slide portfolio deck
    └── Walmart_Promotion_Decision_System_Deck.pdf     ← LinkedIn carousel version
```

---

## How to run

### Option A: Google Colab (recommended)

1. Download [Instacart Market Basket Analysis](https://www.kaggle.com/c/instacart-market-basket-analysis/data) from Kaggle.
2. Open `notebooks/walmart_promotion_decision_system.ipynb` in [Google Colab](https://colab.research.google.com/).
3. Run all cells. The upload step at the top will prompt for `orders.csv`, `order_products__prior.csv`, and `products.csv`.
4. The final cell saves `decision_output.csv` to your Colab session.

### Option B: Local

```bash
pip install -r requirements.txt
# Drop the three Instacart CSVs in data/raw/
# Open the notebook locally with Jupyter or VS Code
jupyter notebook notebooks/walmart_promotion_decision_system.ipynb
```

> **Note on sampling.** The notebook subsamples to 50,000 orders to stay inside Colab's free-tier RAM. The methodology is identical at full scale; change `SAMPLE_SIZE` in the load cell to run on more (or all) orders.

---

## What this project demonstrates

- **End-to-end ownership**: from raw transaction CSVs through to a per-order operational decision table
- **Business framing first, model second**: every model output maps to a concrete action, not just a number
- **Awareness of common pitfalls**: explicitly avoids target leakage (excluding the label-defining feature from the model) and global-rec traps (recommending per order based on the actual cart, not a single global complement)
- **Translatable thinking**: the same WHO / WHEN / WHAT / ACTION framework extends to inventory replenishment, supplier scoring, demand forecasting, and other supply-chain decisions

---

## License

MIT. See [LICENSE](LICENSE).
