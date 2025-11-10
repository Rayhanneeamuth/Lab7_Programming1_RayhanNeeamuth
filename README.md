
---

## 🧩 Part I – weblog-analyzer Project

### 1.  Busiest Hours
Run:
```java
LogAnalyzer analyzer = new LogAnalyzer();
analyzer.analyzeHourlyData();
analyzer.printHourlyCounts();
The hours with the highest counts printed are the busiest.

2. Array of Persons
java
Copy code
Person[] people;
3. Array of Booleans
java
Copy code
boolean[] vacant;
4. hourCounts Usage
Used whenever the program stores or reads hourly access totals.
Square brackets (hourCounts[i]) indicate array indexing.

5. Correct Array Declarations
java
Copy code
int[] counts;
boolean[] occupied = new boolean[5000];
6. Assign Arrays
java
Copy code
readings  = new double[60];
urls      = new String[90];
machines  = new TicketMachine[5];
7. Number of Objects
java
Copy code
String[] labels = new String[20];
Creates one array object, not 20 Strings.

8. Wrong Array Creation
❌ double[] prices = new double(50);
✅ double[] prices = new double[50];

9. Loop Error (<=)
for(int hour = 0; hour <= hourCounts.length; hour++)
causes an ArrayIndexOutOfBoundsException.
Use < instead.

10. While-Loop Version
java
Copy code
int hour = 0;
while (hour < hourCounts.length) {
    System.out.println(hour + ": " + hourCounts[hour]);
    hour++;
}
11. Corrected printGreater
java
Copy code
public void printGreater(double[] marks, double mean) {
    for (int index = 0; index < marks.length; index++) {
        if (marks[index] > mean)
            System.out.println(marks[index]);
    }
}
12. Constructor with File Name
java
Copy code
public LogAnalyzer(String filename) {
    reader = new LogfileReader(filename);
    hourCounts = new int[24];
}
Use LogfileCreator to generate a test log file.

13-14. numberOfAccesses
java
Copy code
public int numberOfAccesses() {
    int total = 0;
    for (int count : hourCounts)
        total += count;
    return total;
}
15. busiestHour
java
Copy code
public int busiestHour() {
    int max = 0;
    for (int i = 1; i < hourCounts.length; i++)
        if (hourCounts[i] > hourCounts[max]) max = i;
    return max;
}
16. quietestHour
Same logic as above but checks for minimum value.

17. Tie Case
If several hours share the same max, the first occurrence is returned.

18. Busiest Two-Hour Period
java
Copy code
public int busiestTwoHourPeriod() {
    int max = 0, bestHour = 0;
    for (int i = 0; i < hourCounts.length - 1; i++) {
        int sum = hourCounts[i] + hourCounts[i+1];
        if (sum > max) { max = sum; bestHour = i; }
    }
    return bestHour;
}
⚙️ Part II – Refactoring & Arrays
19-20. Challenge Exercises
Extend LogEntry to expose day, month, year, and add a status code field (e.g., 200, 403, 404) for richer analytics.

21. LabClass Review
students is a collection of Student objects.

22. Array vs Collection
Fixed-size array: efficient if maximum class size known.

Collection: flexible when enrollment varies.
Use ArrayList in most cases for scalability.

23. Rewrite listAllFiles with for-loop
java
Copy code
for (int i = 0; i < files.size(); i++)
    System.out.println(files.get(i));
24. java.util.Arrays Methods
Method	Purpose (int [])
copyOfRange(a, s, e)	copies subarray [s,e)
binarySearch(a, key)	returns index of key or –1
fill(a, val)	sets all elements to val
sort(a)	sorts ascending

25. Examples
java
Copy code
int[] nums = {5,2,9,1};
Arrays.sort(nums);
int pos = Arrays.binarySearch(nums, 5);
int[] part = Arrays.copyOfRange(nums, 1, 3);
Arrays.fill(nums, 0);
🧮 Part III – automaton Project
26. Run Automaton
java
Copy code
AutomatonController ctrl = new AutomatonController();
ctrl.step();  // advances one step
ctrl.run();   // runs continuously
27. Reset Behavior
Calling reset() restores the original pattern; results repeat (deterministic).

28. Use of Arrays.fill
java
Copy code
Arrays.fill(state, 0);
Initializes all cells to 0.

29. Multiple 1-Cells
If several starting cells = 1, different but still deterministic patterns emerge.

30. Conditional Operator
java
Copy code
int left  = i == 0 ? 0 : state[i-1];
int right = i == state.length-1 ? 0 : state[i+1];
31. Why Use nextState
Using a separate array prevents overwriting old values needed for neighbor calculations.
Modifying state directly corrupts results.

32. Alternative Approach
Store previous and next values for three cells only.
However, using a full copy array is clearer and safer.

33. Simplified Update Loop
java
Copy code
int left = 0;
int center = state[0];
for (int i = 0; i < state.length; i++) {
    int right = i + 1 < state.length ? state[i+1] : 0;
    nextState[i] = (left + center + right) % 2;
    left = center;
    center = right;
}
34. calculateNextState
java
Copy code
private int calculateNextState(int left, int center, int right) {
    return (left + center + right) % 2;
}
Use in place of inline expression.

35. Alternative Rules
Examples:

java
Copy code
(left + right) % 2
(center + right + center*right + left*center*right) % 2
Since each of the 8 bits may be 0 or 1, there are 2⁸ = 256 unique rules.

36. Extend Array
Append one extra cell = 0 to avoid boundary tests.

37. Lookup-Table Patterns
Changing lookup table values alters evolution rules and automaton design.

38. Challenge – Wolfram Code
Add integer parameter (code 0–255) to Automaton constructor;
use bit operations to fill stateTable:

java
Copy code
for (int i = 0; i < 8; i++)
    stateTable[i] = (code >> i) & 1;
