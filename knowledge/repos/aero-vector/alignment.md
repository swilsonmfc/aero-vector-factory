# Alignment — aero-vector

> Living standing doc — this repo's local strategy/context. Curated by the `setup-kb` skill
> (the `alignment` doc-type — run it to populate/refresh; don't hand-edit at length). Keep it
> compressed. Defer to the portfolio `alignment.md` (control tier) on conflict.

_Last updated: 2026-12-18_

## Mission
aero-vector predicts how airline passenger demand responds to a flight schedule, so that
proposed schedule changes can be scored by their effect on demand before anyone commits to
them.

## Audience
Airline network planners: the people who decide which routes an airline flies, how often,
and at what times.

## What it does
Three parts, in order:

1. **Market demand: a gravity model.** Total travel between two cities is estimated from
   their size and the distance between them, the way gravitational pull depends on mass and
   distance.
2. **Share of demand: a vectorized QSI.** QSI (Quality of Service Index) scores each
   itinerary an airline offers in a market (nonstop vs. connecting, frequency, timing) and
   splits the market's demand in proportion to those scores. "Vectorized" means it is
   computed for every market and itinerary at once as array operations, not one market at
   a time.
3. **Calibration on DB1B.** DB1B is the US DOT Origin and Destination Survey, a 10% sample
   of domestic airline tickets. The QSI weights are fitted so that, given each market's
   demand, predicted itinerary shares match the observed DB1B shares (QSI | Demand).

On top of the model, an LLM searches for better schedules in a loop: it **proposes** a
schedule change, the model **scores** it by the resulting change in demand, and the loop
**accepts** the change only if it beats the best schedule found so far, and otherwise
**rejects** it. The next proposal starts from the best schedule. No person approves each
step. Proposals are bound by costs and constraints, so the loop cannot win simply by adding
flights.

## Constraints
- **US domestic markets only.** This matches DB1B's coverage.
- **Public data only.** No licensed sources such as OAG or Cirium schedules. Every input
  must be freely obtainable, so anyone can reproduce the model. The schedule comes from two
  BTS (Bureau of Transportation Statistics) datasets: **On-Time Performance**, which lists
  individual flights with times but only for the larger reporting carriers, and **T-100
  Segment**, which gives monthly flights and seats per route for all carriers.

## Non-goals
- **International markets.** DB1B and the BTS schedule data cover US domestic travel only.
- **Fares and revenue.** The model predicts passengers and share, not prices or revenue,
  even though DB1B carries fares.

## Success signals
- The model is well calibrated: low MAE or MSE between predicted and observed DB1B
  itinerary shares.

## Open strategic questions
- Which costs and constraints bind the optimization loop (for example aircraft count,
  seats, slots, crew, cost per block hour), and how they enter the score.
- What calibration threshold counts as "well calibrated", and on what held-out data.
