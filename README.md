# Spirit Airlines risk simulator

Could risk management have kept Spirit Airlines out of Chapter 11? This page simulates 2,000 versions of 2024 and checks whether Spirit could cover the debt due in 2025.

**[Open the simulator](https://berdiyoribodullayev-jpg.github.io/spirit-simulator/)**

| Action at the end of 2023 | Chance of falling short |
|---|---:|
| As it was | 99% |
| Hedge 60% of fuel | 100% |
| Refinance the 2025 notes | 53% |
| Refinance and raise $250M of equity | 35% |
| Refinance, raise equity and hedge | 32% |

**Finding:** the problem was the maturity wall. A hedge narrows the range of outcomes but cannot move $1.1B of notes due in 2025. It helps only after the balance sheet is repaired.

## How it works

- Each draw picks a fuel price, annual revenue and a number of grounded jets.
- Cash at the end of 2024 is compared with 2025 debt plus $400M needed to keep flying.
- Every strategy is priced on the same draws, so differences come from the strategy and not from luck.

## Sources and limits

- Company figures: Spirit's 2023 10-K and 2024 10-Qs.
- Volatility, distress cost, hedge spread and the 11% refinancing coupon are teaching assumptions. All can be changed on the Assumptions tab.
- The model assumes lenders would have refinanced the notes in 2023.

Team project for FE870, Boston University Questrom School of Business.
