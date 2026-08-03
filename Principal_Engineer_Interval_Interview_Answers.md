# Principal Engineer Interview Answers for Interval Patterns

> **Goal:** Explain the problem like a Principal Engineer---not by
> naming the LeetCode problem, but by identifying the underlying
> pattern, justifying the algorithm, discussing trade-offs, and
> connecting it to real-world systems.

------------------------------------------------------------------------

# 1. Merge Intervals

## Interview Answer

> I recognize this as an interval consolidation problem. Multiple ranges
> may represent the same continuous time span, so the goal is to produce
> a minimal set of non-overlapping intervals.
>
> Since overlap depends only on neighboring intervals after ordering, I
> first sort by **start time**. Once sorted, every potential overlap
> must occur with the previous merged interval, allowing a single linear
> scan.
>
> During the scan, if the next interval starts before the current merged
> interval ends, I extend the current interval's end. Otherwise, I
> finalize the current interval and start a new one.
>
> Sorting dominates the complexity, giving **O(n log n)** time.

### Why Sort by Start?

Sorting guarantees that future intervals cannot begin earlier than the
current interval, making neighbor comparison sufficient.

### Production Examples

-   Calendar consolidation
-   Firewall rule optimization
-   Booking aggregation
-   Time-range compression

------------------------------------------------------------------------

# 2. Insert Interval

## Interview Answer

> Conceptually this is still a merge problem.
>
> The new interval simply participates in the same merging process.
>
> Since the existing intervals are already sorted, I process three
> phases:
>
> 1.  Copy intervals before the new interval.
> 2.  Merge all overlapping intervals.
> 3.  Copy remaining intervals.
>
> Every interval is processed exactly once, resulting in **O(n)** time.

### Production Examples

-   Calendar updates
-   Reservation modifications
-   Maintenance window insertion

------------------------------------------------------------------------

# 3. Non-overlapping Intervals

## Interview Answer

> This is an activity-selection problem rather than a merge problem.
>
> The objective is to maximize the number of intervals we keep.
>
> I sort by **end time** because keeping the earliest finishing interval
> always leaves maximum room for future intervals.
>
> When overlap occurs, I discard the interval that finishes later.

### Why Earliest Finish?

The earlier an interval ends, the more remaining timeline is available
for future intervals.

### Production Examples

-   CPU scheduling
-   Advertisement scheduling
-   Meeting planning
-   Job scheduling

------------------------------------------------------------------------

# 4. Meeting Rooms

## Interview Answer

> This is a concurrency problem.
>
> After sorting meetings by start time, I maintain a **Min Heap**
> containing ending times of active meetings.
>
> Before processing a meeting, I remove meetings that have already
> ended.
>
> The heap size represents currently active meetings.
>
> The maximum heap size equals the minimum number of meeting rooms
> required.

### Why Min Heap?

The meeting ending first is always the first room that becomes
available.

### Complexity

-   Time: O(n log n)
-   Space: O(n)

### Production Examples

-   Conference room allocation
-   Database connection pools
-   Kubernetes pods
-   Thread pools

------------------------------------------------------------------------

# 5. Line Sweep

## Interview Answer

> Instead of processing intervals directly, I convert them into events.
>
> -   Start → +1
> -   End → -1
>
> After sorting events, I traverse the timeline while maintaining the
> number of active intervals.
>
> Whenever only concurrency matters, event processing is often simpler
> than tracking intervals directly.

### Production Examples

-   Peak bandwidth
-   Concurrent users
-   Active sessions
-   API traffic monitoring

------------------------------------------------------------------------

# 6. Minimum Platforms

## Interview Answer

> Arrivals and departures are independent event streams.
>
> I sort both arrays separately and use two pointers.
>
> Every arrival increases platform usage, while every departure frees
> one.
>
> The maximum number of simultaneously occupied platforms is the answer.

### Why Not a Heap?

Two sorted arrays solve the problem with lower constant overhead.

------------------------------------------------------------------------

# 7. Employee Free Time

## Interview Answer

> The objective is to find the complement of occupied time.
>
> I first merge all employee schedules into one consolidated timeline.
>
> Every gap between merged intervals represents common free time.

### Production Examples

-   Team meeting scheduler
-   Doctor appointment systems
-   Maintenance planning

------------------------------------------------------------------------

# 8. Minimum Interval Covering Queries

## Interview Answer

> Here intervals are evaluated against query points instead of each
> other.
>
> I sort intervals by start time and queries independently.
>
> As I sweep through queries, I insert eligible intervals into a Min
> Heap ordered by interval length.
>
> Before answering each query, I remove expired intervals.
>
> The heap top always contains the smallest valid interval.

------------------------------------------------------------------------

# 9. Interval Intersection

## Interview Answer

> Both interval lists are already sorted.
>
> I use two pointers to compare the current intervals.
>
> The intersection begins at the larger start and ends at the smaller
> end.
>
> I then advance the interval that finishes first because it cannot
> intersect any future interval.

### Complexity

-   Time: O(n + m)

------------------------------------------------------------------------

# 10. Can Attend Meetings

## Interview Answer

> This is the simplest overlap detection problem.
>
> After sorting by start time, I compare every interval with its
> predecessor.
>
> If any interval starts before the previous interval ends, attending
> every meeting is impossible.

------------------------------------------------------------------------

# 11. Remove Covered Intervals

## Interview Answer

> Coverage differs from overlap.
>
> One interval completely contains another.
>
> I sort by ascending start time and descending end time.
>
> This ordering ensures larger intervals appear first, making covered
> intervals easy to detect.

------------------------------------------------------------------------

# 12. My Calendar (Online Interval Problem)

## Interview Answer

> Unlike offline interval problems, bookings arrive continuously.
>
> I maintain an ordered data structure such as a **TreeMap** or balanced
> BST.
>
> Each insertion checks only neighboring intervals for conflicts, giving
> **O(log n)** updates.

### Production Examples

-   Google Calendar
-   Hotel booking
-   Airline reservation

------------------------------------------------------------------------

# Principal Engineer Decision Framework

  Problem Type            Preferred Strategy
  ----------------------- ------------------------
  Merge Timeline          Sort by Start
  Insert Interval         Merge
  Remove Overlaps         Sort by End
  Peak Concurrency        Min Heap / Line Sweep
  Event Processing        Line Sweep
  Find Gaps               Merge then Gap
  Interval Intersection   Two Pointers
  Online Booking          TreeMap / Balanced BST
  Query on Intervals      Heap + Sweep

------------------------------------------------------------------------

# Principal Engineer Thinking Process

Instead of saying:

> "This is Meeting Rooms II."

Say:

> "This is a timeline concurrency problem. The objective is to determine
> the maximum number of simultaneously active intervals. A Min Heap
> efficiently tracks active intervals ordered by end time.
> Alternatively, a Line Sweep transforms intervals into events and
> computes peak concurrency. Both approaches are O(n log n). For dynamic
> updates, I would consider an Interval Tree or an ordered map."

This style demonstrates **pattern recognition, algorithm selection,
correctness reasoning, complexity analysis, and production awareness**,
which is exactly what Tier-1 Principal Engineer interviews evaluate.
