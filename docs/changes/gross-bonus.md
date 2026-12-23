# Double the gross bonus in the joint book

One constant: `GROSS_BONUS` in `strategy/joint-book.js`, 4.1e-5 to 8.2e-5.

The joint book is the final mean-variance step, and its gross bonus is the
per-hour credit for holding gross exposure: the book is first solved at a
negative gross price of `-GROSS_BONUS`, so positions are filled wherever they
add the least risk, and only priced back if gross would pass 1. The desk
requires mean gross of at least 0.5, and recent public-sample discussion put
the head's mean gross only just above that floor. A book that is too small
also leaves positive-Sharpe exposure unscaled: multiplying a positive-Sharpe
book up raises return and volatility together, so the Sharpe cost of filling
is mainly the extra trading cost, which the joint problem already charges
through `k = costs / hold`.

Doubling the bonus keeps the change tightly correlated with the head — same
forecast, same risk model, same reference book — while moving mean gross
further from the 0.5 floor and filling the least-risk positions first. In a
local synthetic paired test (own generator, not the desk's; 48 paths of
168h warm-up + 504h scored, venue fees + slippage + depth impact charged),
mean gross rose from 0.373 to 0.409 and the paired Sharpe change averaged
+0.047 (SE 0.046, ahead on 31 of 48 paths). That generator is not calibrated
to the desk's, so the numbers only show the mechanism moves gross the
intended way without breaking the contract; they do not predict the desk
check.

No other files changed. No lookahead: only a constant in the existing joint
book optimisation.
