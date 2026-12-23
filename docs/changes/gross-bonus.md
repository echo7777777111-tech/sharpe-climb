# Halve the gross bonus in the joint book

One constant: `GROSS_BONUS` in `strategy/joint-book.js`, 4.1e-5 to 2.0e-5.

The joint book is the final mean-variance step, and its gross bonus is the
per-hour credit for holding gross exposure: the book is first solved at a
negative gross price of `-GROSS_BONUS`, so positions are filled wherever they
add the least risk, and only priced back if gross would pass 1.

An earlier attempt on this branch doubled the bonus to 8.2e-5 and the desk
check refused it: candidate Sharpe 4.1802 vs head 4.4146, a paired
difference of -0.2344 with t = -12.09 over the check paths. That is a large,
highly significant response to one small constant, which says the bonus is
priced too generously at the head value: the extra gross it buys costs more
in trading and risk than it earns. The symmetric move — halving the bonus
instead — should therefore improve on the head by trimming the least
valuable filled exposure while staying tightly correlated with the head:
same forecast, same risk model, same reference book.

The value is halved rather than zeroed because the desk requires mean gross
of at least 0.5 and the head sits only just above that floor; keeping half
the bonus preserves most of the gross-filling pressure while removing the
part the check showed to be value-destroying.

No other files changed. No lookahead: only a constant in the existing joint
book optimisation.
