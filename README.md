# The charge code is a cost allocation, not a cost

A cross-border payment carries one of three MT103 charge codes: OUR, SHA, or BEN.
The code decides who pays the bank charges, and nothing else. Treasury dashboards report
the code's effect on their own ledger, which is the one place the answer is least
interesting.

This repository replays 2,000 synthetic supplier invoices through correspondent chains,
applies each code in turn, and reports two ledgers side by side: what the payer spent, and
what the beneficiary received. Every number below is produced by the committed code and
re-derived by CI on every push.

## Problem

A supplier invoices USD 4,200. Under SHA the payer's bank bills USD 10, two correspondents
take USD 18 and USD 12, and the receiving bank takes USD 9. The supplier is credited
USD 4,151 and the payer's bank statement shows a clean payment of USD 4,210.

Nobody in that chain is wrong. The payer chose SHA, which means the chain comes off the
amount. The question a treasury team actually asks is whether that is cheaper than OUR,
where one bundled charge delivers the full amount. On the payer's ledger SHA looks
31 basis points cheaper. In total it is not, and the difference is sitting in a supplier's
deduction claim folder.

The second question is what to do when a shortfall arrives. The obvious answer, send a
top-up payment, is priced by the same wire minimum that made the shortfall a problem: on
this book the median claim is USD 37 and the minimum wire fee is USD 35. Repairing a small
shortfall costs more than the shortfall.

## Why it matters

The book holds 2,000 invoices worth USD 12,138,953 across five corridors over 90 days. The
chains take USD 47,499.41, which is 39.13 basis points of the value instructed.

| View | SHA everywhere | OUR everywhere | Difference |
|---|---|---|---|
| Payer's ledger | 29.75 bps | 61.20 bps | OUR costs the payer 31.45 bps more |
| Beneficiary shortfall | 39.13 bps | 0.00 bps | SHA moves it off the payer |
| Total economic cost | 68.88 bps | 61.20 bps | SHA costs USD 9,320 more in total |

The payer's ledger says SHA is cheaper by USD 38,180. The total says SHA is dearer by
USD 9,320. Both numbers are true, they just count different people's money. A team that
reports only the first is not lying, it is measuring its own P&L and calling it the cost of
payments.

BEN is the extreme case: it is the cheapest row on the payer's ledger at 16.82 bps and the
second worst policy in the book at 73.43 bps, because it puts the sender bank's own fee on
the supplier as well. That is the whole reason BEN exists and the whole reason suppliers
refuse it.

## Design

Six modules, one direction of data flow, money in integer cents.

- `corrfee/book.py`: five corridors with one, two and three hop chains, a lognormal ticket
  size with a USD 4,200 median, and a per hop deduction with its own floor and cap. The
  deduction is drawn once, before any policy runs.
- `corrfee/fees.py`: the tariff. OUR is one bundled charge at 28 bps with a USD 35 floor.
  The sender bank's own charge is 8 bps with a USD 10 floor, and it is the same work under
  all three codes.
- `corrfee/policies.py`: nine policies as pure functions of the invoice. A policy chooses a
  code, and separately decides whether to top up a claim.
- `corrfee/settle.py`: the replay. One ledger row per invoice with the sender fee, the
  deductions, what arrived, the shortfall, and who carried it.
- `corrfee/bench.py`: the policy ladder, the two sweeps, the per corridor breakeven, the
  self checks, and the results files.
- `corrfee/cli.py`: `bench` writes `results/`, `show` prints without writing.

| Decision | Why | Tradeoff |
|---|---|---|
| The chain's deduction is drawn once for the whole book | Two policies must differ in who pays, not in what the chain takes | The model cannot answer "what if we routed around this hop" |
| The sender bank's charge is identical under all three codes | It is the same work; SHA bills it on top, BEN deducts it, OUR bundles it, and that is the entire difference | A bank that discounts one code cannot be represented |
| OUR is one bundled price with no separate deduction | That is the product being bought: certainty | A flat bundle across corridors underprices three hop routes, which is why OUR wins UK-NG here |
| A shortfall inside the contract tolerance is absorbed silently | This is why SHA survives in practice; suppliers do not dispute USD 20 | The tolerance is the most consequential number here and the least standardised |
| A claim costs USD 18 whether it is paid or refused | Answering a query costs the same either way | An average across query types, and the largest process cost in the book |
| A repair is a new OUR payment for the shortfall | That is what happens | Some banks waive fees on a recall, so the repair is priced at its worst |
| Economic cost is payer outlay plus beneficiary shortfall | A dollar moved is still a dollar spent | No churn or relationship penalty, which flatters SHA |
| The routing rules are fitted on this book | A corridor rule needs a deduction estimate before it has history | Both rules are in sample, and the results say so |

