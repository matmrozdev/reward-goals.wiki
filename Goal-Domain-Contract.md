# Goal Domain Contract

This page records the finalized MVP Goal domain decisions from
[#39](https://github.com/matmrozdev/reward-goals/issues/39). It is the shared
product contract for the API and mobile delivery tracked in
[#40](https://github.com/matmrozdev/reward-goals/issues/40) through
[#43](https://github.com/matmrozdev/reward-goals/issues/43).

The contract, authenticated Goal API, real-database integration coverage, and
mobile Goal list, detail, creation, editing, archival, restoration, and
abandonment experiences are implemented. The Dashboard also supports recording
and undoing count progress through the authenticated API while keeping the
backend authoritative.

## MVP behavior

### Goal model

The MVP supports count-based Goals for personal activities across learning,
reading, wellbeing, habits, lifestyle, and similar areas. It is not limited to
fitness use cases.

`COUNT` is the only MVP measurement type. A successful activity contributes one
unit of progress, whether the Goal represents completing an activity ten times,
reading for thirty minutes on twenty occasions, studying a topic fifteen times,
or completing a one-off activity once.

A Goal can be:

- **finite**, with a positive target value; or
- **ongoing**, with no target value and no required end date.

### Progress

Progress is recorded manually with a `Done` action. Each successful action is a
historical progress entry, not merely a client-controlled counter or boolean
completion flag. An accidental entry can be undone without rewriting the rest
of the Goal's history.

A finite Goal completes automatically when its target is reached. An ongoing
Goal remains active and can continue accumulating progress until the user ends
or abandons it. Missing a planned activity never removes earned progress or
marks the Goal as failed; the product favors positive motivation over
punishment mechanics.

### Schedule

A schedule is optional and represents planning or reminder intent. The MVP
supports selected weekdays, including an `Every day` convenience in the mobile
interface. The backend represents `Every day` canonically as all seven weekdays
rather than as a separate schedule type. A Goal may also store an optional
local wall-clock time for Dashboard presentation; notification delivery remains
outside this slice.

Schedule does not determine whether progress is valid. An activity planned for
Wednesday still counts if completed on Thursday, and a missed scheduled day
does not make the Goal fail.

### Rewards

A Goal may have one optional, one-time reward with a title. The reward may set
its own required-progress threshold and is not inherently tied to Goal
completion. An ongoing Goal can therefore unlock its reward and remain active.

### Lifecycle and archival

The Goal lifecycle uses concepts equivalent to **active**, **completed**, and
**abandoned**. A missed schedule occurrence is not a lifecycle failure.

Archival is separate from how a Goal ended. For example, archiving a completed
Goal does not change its completed state.

### Editing and history

Presentation and planning details such as title, description, and schedule may
be edited without rewriting historical progress. Fundamental changes that
would alter the meaning of existing progress—such as changing the measurement
type or core target semantics after progress exists—must not silently rewrite
past statistics.

## Future extension direction

The ownership and progress-entry model should allow later measurement types
such as quantity, duration, distance, or similar measurable units without
redefining who owns a Goal or its history.

Future versions may also introduce repeatable rewards, stackable unlocks,
multiple earned reward instances, and a dedicated claiming or redemption
experience. Goal revisions or replacement Goals may preserve history when a
fundamental definition changes.

These are extension directions, not implemented MVP behavior.

## Outside this delivery slice

The following are explicitly outside the MVP Goals delivery described here:

- quantity-, duration-, and distance-based progress input;
- advanced recurrence such as alternating weeks, monthly schedules, or complex
  calendar rules;
- notification or reminder delivery;
- repeatable or stackable reward implementation;
- reward claiming or redemption interfaces;
- full Goal revision or version history; and
- advanced Progress and Rewards mechanics beyond the minimum needed for Goal
  management.
