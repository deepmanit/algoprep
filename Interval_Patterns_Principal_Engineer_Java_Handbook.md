# Interval Patterns for Tier-1 Principal Engineer Interviews (Java)

This handbook contains Java solutions and Principal Engineer
explanations for the most common interval problems.

## Covered Problems

1.  Merge Intervals (LC 56)
2.  Insert Interval (LC 57)
3.  Non-overlapping Intervals (LC 435)
4.  Meeting Rooms I
5.  Meeting Rooms II
6.  Interval Intersection (LC 986)
7.  Employee Free Time (LC 759)
8.  Remove Covered Intervals (LC 1288)
9.  Minimum Arrows to Burst Balloons (LC 452)
10. My Calendar I (LC 729)

------------------------------------------------------------------------

# 1. Merge Intervals

## Principal Engineer Thinking

Recognize this as timeline consolidation. Sort by start time so overlap
becomes a local property.

``` java
class Solution {
    public int[][] merge(int[][] intervals) {
        Arrays.sort(intervals,(a,b)->Integer.compare(a[0],b[0]));
        List<int[]> ans=new ArrayList<>();
        int[] cur=intervals[0];
        for(int i=1;i<intervals.length;i++){
            if(intervals[i][0]<=cur[1]){
                cur[1]=Math.max(cur[1],intervals[i][1]);
            }else{
                ans.add(cur);
                cur=intervals[i];
            }
        }
        ans.add(cur);
        return ans.toArray(new int[ans.size()][]);
    }
}
```

Time: O(n log n)

------------------------------------------------------------------------

# 2. Insert Interval

``` java
class Solution {
    public int[][] insert(int[][] intervals,int[] newInterval){
        List<int[]> ans=new ArrayList<>();
        int i=0;
        while(i<intervals.length && intervals[i][1]<newInterval[0])
            ans.add(intervals[i++]);
        while(i<intervals.length && intervals[i][0]<=newInterval[1]){
            newInterval[0]=Math.min(newInterval[0],intervals[i][0]);
            newInterval[1]=Math.max(newInterval[1],intervals[i][1]);
            i++;
        }
        ans.add(newInterval);
        while(i<intervals.length) ans.add(intervals[i++]);
        return ans.toArray(new int[ans.size()][]);
    }
}
```

------------------------------------------------------------------------

# 3. Non-overlapping Intervals

``` java
class Solution{
    public int eraseOverlapIntervals(int[][] intervals){
        Arrays.sort(intervals,(a,b)->Integer.compare(a[1],b[1]));
        int keep=1,lastEnd=intervals[0][1];
        for(int i=1;i<intervals.length;i++){
            if(intervals[i][0]>=lastEnd){
                keep++;
                lastEnd=intervals[i][1];
            }
        }
        return intervals.length-keep;
    }
}
```

------------------------------------------------------------------------

# 4. Meeting Rooms II

``` java
class Solution{
    public int minMeetingRooms(int[][] intervals){
        Arrays.sort(intervals,(a,b)->Integer.compare(a[0],b[0]));
        PriorityQueue<Integer> pq=new PriorityQueue<>();
        for(int[] m:intervals){
            if(!pq.isEmpty() && pq.peek()<=m[0]) pq.poll();
            pq.offer(m[1]);
        }
        return pq.size();
    }
}
```

------------------------------------------------------------------------

# 5. Meeting Rooms I

``` java
class Solution{
    public boolean canAttendMeetings(int[][] intervals){
        Arrays.sort(intervals,(a,b)->Integer.compare(a[0],b[0]));
        for(int i=1;i<intervals.length;i++)
            if(intervals[i][0]<intervals[i-1][1]) return false;
        return true;
    }
}
```

------------------------------------------------------------------------

# 6. Interval Intersection

``` java
class Solution{
    public int[][] intervalIntersection(int[][] A,int[][] B){
        List<int[]> ans=new ArrayList<>();
        int i=0,j=0;
        while(i<A.length && j<B.length){
            int s=Math.max(A[i][0],B[j][0]);
            int e=Math.min(A[i][1],B[j][1]);
            if(s<=e) ans.add(new int[]{s,e});
            if(A[i][1]<B[j][1]) i++;
            else j++;
        }
        return ans.toArray(new int[ans.size()][]);
    }
}
```

------------------------------------------------------------------------

# 7. Employee Free Time

Approach:

-   Flatten intervals
-   Sort by start
-   Merge
-   Return gaps

------------------------------------------------------------------------

# 8. Remove Covered Intervals

``` java
class Solution{
    public int removeCoveredIntervals(int[][] intervals){
        Arrays.sort(intervals,(a,b)->a[0]!=b[0]?a[0]-b[0]:b[1]-a[1]);
        int count=0,end=0;
        for(int[] in:intervals){
            if(in[1]>end){
                count++;
                end=in[1];
            }
        }
        return count;
    }
}
```

------------------------------------------------------------------------

# 9. Minimum Arrows to Burst Balloons

``` java
class Solution{
    public int findMinArrowShots(int[][] points){
        Arrays.sort(points,(a,b)->Integer.compare(a[1],b[1]));
        int arrows=1,end=points[0][1];
        for(int[] p:points){
            if(p[0]>end){
                arrows++;
                end=p[1];
            }
        }
        return arrows;
    }
}
```

------------------------------------------------------------------------

# 10. My Calendar I

``` java
class MyCalendar{
    private TreeMap<Integer,Integer> map=new TreeMap<>();
    public boolean book(int start,int end){
        Integer floor=map.floorKey(start);
        if(floor!=null && map.get(floor)>start) return false;
        Integer ceil=map.ceilingKey(start);
        if(ceil!=null && ceil<end) return false;
        map.put(start,end);
        return true;
    }
}
```

------------------------------------------------------------------------

# Principal Engineer Interview Summary

-   Merge timeline → Sort by Start
-   Remove overlap → Sort by End
-   Peak concurrency → Min Heap or Line Sweep
-   Online bookings → TreeMap
-   Two sorted interval lists → Two Pointers
-   Find gaps → Merge then Gap

Always explain: 1. Problem classification. 2. Why the algorithm fits. 3.
Complexity. 4. Production use cases.