## Run

```bash
uv sync
PYTHONPATH=. uv run python -m corrfee.cli bench   # writes results/
PYTHONPATH=. uv run python -m corrfee.cli show    # prints without writing
uv run pytest
```

46 tests, deterministic, no network, no wall clock, no sleeps. The suite runs in under a
second. CI reruns the bench and fails on any byte difference in `results/`.

## Results

Synthetic book, seed 20261126, 90 days, 2,000 invoices, USD 12,138,953 instructed, median
ticket USD 4,200. Tariff: OUR at 28 bps, floor USD 35, cap USD 250. Sender bank at 8 bps,
floor USD 10, cap USD 60. A claim costs USD 18. The tolerance is the larger of USD 25 and
5 bps.

| Policy | Claims | Repairs | Payer | Supplier | Total | Payer bps | Total bps |
|---|---|---|---|---|---|---|---|
| ben_all | 1,134 | 0 | $20,412.00 | $68,726.28 | $89,138.28 | 16.82 | 73.43 |
| sha_none | 827 | 0 | $36,112.87 | $47,499.41 | $83,612.28 | 29.75 | 68.88 |
| sha_claim_100 | 827 | 1 | $36,247.95 | $47,399.33 | $83,647.28 | 29.86 | 68.91 |
| sha_claim_50 | 827 | 189 | $54,437.96 | $35,789.32 | $90,227.28 | 44.85 | 74.33 |
| sha_repair_all | 827 | 827 | $99,309.59 | $13,247.69 | $112,557.28 | 81.81 | 92.72 |
| our_all | 0 | 0 | $74,291.68 | $0.00 | $74,291.68 | 61.20 | 61.20 |
| corridor_rule | 198 | 0 | $56,217.87 | $12,255.47 | $68,473.34 | 46.31 | 56.41 |
| cost_rule | 542 | 0 | $49,072.68 | $31,189.99 | $80,262.67 | 40.43 | 66.12 |
| oracle | 42 | 0 | $44,626.65 | $12,272.40 | $56,899.05 | 36.76 | 46.87 |

### One row per corridor beats any single code

| Corridor | Hops | Invoices | Value | Chain bps | SHA bps | OUR bps | Cheaper | OUR below |
|---|---|---|---|---|---|---|---|---|
| US-IN | 2 | 572 | $3,473,058.00 | 45.31 | 62.87 | 61.45 | OUR | USD 5,525 |
| EU-IN | 2 | 362 | $2,089,576.00 | 45.80 | 63.95 | 63.54 | OUR | USD 5,475 |
| US-MX | 1 | 414 | $2,524,949.00 | 25.83 | 43.29 | 61.10 | SHA | USD 9,700 |
| UK-NG | 3 | 250 | $1,562,641.00 | 63.59 | 80.74 | 60.02 | OUR | USD 3,950 |
| US-PH | 1 | 402 | $2,488,729.00 | 23.03 | 40.10 | 59.73 | SHA | USD 10,875 |

A chain deduction is capped per hop, so on a large ticket it shrinks as a share of value,
while the OUR bundle is priced at 28 bps and capped at USD 250. Large tickets and long
chains favour the bundle; small tickets and short chains favour SHA. The per corridor rule
costs USD 68,473.34, 4.79 bps better than OUR everywhere and 12.47 bps better than SHA
everywhere. The oracle knows each invoice's chain before it chooses and costs USD 56,899.05,
so the per corridor rule recovers 56.67 percent of a USD 26,713.23 prize. An expected
deduction rule recovers 12.54 percent and loses to plain OUR, because the expected value of
the chain is the wrong statistic to route on.

