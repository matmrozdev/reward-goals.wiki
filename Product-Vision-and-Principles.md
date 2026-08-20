# Product Vision and Principles

## Product vision

Reward Goals helps users turn intentions into consistent actions.

Instead of treating goal setting as a one-time declaration or tracking only completed tasks, the product provides a structure around:

- personal goals;
- measurable progress;
- consistency over time;
- motivation;
- meaningful rewards.

The objective is an experience that helps a user understand where they stand and encourages the next useful action.

## Why build this product?

Many products can record a goal. The harder product problem is supporting the period between forming an intention and reaching an outcome. Reward Goals focuses on that gap through a combination of progress feedback and rewards.

This direction is evidence-informed, not based on a claim that one mechanic guarantees behavior change:

- A meta-analysis of 138 randomized studies found that interventions which increased progress monitoring also improved goal attainment. Effects were stronger when progress was physically recorded or reported. This supports making progress visible and easy to record. ([Harkin et al., 2016](https://pubmed.ncbi.nlm.nih.gov/26479070/))
- Goal-setting research indicates that specific, appropriately challenging goals can direct attention, effort, persistence, and strategy use. Effects depend on factors such as commitment, ability, feedback, and task complexity. This supports clear goal states and feedback rather than vague encouragement. ([Locke & Latham, 2006](https://doi.org/10.1111/j.1467-8721.2006.00449.x))
- Research on long-term goal pursuit found that immediate rewards were more predictive of persistence than delayed rewards in the activities studied. This supports exploring rewards that make the process satisfying now, not only promising a distant outcome. ([Woolley & Fishbach, 2017](https://doi.org/10.1177/0146167216676480))
- Repeating a behavior in a consistent context was associated with increasing automaticity in a real-world habit-formation study. The time course varied substantially between individuals, which argues against universal streak lengths or fixed promises about when a habit is “formed.” ([Lally et al., 2010](https://doi.org/10.1002/ejsp.674))

Rewards require careful design. A meta-analysis found that expected tangible rewards can reduce intrinsic motivation in some contexts, while positive feedback can strengthen interest. Reward Goals should therefore treat rewards as supportive feedback and user-chosen meaning—not as manipulation, pressure, or a substitute for autonomy. ([Deci, Koestner & Ryan, 1999](https://pubmed.ncbi.nlm.nih.gov/10589297/))

These findings provide a product rationale, not a clinical claim. Reward Goals is a personal organization and motivation tool; it is not a medical treatment and does not promise that any feature will cause a user to achieve a goal.

## Core concepts

### Goals

Goals represent outcomes or habits that a user chooses to work towards. A goal contains the information needed to understand and track its state.

The finalized [Goal Domain Contract](Goal-Domain-Contract) defines the MVP
behavior shared by the upcoming API and mobile implementation.

### Progress

Progress represents advancement towards a goal. It should be understandable, recordable with low friction, and presented with clear feedback.

### Rewards

Rewards add a motivational layer to Goal progress. The product direction favors
meaningful, transparent, and autonomy-supportive rewards. The MVP supports the
limited behavior described in the [Goal Domain Contract](Goal-Domain-Contract);
broader reward mechanics remain future direction.

## Product principles

Reward Goals should remain:

- simple to understand;
- quick to use;
- motivating without being distracting;
- transparent about progress;
- respectful of user autonomy;
- flexible enough for different personal goals;
- honest about what the product can and cannot do.
