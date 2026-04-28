# Business Summary: Walmart Promotion Decision System

## Problem

Within the Walmart app, promotions are not consistently optimized across timing, relevance, and cost. The result: missed opportunities to grow basket size and discounts given to customers who would have converted anyway.

Three failure modes drive the loss:

- **Timing**: promotions are not triggered at the moment of highest purchase intent
- **Relevance**: offers don't align with the basket the customer is actually building
- **Cost efficiency**: discounts are applied broadly without targeting high-lift orders

## Goal

Build a decision layer for the Walmart app that determines, for every order in real time:

1. **Who** should receive a promotion (customer segment)
2. **When** the promotion should trigger (peak-intent moment)
3. **What** product should be recommended (complementary item)
4. **Which** action should be assigned (coupon, free shipping, or hold)

…to increase basket size, improve conversion, and protect margin.

## Approach

### Data
Instacart Market Basket. Order-level transaction data simulating Walmart-app purchases. Source dataset: ~3M orders, ~32M order-line items, ~50k products. The notebook subsamples to 50,000 orders for laptop-friendly runtime; the methodology is identical at full scale.

### Feature engineering
- **Basket-level**: basket size per order
- **Time**: order hour of day, day of week
- **Customer**: order frequency, average basket size, **CLV proxy** = frequency × avg basket size

### Customer segmentation
Quartile-based segmentation on CLV proxy → **Low / Medium / High** tiers. Equal-population groups, easy to read and report.

### Peak-hour detection
Average basket size by hour of day, computed from the data. Not hard-coded. The peak hour anchors the WHEN decision and feeds back into the model as a feature.

### Per-order recommendation
For each order:
1. **Anchor product** = first item added to the cart
2. **Strongest complement** = the product that co-occurs with the anchor most often, from a basket pair-counter
3. The complement becomes that order's recommended product

This avoids the common bug of recommending the same global "top product" to every customer.

### Model

| Step | Choice | Why |
|---|---|---|
| Target | `is_small_basket = basket_size < median` | Real signal, not a circular rule. Excluding `basket_size` from features means the model has to learn the pattern from time and customer context. No leakage. |
| Features | `order_hour_of_day`, `order_dow`, `clv_score`, `frequency`, `avg_basket_size` | Time + customer context only. |
| Algorithm | Logistic Regression with `class_weight="balanced"` | Interpretable, fast to train, good baseline. |
| Evaluation | Train/test split (70/30) with stratification, classification report | Standard, defensible. |

### Decision policy

| Promo probability | Customer segment | Action |
|---|---|---|
| ≥ 0.70 | Low / Medium CLV | **20% Off Recommended Product** |
| ≥ 0.70 | High CLV | **10% Off Recommended Product** *(don't over-discount loyal customers)* |
| 0.40 – 0.70 | any | **Free Shipping on Recommended Bundle** |
| < 0.40 | any | **No Promo (Preserve Margin)** |

## Output

`decision_output.csv`. One row per order:

```
customer_id | order_id | basket_size | shopping_hour | clv_segment
| promo_probability | anchor_product | recommended_product | promo_action
```

This is a drop-in input for any promo-execution system or marketing automation tool.

## Business impact (expected)

- **Basket-size lift** on small-basket peak-hour orders that would otherwise close without a nudge
- **Promo-spend reduction** by suppressing discounts on customers and orders where the model predicts low lift
- **Margin protection** for High-CLV customers who get a lighter offer
- **Operational scale**: a CSV-in / CSV-out service that fits any existing ops workflow

---

**Skills demonstrated**: pandas data engineering, feature engineering, market-basket pair counting, customer segmentation (CLV + qcut)