### The top-up is the wrong repair

| Claim threshold | Repairs | Payer bps | Supplier bps | Total bps |
|---|---|---|---|---|
| USD 25.00 | 827 | 81.81 | 10.91 | 92.72 |
| USD 50.00 | 189 | 44.85 | 29.48 | 74.33 |
| USD 100.00 | 1 | 29.86 | 39.05 | 68.91 |
| USD 250.00 | 0 | 29.75 | 39.13 | 68.88 |
| never | 0 | 29.75 | 39.13 | 68.88 |

Every repair rung is worse in total than repairing nothing, and the top rung is the worst.
A top-up pays the shortfall the supplier was carrying anyway, plus the wire fee, plus the
desk. Across all 827 claims the average cost per repaired claim is USD 105.21, and USD 37 of
that is money the supplier was owed. Repairing every claim costs 92.72 bps against 61.20
for OUR everywhere, 31.52 bps more, so a team that promises suppliers full delivery and
buys it by top-up pays 51 percent more than the bundle that delivers full delivery by
default.

The sweep has a flat top because the largest claim in the book is USD 100.08, so every
threshold at or above it is the same policy. It is printed rather than trimmed, so a reader
who sees identical rows can check why.

### The contract tolerance is the lever

| Supplier tolerance | Claims | Claim share | Desk bps | Total bps |
|---|---|---|---|---|
| USD 0.00 | 1,672 | 83.60% | 24.793 | 81.41 |
| USD 10.00 | 1,672 | 83.60% | 24.793 | 81.41 |
| USD 25.00 | 827 | 41.35% | 12.263 | 68.88 |
| USD 50.00 | 189 | 9.45% | 2.803 | 59.42 |
| USD 100.00 | 1 | 0.05% | 0.015 | 56.63 |
| USD 250.00 | 0 | 0.00% | 0.000 | 56.62 |

Raising the tolerated deduction from USD 25 to USD 50 cuts claims by 77 percent and total
cost by 9.46 bps, USD 11,483 on this book, and costs the supplier nothing extra: those
shortfalls were already being absorbed, the claims were paperwork on top. The first two
rows are identical because the smallest lift any hop takes is USD 12, so any contract term
below USD 12 is decoration.

## Limits

The book is synthetic and the tariff is modelled, not quoted. Floors, caps and probabilities
are chosen to be the right shape and magnitude for correspondent banking, and the seed is
fixed. Every level here is a property of this book.

FX is excluded on purpose. The conversion markup is charged by whichever party converts, it
is the same size under all three codes, and including it would add a large constant to every
row and hide the thing being measured. It is also the biggest omission: on a real payment a
40 bps FX markup is larger than every fee in this table.

OUR is priced as one flat bundle. A real bank prices OUR by corridor, and a three hop route
to a thin currency costs more than a two hop route to a deep one, so the UK-NG result is an
upper bound on the bundle's advantage.

The tolerance is treated as a contract term the supplier has signed. At USD 250 the model
produces 56.62 bps, which no supplier would accept. The sweep shows the shape of the lever,
it does not recommend the top rung.

No relationship cost, no churn, no late delivery penalty. A supplier that absorbs 39 bps of
deductions either prices it back into the next invoice or leaves. This is the largest
understatement and it runs in SHA's favour. Every shortfall above tolerance is assumed to
become a claim, where in practice suppliers batch them or write them off, which would make
SHA look better.

Payments are one way: no recall, no reject, no return. Both routing rules are fitted in
sample.

## Next

1. Add the FX markup and re-run the ladder. The prediction is that the charge code debate
   shrinks to a rounding error next to the rate.
2. Model the return path: a beneficiary bank that rejects a short-paid invoice sends it back,
   which costs a second conversion and a second fee. That is the failure SHA actually
   produces.
3. Split the book into two months, fit the corridor rule on the first and score it on the
   second. The 56.67 percent capture is in sample and should fall.
4. Price OUR per corridor instead of flat, and find out how much of the UK-NG result
   survives.

## License

MIT. Built by Parth Batra, from the `fintech-lab` series.
