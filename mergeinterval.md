# Interval Problems Master Guide (Java) -- Tier-1 Principal Engineer

## Core Mental Model

Think of every interval as an event on a **timeline**.

    Time ---------------------------------------------------->

    [1------5]
            [4------8]
                      [9------12]

Every interval problem usually asks one of these:

-   Merge intervals
-   Count overlaps
-   Remove overlaps
-   Find gaps
-   Find maximum overlap
-   Find active intervals
-   Schedule optimally

------------------------------------------------------------------------

# Step 1: Choose the Right Sorting Strategy

There are only four common choices:

-   Sort by **start**
-   Sort by **end**
-   Sort starts and ends separately
-   No sorting

Choosing the correct ordering usually determines the solution.

------------------------------------------------------------------------

# Pattern 1 -- Merge Intervals

### Idea

Sort by start time.

If the next interval starts before the current one ends, merge them.

Otherwise, store the current interval and move on.

### Java

``` java
Arrays.sort(intervals, (a, b) -> Integer.compare(a[0], b[0]));

List<int[]> result = new ArrayList<>();

int[] current = intervals[0];

for (int i = 1; i < intervals.length; i++) {

    if (intervals[i][0] <= current[1]) {
        current[1] = Math.max(current[1], intervals[i][1]);
    } else {
        result.add(current);
        current = intervals[i];
    }
}

result.add(current);
```

Complexity

-   Time: O(N log N)
-   Space: O(N)

------------------------------------------------------------------------

# Pattern 2 -- Insert Interval

Insert the new interval and merge.

If the input is already sorted, you can merge in one pass.

Think:

    Insert
    ↓

    Merge

------------------------------------------------------------------------

# Pattern 3 -- Non-overlapping Intervals

Goal:

Remove the minimum number of intervals.

### Greedy Insight

Always keep the interval that finishes earliest.

Sort by end time.

``` java
Arrays.sort(intervals,
        (a,b)->Integer.compare(a[1], b[1]));
```

Complexity

-   O(N log N)

------------------------------------------------------------------------

# Pattern 4 -- Meeting Rooms

Goal

Find maximum simultaneously active meetings.

### Solution

Sort by start.

Maintain a Min Heap of ending times.

``` java
PriorityQueue<Integer> pq = new PriorityQueue<>();

Arrays.sort(intervals,
        (a,b)->Integer.compare(a[0], b[0]));

for (int[] meeting : intervals) {

    if (!pq.isEmpty() && pq.peek() <= meeting[0]) {
        pq.poll();
    }

    pq.offer(meeting[1]);
}

return pq.size();
```

Complexity

-   O(N log N)

------------------------------------------------------------------------

# Pattern 5 -- Line Sweep

Convert every interval into two events.

    Start  -> +1

    End    -> -1

Example

    [1,4]

    [2,5]

    [3,7]

Events

    1  +1

    2  +1

    3  +1

    4  -1

    5  -1

    7  -1

Sort events.

Walk left to right.

    active += delta

Applications

-   Meeting Rooms
-   Peak concurrent users
-   Peak bandwidth
-   Maximum servers
-   Calendar booking

------------------------------------------------------------------------

# Pattern 6 -- Minimum Platforms

Separate arrivals and departures.

Sort both arrays.

Use two pointers.

    arrival < departure

    platform++

    departure <= arrival

    platform--

------------------------------------------------------------------------

# Pattern 7 -- Employee Free Time

Merge all intervals first.

Find the gaps.

    Merged

    [1,5]

    [8,10]

    Gap

    5 -> 8

------------------------------------------------------------------------

# Pattern 8 -- Minimum Interval Covering Queries

Sort intervals.

Sort queries.

Maintain a heap of valid intervals ordered by interval length.

Answer each query using the smallest active interval.

------------------------------------------------------------------------

# Principal Engineer Mental Model

    Interval Problem
            |
            +-----------------------------+
            |                             |
    Need merged?                    Need count?
            |                             |
    Merge Interval               Meeting Rooms
    Insert Interval              Maximum Overlap
    Employee Free Time           Platforms
                                  |
                            Heap / Line Sweep

Need optimal schedule?

→ Sort by END

Need merged timeline?

→ Sort by START

Need concurrent intervals?

→ Heap or Line Sweep

Need gaps?

→ Merge then Find Gaps

Need active intervals?

→ Event Processing

------------------------------------------------------------------------

# Interview Decision Tree

    Interval Question
            |
    Is overlap important?
            |
          YES
            |
    Need merged?
            |
          YES ---> Merge Interval
            |
           NO
            |
    Need maximum overlap?
            |
          YES ---> Heap / Line Sweep
            |
    Need remove intervals?
            |
          YES ---> Sort by END
            |
    Need gaps?
            |
          YES ---> Merge then Find Gaps

------------------------------------------------------------------------

# Cheat Sheet

 | If interviewer says...    | Think immediately                    |
| ------------------------- | ------------------------------------ |
| Merge overlapping         | Sort by start                        |
| Insert interval           | Merge                                |
| Meeting rooms             | Min Heap                             |
| Platforms                 | Two pointers                         |
| Remove overlaps           | Sort by end                          |
| Schedule maximum meetings | Earliest finish time                 |
| Employee free time        | Merge → gaps                         |
| Peak concurrency          | Line sweep                           |
| Max active sessions       | Events (+1/-1)                       |
| Calendar booking          | TreeMap / Line sweep / Interval Tree |

------------------------------------------------------------------------

# Principal Engineer Interview Answer

Instead of saying:

> This is Meeting Rooms II.

Say:

> This is a timeline concurrency problem. I need to determine how many
> intervals are simultaneously active. A Min Heap tracks active
> intervals ordered by end time, while a Line Sweep converts intervals
> into start/end events. Both provide O(N log N) solutions. If updates
> were dynamic, I'd consider an Interval Tree or an ordered map.

This demonstrates algorithmic reasoning rather than memorization.
