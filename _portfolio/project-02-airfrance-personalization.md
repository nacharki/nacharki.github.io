---
order: 1
title: "Personalising flight and fare offers with A/B-tested recommenders"
company: "Air France-KLM"
role: "Senior Data Scientist, Marketing Operations Research (Commercial Data Officer)"
period: "Nov 2025 – present"
context: "Freelance mission with the airline group; a small team of data scientists working on the booking journey of the website and the app"
summary: "Two recommender systems on the booking journey: which flights to show first, and which fare to suggest. I build the uplift and RL-based models behind them, and the experimentation framework that decides, by A/B test, what ships."
stack: [Python, SQL, BigQuery, scikit-learn, XGBoost, A/B testing]
tags: [Recommender systems, A/B testing, Uplift modelling, Reinforcement learning, Counterfactual evaluation]
outcome_value: "€ millions"
outcome_label: "incremental revenue"
outcome_delta: true
outcomes:
  - value: "€ millions"
    label: "Incremental revenue"
    basis: "Order of magnitude for the experiment winners that shipped, each measured against a control group. The exact effect sizes are confidential."
    delta: true
scale:
  - value: "~50M"
    label: "Visits a month across website and app"
    basis: "Several hundred thousand visitors and flight searches every day"
  - value: "2"
    label: "Recommender systems under test"
    basis: "Flight list ranker and branded-fare recommender, each validated by A/B test"
description: "How Naoufal Acharki works on A/B-tested flight and fare recommenders at Air France-KLM: an automated experimentation framework, funnel and revenue attribution, counterfactual replay, and uplift and RL-based models, on a flow of around 50 million visits a month."
lead_figure:
  src: /images/case-afkl-booking.jpg
  width: 1087
  height: 806
  alt: "Air France booking page for a Paris to Los Angeles flight: three fares side by side, Light at 464 euros, Standard at 543 euros marked Conseillé, Flex at 655 euros, with the list of what each fare includes."
  caption: "The real booking page, Paris to Los Angeles, September 2026. The small ‘Conseillé’ badge on the Standard fare is where the branded-fare recommender shows up; the order of the flights above it is the flight list ranker’s job."
opening: "Paris to Los Angeles, a morning search. Under the Economy price, three fares wait: Light at €464, Standard at €543 with a small “Recommended” badge, Flex at €655. Most travellers never notice the badge. It’s a model’s decision, and whether it should be there, and on which fare, is settled by an A/B test."
---

## The challenge

You land on Air France's website to book a flight from Paris to New York. Dozens of options appear: different times, prices and connections. Which flight should come first? Should we recommend the Light fare, or suggest Flex?

At this scale, several hundred thousand visitors and flight searches a day across the website and the app, around 50 million visits a month, a fraction of a percent on conversion or revenue per visitor is real money. Which is exactly why nothing that touches this page goes live without a controlled experiment.

## The two recommenders

The **flight list ranker** decides the order of the results. Price matters, but so does the context of the search, so the flights you're most likely to book come first.

The **branded fare recommender** decides whether to put the Light fare in front of you or to highlight Flex with free cancellation, depending on how likely you are to value the extras.

## What I actually do

I work in a small team of data scientists, and my part comes in four pieces.

**The experimentation framework.** I built an automated A/B-testing framework that follows a test from start to finish. Before it starts, power analysis and design: how much traffic, how long, and which effect we can hope to detect. While it runs, daily monitoring and guardrails, so a problem shows up early rather than at the end. Afterwards, the analysis and the report, produced automatically, so every test is read the same way.

**Funnel and revenue attribution.** "Conversion moved" isn't an answer anyone can act on. I break the result of a test down by funnel stage, by customer segment and by mix effects, to explain what drives conversion and revenue, not just whether it moved.

**Offline and online evaluation.** Before a recommender gets any live traffic, it goes through a counterfactual replay on historical data: what would it have shown, and what would have happened? I built that replay and the offline/online evaluation framework around it, so a candidate is validated before it is deployed.

**The models.** Uplift models and reinforcement-learning recommenders, for fare recommendation and for flight ranking.

## Propensity is not uplift

The obvious thing to do is to show people what they're most likely to buy and go after the high-propensity customers. The trouble is that some of them would have booked anyway, and some will never book whatever you show them. The ones worth the effort are the persuadables, the customers whose decision the recommendation actually changes. So the question moves from "who will convert?" to "who will convert *because* of this?"

{% include uplift-matrix.html %}

<div class="callout">
  <p class="callout__title">Sometimes the best recommendation is no recommendation</p>
  <p>A customer is looking at a €400 flight. A propensity model says they're likely to book if we show them a €200 option. That looks like a conversion win, until you notice it just cost €200 of revenue. Optimising for uplift rather than propensity is what tells you when <em>not</em> showing the cheaper option is the better call. Conversion on its own isn't profit.</p>
</div>

## How an idea gets to production

An idea starts offline, in the replay, to check it would have beaten what's currently live. If it survives, the test gets sized: how many visitors, how long, what could go wrong. While it runs, the monitoring watches conversion, revenue per visitor and the guardrails every day, so problems show up early rather than at the end. Then the results go to the stakeholders, broken down by funnel stage and segment, and a decision is made, roll out or stop, on the numbers rather than on anyone's instinct.

## What came out of it

The winners that shipped raised both conversion and revenue per visitor against their control groups, and the incremental revenue reported for them is in the millions of euros. The exact effect sizes belong to Air France-KLM, so I don't publish them. The method I'm happy to walk through on a call.

## What I took away

Nobody at an airline cares about an offline ranking score. They care about bookings and revenue, and that's the right way round. Most of the value of an experiment is decided when you pick the metric, the guardrails and the segments, before the model exists. The simple version usually wins. And a model that looks great offline can still fall flat in production, which is the whole point of running the test.
