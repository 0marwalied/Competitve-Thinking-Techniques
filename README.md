# Thinking Techniques

## Contents

1. [Tackling a Problem](#tackling-a-problem)
2. [Thinking on Paper, Not on the PC](#thinking-on-paper-not-on-the-pc)
3. [Brainstorm, Rank, Approach](#brainstorm-rank-approach)
4. [Thinking Concretely, Symbolically, Pictorially](#thinking-concretely-symbolically-pictorially)
5. [Problem Constraints](#problem-constraints)
6. [Problem Abstraction](#problem-abstraction)
7. [Problem Reverse](#problem-reverse)
8. [Problem Simplification](#problem-simplification)
9. [Thinking Incrementally](#thinking-incrementally)
10. [Problem Domain Re-interpretation](#problem-domain-re-interpretation)
11. [Search Space and Output Analysis](#search-space-and-output-analysis)
12. [Observations Discovery](#observations-discovery)
13. [Misc, Solution Verification, Implementation](#misc-solution-verification-implementation)
14. [Error Inspection, History Recording, Contest Strategy](#error-inspection-history-recording-contest-strategy)
15. [Let's Put It All Together](#lets-put-it-all-together)
16. [ACM Algo Sheet (PDF)](ACMAlgoSheet.pdf)

---

## Tackling a Problem

**Video:** [YouTube](https://youtu.be/fd0Ebfa_mJ0)

### Before tackling a problem, you should be

- Ready / Relaxed
- Active, as if you are in a contest
- In a challenge spirit
- Don't rush / Don't panic
- Check your watch: monitor your progress

### Solving a problem in stages

1. Reading and correctly "understanding" the problem statement
2. "Thinking" of a solution, then verifying it
3. Coding
4. Debugging, if necessary
5. Testing

### Your overall performance depends on every stage

- The better you are in one of the stages, the better your overall performance.
- So your practice plans must care about all the stages.
- Always measure the time you spend in every phase. This helps you find your problems.
- The training must be varied, and you should focus on your weaknesses.
- Another dimension of performance is your speed.

### Reading the Problem Statement

Although we read it fast, it is one of the most popular reasons for **<ins>failure!</ins>**

The best way to avoid that is to be organized, to have a **<ins>DISCIPLINE</ins>** while reading: a systematic way of reading.

1. Read the problem **<ins>slowly</ins>** and think about each statement.
   1. Make sure no statement **<ins>conflicts</ins>** with what you understood overall.
   2. Re-think a statement if it seems **<ins>tricky</ins>**.
   3. Number all important details.
2. In some problems, constraints are clear (e.g. TopCoder & IOI); sometimes they are not.
   1. Each time you read a constraint in the middle of the description, write it beside you.
   2. Never ignore any constraint, especially unusual ones `(e.g. 2 * (a+b) < c)`. Try to know why such constraints exist.
   3. Sometimes constraints make the problem a special case of a general one. While the general one may not be solvable, **<ins>a specific one could be</ins>**.
   4. Ignoring constraints may push you to approach a problem trivially while it needs careful work `(n <= 10^18)`.
   5. Ignoring constraints may push you to approach a problem in a complicated way while it could be solved trivially `(n <= 10)`.
   6. Sometimes constraints are not direct:
      - Find a triangle angle with 2-digit precision → `360 * 10^2` values `(angle * 10^precision)`.
   7. Sometimes more input-space analysis is needed:
      - Given a string of `(a, b, c)` chars & `length <= n` → we have `3^n` possible strings.
3. Trace the samples, as long as they are traceable.
   1. Many times students write solutions and find the samples **<ins>don't work</ins>**. They have to debug:
      1. Sometimes they have code mistakes and the original idea is correct.
      2. Sometimes they have code mistakes and the original idea has some flaws.
      3. Sometimes they have code mistakes and the **<ins>original idea is incorrect!</ins>**
   2. Sometimes samples are trivial and mislead you.
4. If the text is not small, re-read the problem statement **<ins>once</ins>**. **<ins>Make sure you have the full picture</ins>**.
5. Think about missed cases. Most of the time, authors don't include all basic cases in the samples.
6. **<ins>Think about boundary & special cases</ins>**. They are a big source of **<ins>WAs & RTEs</ins>**.
   1. Think about the **<ins>smallest</ins>** boundaries `(e.g. n = 0, 1, 2 - R*C = {1*1, 1*2, 2*1, 2*2} - str = "", str = "a", ...)`
   2. Think about the **<ins>largest</ins>** boundaries `(e.g. n = MAX, array is full, string has max characters, ...)`
   3. Think about **<ins>special</ins>** cases `(array filled with zeros, ...)`
7. Tips:
   1. **<ins>NEVER assume</ins>** something that is not mentioned.
      - E.g. given `a <= 100`, then `a` may be `< 0`.
      - E.g. find the count in range `[a, b]`, then `b` may be `< a`.
   2. Make sure you know exactly what the output is and its "format".

---

## Thinking on Paper, Not on the PC

**Video:** [YouTube](https://youtu.be/olcmPKZNqnM)

- Remember the comfort zone? When you move from an **<ins>easy</ins>** to a **<ins>medium</ins>** to a **<ins>hard</ins>** problem, you suffer more.
  - The more complex the problem, the MORE thinking it needs.
- One of the main problems is that **<ins>coders love PCs</ins>** and **<ins>love solving on the machine</ins>**.
  - In many cases, this pushes them to write the solution without doing all the necessary steps first `(e.g. verifying the idea/order)`.
  - The mind gets **<ins>bound to the PC</ins>** and keeps doing "workarounds" to fix the idea/code.
- It is much better to think on paper, away from the PC. **<ins>Sketch the FULL idea</ins>** and **<ins>verify</ins>** it.
- Same for implementing a hard problem: think more about the code before writing it.
  - _Write the code on paper, make the paper compile 😂_
- Your inner voice will tell you coding on the PC is faster. **<ins>Tell it NO</ins>**: this is not an easy idea/code for me.
- If you sketched a code/idea and later discovered a mistake in it, **<ins>LEAVE the machine</ins>**.
  - **<ins>Go back to paper</ins>** and repeat your life cycle. **<ins>NEVER think on the PC</ins>**.
- Finally, in a real ICPC contest, teams are of 3 with 1 PC. When you think on paper, **<ins>you save team time</ins>**.
  > The team that is good at thinking on paper has 15 hours during the contest, not only 5 hours.

---

## Brainstorm, Rank, Approach

**Video:** [YouTube](https://youtu.be/7z1498LTCgg)

- Many times, contestants start thinking about a problem, find an idea `(e.g. let's do it with DP)` and start **<ins>"DIVING"</ins>**.
  - By diving I mean: they keep trying to solve the problem based on one idea, but time passes with no output!
    - In other words, you are **<ins>"STUCK in thinking"</ins>**.
    - Sometimes the idea is correct, but they haven't studied enough algorithms to know how to continue.
    - Sometimes the idea is correct, but they don't make enough observations.
    - Sometimes the approach is correct (e.g. it is DP), but the idea itself is wrong (you need to think of another recurrence).
    - Sometimes the approach is incorrect, and you need to think differently.

### How to avoid getting stuck?

- It is very important to **<ins>BRAINSTORM different solutions</ins>** that may work, before focusing on one way.
  - E.g. Given ... find the minimum X? Think that **<ins>DP</ins>**, **<ins>greedy</ins>**, **<ins>Min Cut</ins>**, **<ins>B & B</ins>** or some **<ins>ad hoc</ins>** idea MAY do it.
    1. **<ins>RANK your guesses</ins>** based on your analysis.
    2. APPROACH the problem using the most probable idea (which may be wrong).
    3. **<ins>Keep your eyes on the TIME</ins>**. When did you start tackling it this way?
    4. After a little analysis, **<ins>rethink your ideas' RANK</ins>**. Is the current approach still the best?
- **<ins>No idea is a bad idea</ins>**
  - Even if you think an idea is ridiculous or will never work, **<ins>give it a try</ins>**.
  - E.g. in many hard DPs, one thinks the state is too big to handle... and then an observation appears! A sparse space is possible! The problem is doable!

---

## Thinking Concretely, Symbolically, Pictorially

**Video:** [YouTube](https://youtu.be/Tm_Vlkv4mOo)

### Concretely

Thinking/solving **<ins>concretely</ins>** means **<ins>solving the problem using examples</ins>** (e.g. evaluating the series).

- E.g. you are given a formula `F(n)` for a sequence: `3 * (n+5) * (n+6) / 2 + 4`.
- You start to enumerate its values (`4 67 88 ...`), then work on those values.
- Typically easy and natural.
- Helps a lot in tough **<ins>pattern problems</ins>**.
- It bounds your mind to the given example. Carefully consider other examples.

![Concrete](https://github.com/mostafa-saad/ArabicCompetitiveProgramming/blob/master/05%20Thinking%20Techniques/Algorithms_Practice_06_Thinking_Concretely_Symbolically_Pictorially/Concerete.png?raw=true)

### Symbolically

Thinking/solving **<ins>symbolically</ins>** means representing everything with symbols instead of working with actual objects.

- E.g. you are given a formula `F(n)` for a sequence: `3 * (n+5) * (n+6) / 2 + 4`.
  - Let `F1(n) = (F(n) - 4) / 3 = (n+5) * (n+6) / 2`
  - Let `F2(n) = F1(n-5) = n * (n+1) / 2` ... a popular sequence
- Here we **<ins>work over symbols, not concrete values</ins>**. E.g. `X[i-1] + X[i+1] >= 2 * X[i]` for every `1 <= i <= n-1`.
- The more you train on it, the better you recognize solutions. Your abstraction ability improves too.
- **<ins>Sometimes, you can't recognize the solution without it!</ins>**

![Symbolic](https://github.com/mostafa-saad/ArabicCompetitiveProgramming/blob/master/05%20Thinking%20Techniques/Algorithms_Practice_06_Thinking_Concretely_Symbolically_Pictorially/Symbolic.jpg?raw=true)

### Pictorially

Thinking/solving **<ins>pictorially</ins>** means **<ins>drawing the problem elements</ins>** and their relations, and figuring out properties from the **<ins>visualization</ins>**.

- You could visualize the input elements and their relations.
- You could visualize the nature of the output.
- Many times, it appears together with the **<ins>concrete or symbolic</ins>** way.

![Pictorial](https://github.com/mostafa-saad/ArabicCompetitiveProgramming/blob/master/05%20Thinking%20Techniques/Algorithms_Practice_06_Thinking_Concretely_Symbolically_Pictorially/Pictorial.jpg?raw=true)

![Symbolic + Pictorial](https://github.com/mostafa-saad/ArabicCompetitiveProgramming/blob/master/05%20Thinking%20Techniques/Algorithms_Practice_06_Thinking_Concretely_Symbolically_Pictorially/SymbolicPictorial.jpg?raw=true)

---

## Problem Constraints

**Video:** [YouTube](https://youtu.be/6Fx8T_NBA7Q)

- Sometimes the problem constraints are the clue. Many times they guide how complex the algorithm should be! Rarely misleading.
  - `N = 10` is not like `N = 100`, not like `N = 10^12`, not like `N = 10^18`.
- Constraints may be traditional: `3 <= N <= 50`. Sometimes they are problem-domain specific: `max(2*a + b, c) < d`.
  - The domain-specific ones are critical. Never ignore them if you don't understand why the constraint is there.
  - Many times, such constraints make a special problem out of a general one. **<ins>Ignoring them is a fatal mistake</ins>**.
- Do you remember the **<ins>complexity table</ins>**? Some estimations that may help:

| N               | Complexity         | Possible Algorithms & Techniques                                                             |
| --------------- | ------------------ | -------------------------------------------------------------------------------------------- |
| 10<sup>18</sup> | O(log N)           | Binary & Ternary Search / Matrix Power / Cycle Tricks / Big Simulation Steps / Values ReRank |
| 100,000,000     | O(N)               | A linear solution - may be a greedy algorithm                                                |
| 40,000,000      | O(N log N)         | Linear # calls to Binary & Ternary Search / Pre-processing & Querying / D & C                |
| 10,000          | O(N<sup>2</sup>)   | Ad hoc / DP / Greedy / D & C / B & B                                                         |
| 500             | O(N<sup>3</sup>)   | Ad hoc / DP / Greedy / ...                                                                   |
| 90              | O(N<sup>4</sup>)   | Ad hoc / DP / Greedy / ...                                                                   |
| 30 – 50         |                    | Search with pruning - Branch and Bound                                                       |
| 40              | O(2<sup>N/2</sup>) | Meet in the Middle                                                                           |
| 20              | O(2<sup>N</sup>)   | Backtracking / Generating 2<sup>N</sup> Subsets                                              |
| 11              | O(N!)              | Factorial / Permutations / Combination Algorithm                                             |

- Sometimes the constraint is misleading, a "fake" limit:
  - E.g. what is the rightmost digit of `n!` where `n < 10^18`? Starting from `n = 5`, the answer is zero!
  - Say you need to calculate `F(n)` where `n < 10^9`. By analysis you discover that `F(n > 20)` is constant, and `n <= 20` is brute-forceable!
- A trivial example of elimination is combination: `C(1000, 997) = 1000! / (997! * 3!) = (998 * 999 * 1000) / 6`.
  - Generally, your target calculations can be highly simplified.

---

## Problem Abstraction

**Video:** [YouTube](https://youtu.be/F0hmrbOW8nw)

- **<ins>"Problem Abstraction"</ins>** is a great tool to get a different view of the problem, where you **<ins>redefine the problem in very "general" terms, AWAY from the problem domain</ins>**.
- E.g. the problem talks about a set of words, and we can translate a word to another according to a cost function. What is the minimal cost to convert string A to string B?
  - Problem abstraction: graph node = word, edge cost = cost function. What is the "shortest path" from node A to node B?
- The power of abstraction is that it drops the problem domain (dictionary words in the example) and gives you a general definition.
  - Our minds are filled with the basic algorithms' definitions, so we recognize the target algorithm FASTER.
- So whenever you get a problem, think of ways to abstract it. You could reach the correct algorithm faster than you imagine.
- But never drop the original problem. Sometimes your abstraction drops an important domain consideration.
  - E.g. given a set of points in Euclidean space, find a path with the given criteria. Abstracting the problem to a general graph loses the Euclidean space, which was the **<ins>CLUE!</ins>**
  - E.g. the given graph is bipartite and your abstraction dropped this feature.

---

## Problem Reverse

**Video:** [YouTube](https://youtu.be/0wlc8Rhyybo)

- Problem **<ins>reverse</ins>** is to **<ins>think backward in the problem definition</ins>**.
- E.g. what is the probability that event `X` occurs?
  - Reverse: what is the probability of event `~X`? Answer is `1 - P(~X)`. Sometimes calculating `~X` is far easier than `X`.
- E.g. we have `2^N` subsets. Find subsets with property `X` (e.g. # 1s is 5).
  - Reverse: find subsets with property `~X` (e.g. # 1s != 5). Answer = `2^N - count(~X)`.
- E.g. find the minimum summation (many times min/max are interchangeable).
  - Reverse: `Total - Maximum Summation`.
- E.g. given an increasing/decreasing generated sequence (say Fibonacci) and a value, what is its index in the sequence?
  - Reverse: given an index, can you get its value? If so, binary search on the index until you find the value's index.
- Sometimes a problem is solvable through its main definition or its reversed one.
- Sometimes the ONLY way to solve it is its reverse.

---

## Problem Simplification

**Video:** [YouTube](https://youtu.be/x1rCxxKfFbM)

Sometimes, thinking about a simpler or special version of the given problem helps you build up your intuition.

### Case 1: Problem to Sub-Problems

- In many cases, especially hard problems, a problem may be **<ins>decomposed into other sub-problems</ins>**.
- Realizing these sub-problems may be easy or hard. **<ins>Sometimes, a problem can be divided in many ways</ins>**.
- Sometimes problems occur:
  - You keep trying the sub-problem with no hope!
  - **<ins>Always remember, you are JUST solving a sub-problem you invented.</ins>**
  - If you can't do it, maybe you need to think of another sub-problem... or tackle it in a totally different way.

### Case 2: From Simple to Complex

Sometimes you can think about a special problem/case, then try to update the solution for the general problem/case.

- E.g. the problem mentions 3 constraints on the returned output. What if there are no constraints? What if only the 2nd constraint?
- E.g. given an `R*C` 2D array? What if `1*1`? `1*2`? `2*1`? `2*2` ... increment to ... `R*C`.
- E.g. given a polygon? What if it is just a triangle? What if it is convex?
- E.g. a game consists of N players? What if 1 player? 2? 3 ... N players?
- E.g. given a graph? What if it is a chain graph? What if a DAG? What if a tree?
- E.g. given a 3D shape/array? What if 1D? What if 2D? 3D?
- E.g. given a set of rectangles covering a big space? What if their coordinates are small?
- E.g. find the answer in a given base? What if the base is only 10? What if the base is a prime number?
- **<ins>In many cases, simplification is ad hoc: think how to start with a simple state.</ins>**

Sometimes problems occur:

- E.g. you started to solve the polygon problem for the convex case, BUT the convex case couldn't be incremented!
- E.g. you started to solve the graph problem for the DAG case, BUT the DAG case couldn't be incremented!

**<ins>Always have a vision</ins>** of how a special case may be incremented. **<ins>Don't consume a lot of time without return!</ins>**

### Case 3: Simplification by Assumptions

**<ins>The idea is to make some assumptions that make the problem easier, or a special case of the general one.</ins>**

- Say you have to find X, Y and Z and use them to evaluate `F(X, Y, Z)`.
  - You get confused trying to think about all of them together.
  - Start making temporary assumptions to get thoughts about the solution. E.g. what if we SOLVED X, how do we find Y and Z?
  - Found it harder? Think: what if we SOLVED X & Y, how do we find Z?

### Summary

- Generally, **<ins>problem simplification helps when you can't start with an idea and are stuck.</ins>** It opens up our brains to think creatively and encourages solutions.
- Finally, the more experience you gain, the harder the problems you can attack directly without simplifying them.

---

## Thinking Incrementally

**Video:** [YouTube](https://youtu.be/5zILiqyQ2ts)

**<ins>An incremental algorithm processes the input step by step. In each step, it finds a way to update the old state with the new item.</ins>**

### Example: Sorting

Given N unordered numbers, find a sorting algorithm. To think incrementally:

> Say we have sorted the first `m` items. How do we add item `m+1` and update the array to be sorted again?

If we manage to do that, we have found an algorithm.

Let's say the array is `10 2 7 4 15`, and we have sorted the first 3 elements (`2 7 10`). Can we add the 4th element (`4`)?

YES: move it backward until it finds an element smaller than it.

```text
2 7 10 4   NO
2 7 4 10   NO
2 4 7 10   YES
```

This is the **<ins>Insertion Sort</ins>** algorithm.

### Example: Expected Array After K Random Swaps

Given an array, we perform K swap operations selected randomly. What is the expected array?

> Say we have the answer array after `m` swaps. How do we update it for swap `m+1`?

Let's say we have the array `a b c d`. A position has probability `prop1` to be selected in a swap, and `prop2` to not be.

Now let's build the answer incrementally, updating the array step by step. Each position is either swapped with one of the other `n-1` values, or not swapped. Using the normal expectation equation:

```text
a' = a*prop2 + b*prop1 + c*prop1 + d*prop1   (first position)
b' = a*prop1 + b*prop2 + c*prop1 + d*prop1   (second position)
```

Repeat `k` times. (SRM575-1-2)

In many cases, **<ins>incremental thinking needs the data sorted</ins>**, as the idea is based on growing the solution.

### Example: Convex Hull

Given N points in 2D space, find their convex hull.

> If we have the convex hull of the first `m` points, how do we add point `m+1` and update to the next convex hull?

CAN'T!

Let's sort the points relative to a corner point. Can we do the update now? YES.

### Example: Expected Power of Bombs

Given a set of squares `{(-R, -R), (R, R)}`, a random bomb is put inside each square. The power of a point is `X^2` (`X` = number of bombs at that point). Total power is the sum of all points' power. What is the expected power?

Sort the rectangles by `R`. Say we have the expected power of the first `m` rectangles. How do we update for the next one? (SRM526.5-1-2)

### Notes

- Sometimes the incremental algorithm's order is big, as the update operation is costly. If the order doesn't matter, consider randomizing the input; sometimes it helps.
- Sometimes the update from one state to the next is systematic, so we can model it as a matrix and perform matrix power to get all incremental steps zipped into one matrix.

---

## Problem Domain Re-interpretation

**Video:** [YouTube](https://youtu.be/9fwHOeebIgc)

A problem may have a domain. E.g. given N cities, find a path from A to B. This problem lies in the graph theory domain.

What if the cities are in Euclidean space? Then we have 2 involved domains: graph and geometry.

Sometimes the solution requires you to **<ins>re-interpret the problem</ins>** in another domain. This is not always doable, but it may be the clue.

### Example: Geometric

Say we have teams in ICPC competitions. Each team has strength `(a, b)`. A team beats another if both `a1 > a2` and `b1 > b2`.

The solution internally requires knowing how many teams I can beat. This is doable in `O(n^2)`. What if `n` is very big? Can you re-interpret this problem's domain?

Yes, geometrically! Imagine a plane where points are strengths `(a, b)`. A team with `(a, b)` beats the teams in the rectangle `(a+1, b+1) - (MAX_A, MAX_B)`. Find a way to count them FAST.

### Example: Geometric (Convex Sequence)

Given a sequence `S` of integers and an operation that decreases an item by 1, what is the minimum number of operations to make this sequence convex `(e.g. S[i-1] + S[i+1] >= 2 * S[i], for each i)`?

Imagine a plane where points are `(idx, S[idx])`... start to draw lines from the ith point to... and do... (don't care about the details).

### Example: Mathematical

You are given a set of states, each represented in terms of other sub-states. Evaluate the value of a given state.

Let's re-interpret it mathematically. Let each state be a variable, so we have N variables. Construct a matrix of the variables' relations. Gaussian elimination is the solution... (don't care about the details).

### Example: Graph

Given a set of boxes, each box has a key and is opened by a certain key. Given a starting key, can you open all of them?

- Let's re-interpret it as a graph. Think of keys as graph nodes. We start from a certain node (key). We move from one key to another by opening a box. The solution is now an Eulerian path.
- Alternatively, think of boxes as nodes, with an edge from box to box if it holds its key. Add an extra source node for the starting key.

---

## Search Space and Output Analysis

**Video:** [YouTube](https://youtu.be/YUIwEX8UEN0)

One of the important ways to tackle a problem is to start from the **<ins>output and analyze it and its space</ins>**.

When we are solving a problem, there could be many candidate solutions for it.

- A candidate solution is a member of a set of possible solutions to a given problem.
- A candidate solution does not have to be the target solution to the problem: it is just part of the set that satisfies all constraints.
- The space of all candidate solutions is called the feasible region, feasible set, **<ins>SEARCH SPACE</ins>**, or solution space.
- Every candidate solution `C` is good IFF `satisfyConstraints(C) = TRUE`.
- Every candidate solution `C` is mapped to `F(C)`, which is the evaluation of this `C`.

There are 3 things to consider:

- Let `S = {C1, C2, ...}` be the set of candidate solutions.
- Let's define `F(C)` according to the problem statement.
- Let `F(C) = O`, the output of the function.

We need to think about:

1. **Search space size** `|S|`: # of candidate solutions
2. **Nature of `F`**: the function that generates the output
3. **Output bounding**: the output of the function

### Search Space Size |S|

Sometimes the whole search space size `|S|` is small enough to brute force it.

- Brute-force search (exhaustive search) is to systematically enumerate all possible candidates for the solution and check whether each candidate satisfies the problem's statement.

E.g. given an array of length `N = 1000`, what is the maximum difference between a pair of numbers?

- What is the search space? It seems we could try every pair and maximize among them.
- Then we try `N^2` pairs, overall `10^6` solutions, which is doable! So brute force is enough.

Let's say the array is `2 5 1 4`. Then we try:

```text
C            : (2, 5)  (2, 1)  (2, 4)  (5, 1)  (5, 4)  (1, 4)
F(C) = |A-B| :   3       1       2       4       1       3
```

The best `C` is `(5, 1)` with `F(C) = 4`.

What if `N = 100000`? Then we have `10^10` pairs! Exhaustive search is impossible, as in many typical problems.

Then we need to think of better ways. A better algorithm may be many things! Let's make an observation:

- **Observation:** the maximum difference is between the smallest and the largest number!
- So if we sort the array, `last - first` is the solution.
- Sorting is `O(n log n)`, so `10^5` is doable.
- Sorted array: `1 2 4 5`. Solution is `5 - 1 = 4`.

Sometimes we implement the exhaustive search, but use lots of tricks to make it run in time, e.g. search space pruning, branch and bound, memoization...

### Nature of the Target Function

We need to think about the requested function. Sometimes it follows popular styles, and sometimes it is ad hoc. Let's see some cases.

- **Decision problems (True / False)**
  - 2-SAT, Bellman difference constraints, games (Nim/Grundy), graph conflict? Is it bipartite? Does a system of linear equations have a solution?
- **Optimization problems:** find the minimum/maximum `F()`?
  - First, think about all the algorithms that can do optimization:
    - Common: BF, DFS, BFS, DP, Greedy, Binary/Ternary Search, D & C, B & B, RMQ/LCA, Line Sweep, MCMF...
    - Minimization: Min Cut / Vertex, MST, Dijkstra, Convex Hull...
    - Maximization: Max Flow, Max Independent Set, GCD...
- **Counting problems**
  - E.g. DP, combinations, permutations, inclusion-exclusion, matrix power.
  - In counting problems, especially DP problems, the answer may be computed in different ways. One of them may be the clue.

E.g. say we have `M` segments, each of length `L`, and want to know how many configurations there are:

- You could think the data is built layer by layer, and the next layer connects with something in the old layer (3 layers).
- You could think of the segments in traversal order, from left to right... going bottom and up.

```text
---1---     --4----     ---6---       ---10---
   ---2---                ---7--- ---9---
        --3---      --5---     ---8---
```

Generally, we need to think about `F` and its nature, especially in ad hoc cases.

**Equation reformulation**

- In many cases an equation can be extracted (if not given explicitly), and reformulating it makes the solution clear.
- Nested and triple linear summations will most probably be reformulated.

### Output Bounding

It is very important to bound the output of the function `F`, i.e. bound its min value and/or its max value.

- In many cases, this is the clue. You may estimate different bounds based on your needs.
- E.g. say we can solve it with an `O(n log n)` algorithm if we manage to bound the output to `< 100000`. Then that bound is enough, ALTHOUGH the correct bound is `5000`.

#### Example: SRM522-1-2 (CorrectMultiplication)

Given `a`, `b`, `c`: find the minimum value of `|A - a| + |B - b| + |C - c|`, where `A`, `B` and `C` are positive integers satisfying `A * B = C`.

- Once with `a, b, c <= 10^6`
- Once with `a, b, c <= 10^9`

You could think of 2 equivalent things to bound: `(A, B, C)` or `RESULT = |A - a| + |B - b| + |C - c|`.

Clearly, bounding `RESULT` bounds the 3 variables, especially due to the nature of multiplication.

- What is the best `RESULT`? `A = a, B = b, C = c`, then `RESULT = 0`.
- What is the worst `RESULT`? `A = 1, B = 1, C = 1`, then `RESULT = a + b + c - 3`.

How does the worst case bound `A`, `B` and `C`?

- Let `C = RESULT + c`. Then `|C - c| = |(a + b + c - 3) + c - c| = |a + b + c - 3|`.
  - So clearly, `C` must be `<= RESULT + c`.
  - Similarly: `A <= RESULT + a` and `B <= RESULT + b`.
- Then for every `A <= RESULT + a` and every `B <= RESULT + b`, do a check! This will never run in time!
- We know that `A * B = C`, so `A <= C` and `B <= C`. Then `A <= RESULT + c` and `B <= RESULT + c` too. Doesn't help!
- Use more of `*`: let `A = X`, then `B <= C / X`. So `B` is tightly bounded by the value of `A`.
- Then for every `A <= RESULT + c` and every `B <= C / A`, do a check. This fits the `<= 10^6` case ONLY.
- The interesting thing is that, given `A`, we can approximate `B = c / A`. It could be a fraction, so try `-1`, `+1`. Still only fits `10^6`.

Let's think about multiplication more! `12 = 1*12, 2*6, 3*4, 4*3, 6*2, 12*1`

- Wait, after `sqrt` the pairs repeat what is before it! `A` and `B` are the 2 factors of `C`.
- So we only need to try `A` up to `sqrt(RESULT + c)`. In a real contest, you don't need to know `RESULT + c` exactly. Assume it is even `10^10`!
- Trying `A` only up to `sqrt` misses the cases where it is after `sqrt`. So swap `(a, b)` and do the same. This way we guarantee every case is tried.

#### Example: SRM507-1-2 (CubePacking)

We have `Ns` cubes with edge length 1 and `Nb` cubes with edge length `L`, where `Ns <= 10^9`, `Nb <= 10^6`, `L <= 10`. What is the minimum volume of a box that packs all the cubes?

You could think of 2 equivalent things to bound: `(X, Y, Z)` or `RESULT = X * Y * Z`.

- Clearly, answer `(2, 4, 5)` is the same as `(5, 4, 2)`. So we consider only `X <= Y <= Z`.

Brute force:

```text
for each X up to some bound
    for each Y up to some bound
        find Z given X, Y
```

Unless we find very tight bounds, we should think of another approach!

Let's try to bound the result:

- If we have `Nb` cubes only, the result is `L^3 * Nb = 10^9`.
- If we also have `Ns` cubes, we could set them on a base of `L^2`. So the answer is `10^9 + 10^9 / 10 <= 2 * 10^9`.
- So we have a bound of 2 billion for the result. Big? No: it is `X * Y * Z <= 2 * 10^9`. See how this affects `X`, `Y`, `Z`.
- Let the bound be `1000`. What are the max values? `10 * 10 * 10`. If `X = 11`, then `Y < X`, but we said `X <= Y <= Z`.
- So `X` is limited to the cube root, `RESULT^(1/3)`.
- Similarly, given `X`, `Y` is limited such that `Z >= Y`. Then `X * Y * Y <= RESULT`.

```cpp
for (ll x = L; x <= limit/x && x*x <= limit / x; ++x) {             // make sure x * x * x <= limit
    for (ll y = x; x <= limit / y && x * y <= limit / y; ++y) {     // make sure x * y * y <= limit
```

---

## Observations Discovery

**Video:** [YouTube](https://youtu.be/TP8QXP6PBqM)

In many cases, a hard problem is based on observations. Actually, one observation may lead to a solution, while another leads to a different one.

One of the best ways to discover the properties of a problem is through test case **<ins>TRACING</ins>**.

- Pick test cases one by one, from smaller to larger. Trace the samples & try to discover properties & patterns.
- As long as tracing a new, bigger sample helps you think/understand more, trace more.

Typically, properties are ad hoc, and this is what makes them hard.

- E.g. the problem depends on a given triangle with certain construction steps, say similar to Pascal's triangle. Finding its properties is the key.

The worst scenario is when you **<ins>dig for properties that are not the key to the solution</ins>**.

Sometimes it is hard to discover the properties by analysis on paper. **<ins>Try to write some SAMPLE code on the PC</ins>**.

- E.g. a brute-force solution to see the output, or enumerating sequence elements to find a pattern.
- **<ins>NEVER start on the PC to find observations. Always try on paper, and move to the PC if stuck.</ins>**
- Remember, **<ins>code = bugs</ins>**. So avoid big code for observations, so you don't lose your time.
- It's your turn to balance the need to work on paper vs. the PC.

### Popular Properties

- **Sparseness:** e.g. you have state `(X, Y)` and move to state `(X/2, Y/3)`. `X, Y` are up to `10^9`, but we have only `log X * log Y` states.
  - **Constrained input combinations:** when not every input combination is valid.
    - E.g. say input `X <= N` and `Y <= M`. Typically we expect `N * M` possible inputs. But we are given that `X`'s binary representation won't intersect with `Y`'s binary representation.
- **Symmetry:** the output 2D array is symmetric; `F(angle)` is symmetric in `[0, PI]`; the given sequence repeats in a symmetric way.
- **Inference:** `Z = 2*(X+Y)+3`, `Height = Area(mask) / Width`... then we don't need to think about the inferred variables.
- **Redundancy:**
  - A button clicked is on; re-clicked, it is off. It doesn't matter how many times it is clicked, only whether the clicks are even or odd.
  - A clock moves; after some moves, it is back to the original.
- **Independence:** a problem can be simplified by realizing its parts are independent.
  - Minimize some Manhattan distance = minimize on `X`s + minimize on `Y`s.
  - `F(Start, End) = F(Start, Mid) + F(Mid, End)` for every possible `Mid`.
  - In probability, when trials are independent: sum of the expectations = expectation of the sum.
  - Independent games (Grundy).
  - Ad hoc: given a set of words, align them, with a rule to align 2 consecutive words. Then each word depends ONLY on the previous word.
- **IO re-representation:** e.g. given a graph → S/CC; given an array → sorted array, frequency array.
- Given an input graph, is it a tree? DAG? Complete? Bipartite?
- Given a polygon, is it convex? Concave? General?
- Given `X`, find the smallest `Y` such that `X % Y` ...? Then we only care about the MOD.
- Find numbers with property `X` (e.g. palindromes)?
  1. You could try all `X`s and check `IsPalindrome(X)`.
  2. Find properties of `X` to generate it directly.
- Find the count of numbers with properties `p1` & `p2` (e.g. prime & palindrome).
  - How many `p1`s? `p2`s? Which to generate first?
- Find tuples with the property: at least one of them `>= D`.
  - Negation: find tuples where each one is `<= D - 1`.
- Find tuples with the property: each one of them `<= D1` AND at least one of them `>= D2`.
  - = Range subtraction: `{each one <= D1} - {each one <= D2 - 1}`.
  - Note: `Ys` property = don't include `!Ys`. Double negation.
- **Is the input built in an algorithmic way?** It may be the clue.
  - A large 2D array, but it is just `(N/5, N/5)` repeated everywhere.
  - A graph constructed by repeating a certain operation.
  - A sequence generated by a certain formula: `A[i] = oper(A[i-1]) % D`.
- **Splitting vs. combining:** 1 big object (e.g. polygon) consists of N small objects (e.g. triangles)? Can the N elements fit in the big object?
  - Try splitting the big object into small ones.
  - Try merging the small objects into a big one.
- **At most vs. exact:**
  - `atmost(n) = exact(1) + exact(2) + ... + exact(n)`
  - `exact(n) = atmost(n) - atmost(n-1)`
- **Canonical form:** when you need to compare two things in one-to-one correspondence, think about a **<ins>CANONICAL</ins>** form.
- **Fast reduction:** e.g. we have `F(X)`, but it moves to `F(X/2)`. Even with `X = 10^18`, it finishes in `log X` steps.
- **Cycle tricks:** say we evaluate `a^0 % n, a^1 % n, a^2 % n, ..., a^k % n`, with `k > n`.
  - Then at some point `a^t % n = a^f % n` where `f < t`. In other words, this mod value appeared before, so the sequence of mod values repeats.
- **Input function nature:**
  - Exponential
  - `F(X > Limit) = Constant`
  - Increasing sequence
  - Unimodal sequence: a function that is either increasing then decreasing, or vice versa

---

## Misc, Solution Verification, Implementation

**Video:** [YouTube](https://youtu.be/fT4JZU5hO58)

### Misc

#### 1. The Brute Force Solution

One of the best ways to think about the problem is the brute force solution.

- Even if you think it won't be the solution, or is not practical at all.
- In many cases, the solution is the BF one, improved based on observations / clever coding.
- It needs minimal thinking, hence it pushes your mind to start from trivial to complex → avoid **<ins>OVERESTIMATION</ins>**.
- In the worst case, BF lets your mind swim in something, rather than getting stuck!
- Think of BF both **<ins>ITERATIVE</ins>** and **<ins>RECURSIVE</ins>**. Think about the search space & search state.

#### 2. Similar Problems: Advantages & Cautions

- Sometimes, when you read a problem, you know you met a **<ins>SIMILAR</ins>** problem.
- Sometimes it is an advantage: you worked your mind on such a problem and know some of its properties.
- Many times, you use your old solution for the new problem and it fails, because you need to ask:
  1. What exactly was the same in the old problem?
  2. What is different? How may these changes CHANGE the solution?
- **<ins>DON'T let the similar problem MISLEAD you</ins>**.

#### 3. Still Stuck?

1. Re-state the problem definition in 2 or 3 different ways, and see if this helps.
2. Do BF & observe. Write the impractical BF solution, and try to find a pattern for the answer / a useful fact.
3. Do guess & check. Guess some ideas & assumptions, and do extensive verification over test cases.
4. Iterate over your algorithms list, and see if one could be the solution.

#### 4. Be Careful When Analyzing Solutions

**<ins>You may discard a correct solution, or accept a wrong one, because of a wrong analysis.</ins>**

- E.g. calculated `O(n^3)`, although it is `O(n^2 log n)`.
- E.g. calculated the recursion depth wrongly, so DFS seems to be TLE/RTE.

#### 5. Big N or Big Order: Tips & Tricks

Sometimes you work with a very BIG N, or your order is BIG. Some tips & tricks:

- Check the exact # of operations, not the order.
- Check for reduced variables & constrained input combinations.
- Check calculation sparseness & symmetry (e.g. powering a matrix results in 6 unique values, and all others are repetitive).
- Locality of reference tricks:
  - Order loops so they don't pass over arrays in depth. Watch out for column-order access.
  - You may duplicate some memory to switch some column order to row order.
- Pre-computation:
  - Full, partial (range props)
  - Preprocessing:
    - You can think of precomputation for inputs like `{N < 500 or A, B < 30}`.
    - Think of all kinds of precomputation and try to utilize any of them.
    - Think of partial preprocessing/precomputation:
      - Divide into `sqrt(n)` ranges and calculate the remainder at run time.
      - Calculate on your machine a small temp array that helps you at run time.
        - E.g. `A[10]`, where each answer is the answer for `i * 10^6`.
    - In query problems, consider the sorting queries **<ins>TRICK</ins>**.
- Clever tricks:
  - Say we have 3 loops of `2.5 * 10^8` operations, which is beyond the accepted `10^8` operations.
  - Say there are some break conditions there. You may think how to:
    - Order the loops
    - Order the data (e.g. sort the array or reverse its sort)
  - ...such that the loops break as early as possible. E.g. SRM421-1-2 (CakesEqualization)

### Solution Verification

Finally found a solution? **<ins>Wait!</ins>**

- The most common case for contestants is to rush to code it, ignoring verifying the solution!
- But before you verify, remember **<ins>KISS</ins>**! Could we find something simpler?

Verifying the solution requires:

1. Test case verification (ones in the statement, boundaries, yours)
2. Solution order: time & memory
3. Full logic & intuitive revision
4. Correctness, at least a good intuition: assumption validation
5. In case of recursive code, does the depth fit?
6. In case of `*`, `+`, `^` operations, any overflow (intermediate & output)?
7. In case of double `/`, is the precision fine?

### Solution Implementation

Again: **<ins>discipline + out of comfort zone</ins>** is the key to improving your level.

Right now, you are supposed to have a verified idea. Before moving to coding it, you need a **<ins>FULL vision</ins>** of the code.

1. Start thinking about code blocks, the "repeated" ones, and the code order.
2. Think about slightly different ways to do it, especially when you think you're writing lots of code for a sub-target.
3. For every block out of your comfort zone, write the full code on paper.

#### After Implementation

1. Revise code order & logic. Make sure it matches what you intended.
2. Challenge every block of code. Never read in a way that drops even ONE character.
3. Think how this block of code may fail. Think about its corner cases (e.g. this `A / B`... could `B = 0`?).
4. Revise data types, especially in overflow problems.
5. Be careful with `/`, `%` for RTE; `+`, `*` for overflow; integer division instead of doubles.
6. Double comparison: precision of +/- numbers `[(int)(a +/- EPS)]`.

#### Testing

Test special cases. Testing the boundaries is a must, + revise **<ins>SPECIAL CASES</ins>**.

- E.g. given `X` → test `-a`, `0`, `+a`, and especially the MAX of `-a`, `a`.
- E.g. board `N*M` → `1*1`, `2*2`, `3*3`, `1*M`, `N*1`, `N*M`.
- E.g. given a sequence of numbers → test distinct, repeated, 0-length seqs, N-length seqs, all positive, all negative, mixed.

#### Failed?

Check the [error inspection list](#error-inspection).

#### Got Accepted? Tips for Improving Yourself Further

1. **<ins>Try to make the code shorter</ins>**. Check other coders' available code, like on TC, and learn from it.
2. **<ins>Try to make the code faster</ins>**. On sites like SPOJ and UVa, you can see the fastest solutions. Challenge yourself.
3. **<ins>Check whether other approaches to solving it are possible</ins>**. E.g. see forums / editorials.

---

## Error Inspection, History Recording, Contest Strategy

**Video:** [YouTube](https://youtu.be/uKSLJw0ZUd8)

### Error Inspection

#### General Inspection

- Do you terminate before reading the whole input? Do you break while reading, so the test case is not fully read?
- Correct input file / correct input copy?
- Correctly initialize between test cases.
- Correct reading: e.g. `scanf("%d ", &cases);` Is the space correct for this input file?
- Tested corner cases?
- If you take something from your library, that does not mean it is 100% right.
- If you take something from your library, revise its comments & prerequisites.
- Validate:
  - Input stopping conditions
  - Functions' base cases / problem logic lines
  - No TYPOs
  - Used data types are enough to avoid overflow
  - Operators `*`, `^`, `/`, `%`:
    - `/0`, `%0`, `/EPS`, `(n) % x`, `(-n) % x`, `+/- EPS`
    - `*`, `^`, counting problems = overflow
  - Results fit in 32-bit operations, but what about intermediate values?
  - Correct `OO` value: the initial value when you maximize & minimize.
  - `x % m`: is `x` negative? Given matrix `A`, find `(A^b) % M`: make sure `A` is initialized correctly in case of negatives.
  - `if (x % 2 == 1)`... what if `x` is negative?
  - Set or multiset?
  - Wrong pair comparisons: `pair1 > pair2` does not check both elements for larger.
  - Truncate or approximate? Double issues: watch out for `-0.0`; `floor(-2.3) = -3` but `floor(2.3) = 2`.
  - Not a number (`NaN`), which comes from `sqrt(-ve)`, `0/0`, `acos(1.00000000001)` or `acos(-1.000000000001)`.
  - `lp(i, n) lp(j, i+1, n)`: are there at least 2 elements? Do you need special handling?
- Precision problems:
  - Calculate the worst precision, e.g. `1 / 10^9 / 10^5`.
  - Avoid double operations if possible, e.g. integer floor & ceil, even with in-depth replacement.
  - Try to do double operations as locally as possible.
    - E.g. sum all vs. sum part + `call(nxt)`.
  - `cout`-ing doubles changes their value a little.
  - Binary search to 9-digit precision, and display `x * 100`: the output has only 7-digit precision.
- BFS with more than one start state:
  - Make sure they are all at the same depth.
  - In case of a lexicographic answer, make sure you use a priority queue.
  - Do we need to validate the initial states?

#### WA

- Pick moderate examples, and do problem semantic tracing.
- Sometimes the tricky code you added to make programming easier is just a **<ins>KILLER BUG</ins>**.
  - TRY to validate your fancy added code, to avoid debugging silly mistakes.
  - E.g. appending to a 2D strings array to make it a complete 2D grid.
    - Take care: is the appended character part of the input? Does it matter?
- If you have a direction array, does the order matter?
- **<ins>OVERFLOW</ins>**:
  - Read numbers `N < 2^M` where `M = 60`.
  - Manipulating bit masks with `N >= 32`, e.g. `1 << 40`.
  - Multiplications (cross product), powers & base conversions.
  - Is the whole code handled for OVERFLOW, or is it a mix of `int` and `LL`?!
    - `1 << x` or `1LL << x`
  - Correct overflow handling:
    - E.g. instead of `if (a * b > OO)`, use `if (a > OO / b)`.
    - E.g. instead of `if (a + b > OO)`, use `if (a > OO - b)`.
  - Input is a 32-bit integer:
    - Yes, `int x;` will be sufficient, but take care with the integer range.
    - `int x; cin >> x; x = -x; code(x);`
    - What if `x = -2^31`? Then `-x = 2^31`, which is OVERFLOW.
  - Exhaustive adding.
  - The final answer fits in 32-bit, but intermediate results don't (e.g. polynomial evaluation).
- Wrong stopping conditions:
  - A test ends with `TestEnd` and the input with `InputFinish`. What if such words also appear inside the main input?
  - You may need to read 5 numbers, and alert if any is invalid:
    - `lp(i, 5) { cin >> x; if (!valid(x)) { ok = 0; break; } }` → what about the REMAINING input?
  - Read until the number is less than 0: `if (n == -1) break;` → `if (n < 0) break;`
  - Read until `x` & `y` & `z` are zero.
  - Read until one of `x` or `y` or `z` is zero.
  - Read until input `L, U` is `L = U = -1`:
    - Stop: `if (L == -1 && U == -1) break;`
    - Check whether input like `L = -2, U = 3` is valid or not.
    - E.g. number of primes in range `[-2, 3]` = 2.
  - Each block is terminated by a line starting with `e`:
    - `e`
    - `egg`
  - Each block is terminated by a line containing `#`:
    - `#`
    - `Is this tricky #?`
- Tricky text description:
  - A word is a "sequence of upper/lower case letters":
    - This means `ali` is 1 word, `X-Ray` is 2 words, `ali's book` is 3 words.
  - Given 2 integers `i, j`, find the number of primes between them, or in a RANGE:
    - Input can be `4 200` OR `200 4`.
  - Given an `N*M` grid, read N lines, each starting with M chars. E.g. `3*2`:

    ```text
    1st line -> ab
    2nd line -> cdEXTRA    // depend on the read N, M, as RTE may happen
    3rd line -> ef
    ```

  - Don't accept numbers with leading zeros?
    - Don't accept `004`, but accept `0` (special case).

- Geometry:
  - Are there duplicate points? Does it matter? Collinearity?
- Graph:
  - Connected or disconnected?
  - Directed or undirected?
  - Self-loops?
  - Multiple edges & their effect (max flow: sum, shortest path: min).
- Precision:
  - Watch out for `-0.0`.
  - `int x = (int)(a +/- EPS)` depends on `a > 0` | `a < 0`.

#### TLE

- Maybe it is a bug, and just an infinite loop.
- Can the results be precomputed in a table?!
- Function calls may need reference variables.
- Is `%` used extensively? Is `memset` used extensively?
- Which blocks of code represent the order? Do we just need to optimize them?
- Big input file:
  - Need `scanf` & `printf`.
  - Optimize code operations.
  - Switch to arrays and `char[]`.
- DP problems:
  - Do you clear each time while it is not needed?
  - Clear only the part of memory you need, not all of memo, or use a boolean array.
  - The base case order is not `O(1)`:
    - Make sure `if (memo != -1)` comes before the base case.
  - Use effective base conditions:
    - E.g. if you are sure `dp(0, M)` is `X`, don't wait until `dp(0, 0)`.
  - The DP state did not change, so infinite loop:
    - `DP(i)` calls `DP(i+s)` where `s` is in `[0, 4]`.
  - Return result `% 10^7`, so each time you do an operation, you apply `%`:
    - If DP is huge, change to `while (ans >= 10^7) ans -= 10^7`.
    - If mod is `2^p - 1`, use bitwise.
- Backtracking:
  - If you have different ways to do it, try the one that minimizes stack depth.
- Graph problems:
  - Generate dynamic sub-states (edges) only when necessary.

#### RTE

- Correct input file?
- Array index out of bounds:
  - Make sure to have the correct array size. E.g. if indexing N 1-based, `arr[N+1]`.
  - Make sure there is no wrong indexing: `x < 0 || x >= n`.
    - Find primes in range `[-2, 3]`.
    - Find factorial `-5!`.
  - In DP, `memo[X][Y]`: check you access the dimensions correctly.
  - In DP, if you have invalid states, make sure to filter them before checking the memo.
- Stack overflow from infinite recursion:
  - Visited array not marked correctly.
  - DP with a cyclic / wrong recurrence.
- You have data structures that require huge data.
- `/0`, `%0`.
- Extensive memory allocation until RTE.
- Using an incorrect compare function (e.g. one that returns the same answer for `(A, B)` as for `(B, A)`).
- Using uninitialized data: `int x; v.resize(x); cin >> x;`
- Watch out: if a multiset contains `(3 3 3 3 6 9)` and you erase `3`, it will be `(6, 9)`.
  - To delete one item, use an iterator to find & delete it.
- `struct T { int A[]; };`

### History Recording and Revision

Imagine: after some years of hard practice, you solved like 1000 problems!

- 1000 problems are typically a great experience: ideas from everywhere, challenges from different zones.
- Imagine you were solving a problem that you solved before, but you made the SAME mistakes you made before! Or couldn't solve it without getting the same hint!
- Then you did not fully utilize your experience from the 1000 problems!

Following are some tips!

#### History Recording

It is very useful to record lots of statistics about what you solved. Maintain a file for all problems containing:

- Problem statement ID / URL
- Problem statement text level (Easy, Medium, Hard)
- Idea level
- Code level
- Problem solution category (e.g. branch and bound search)

In the source code of a problem, write an idea sketch for hard problems. Make sure it is clear.

Always name your source code files with problem IDs. E.g. TC problem `350_D1_3.cpp`, UVa with its ID (e.g. `10123.cpp`).

Maintain 2 files for every category. E.g. for graph theory:

- **Graph Theory Problems:** cluster them into the above 3 levels. List the problems.
- **Graph Theory Ideas:** write down every hard problem you suffered with until AC. Write the problem ABSTRACT and a solution sketch.

In the future, you can practice whatever you want: just open your files and target a problem.

#### History Revision

One of the keys to success is **<ins>history revision</ins>**. Through it, you may:

1. **Check some hard problems for a category**, then make sure the idea is present in your mind. If needed, re-solve the problem. This highly improves your level.
2. **Think of improvements to code & idea.** Many times a problem can be solved in many ways and written in many ways.
3. **<ins>Connect ideas.</ins>** When you revise the abstracted problems and sketched solutions in one of the categories, try to think about the ideas' relations.
   - Even try to think across categories. You could connect something from DP to a solution in max flow.
   - Generally, when you learn something new, think how it is connected to everything you learned!
4. **<ins>From experience to knowledge:</ins>**
   - Typically we study and then practice, so we gain experience.
   - **<ins>It is very powerful to try to reorganize the experience into knowledge format again.</ins>**
   - 2 benefits of that:
     1. You don't lose the experience due to solving a lot, or feel a mess due to lots of notes about problems.
     2. When teaching new generations: you transfer basic knowledge + knowledge from experience → then they work on higher challenges.
   - As an example, when you read textbooks on dynamic programming, you may read about 4 problems that represent 2 recurrence styles. When you solve, you will discover dozens of recurrences and challenges. Convert them into knowledge.

### Contest Strategy

As a contestant, you should have discipline in tackling a problem. The team too should have discipline in its behavior. Every team should realize its skills, develop a strategy, and practice it.

E.g. the following is a **TerminalManStrategy**, one of dozens of strategies to try.

> **Note:** This was my team's strategy in Regionals 2010. TerminalManStrategy means the fast member (e.g. Meeda) is on the PC, and the others are thinking and preparing stuff for him. We used this plan to utilize the special skills in the team.

1. Meeda will set up the environment and write the template.
2. Mostafa will sort the problems, give a problem to Yasser, and read another one.
3. The team should manage to read all problems within the 1st hour, and discuss all problems (except the n+1's) within another 30 minutes.
4. If Mostafa or Yasser finds an ace before Meeda finishes, they will give it to Meeda to solve.
5. If Meeda finishes before an ace is found, he will take the next problem to read.
6. Mostafa and Yasser will be thinking, and if they get a solution for a problem, they will add it to Meeda's queue.
7. Everyone should estimate the size of code & time as carefully as possible.
8. Meeda should use the scoreboard as the main guide for solving problems, and in case of a tie, work on the shortest first.
9. Before writing any problem, Meeda should read the problem statement, input and output sections again.
10. When Meeda finishes writing a problem, Mostafa or Yasser will join him to review his code and add some corner cases.
11. Yasser pipelines if: Meeda gets stuck on a problem, or other teams can beat our score in case of a tie in problems.
12. Once Meeda's queue is empty, he joins the team and works in pair style, or triple in the last 1.5 hours.
13. Yasser and Mostafa keep working to sketch problem solutions until discovering the n+1 problems.
14. Yasser and Mostafa work hard to find the easiest n+1, and write its code & revise it very well.
15. Once Meeda finishes all medium problems, the whole team works on writing the n+1 problem together.
16. After each hour, a break-point is done to check the team status and other teams' scores & accepted problems.

In case of WA status:

1. Fast revise for: corner cases, limits, output format (maybe the original reader of the problem joins for that). **[10 min]**
2. If no bugs, and a stress test is effective, DO IT. **[Max 10 min]**
3. The original reader of the problem should get a printed copy and debug, while Meeda navigates to the next one. **[10 min]**
4. If no bugs, pend the problem. Later, a 3rd member may debug the code or rewrite it from scratch.

Notes:

- Don't let a problem kill the team's time.

---

## Let's Put It All Together

**Video:** [YouTube](https://youtu.be/f_lt366qTZc)

### The Optimal Desire

Let's check some thinking paths.

![Thinking Paths](https://github.com/mostafa-saad/ArabicCompetitiveProgramming/blob/master/05%20Thinking%20Techniques/Algorithms_Practice_17_Let%27s_Put_All_Together/ThinkingPaths.jpg?raw=true)

### Remember?

Ad hoc vs. techniques vs. algorithms knowledge:

- **<ins>Remember to make it 75:25 training for ad hoc vs. techniques vs. algorithms knowledge.</ins>**
- And approach techniques much more, before algorithms knowledge.

A PROBLEM needs: understanding the statement + thinking + idea + verification + implementation + debugging.

To be good, you must administrate the **<ins>SKILL</ins>** for each task.

From hardest: thinking → verification → implementation → debugging → understanding the statement.

When facing a problem, it requires all the skills. For each problem, each skill is in one of 3 **<ins>ZONES</ins>**:

- **Zone 1:** the skill is mastered at this level (thinking, implementation, debugging...).
- **Zone 2:** the skill is not enough without a little suffering and maybe some hints, but it is finally manageable.
- **Zone 3:** the skill is too weak for such a challenge right now.

To improve your skills correctly, you need:

- **Discipline:** a systematic way to follow. That is, you develop guidelines to follow, and evaluate/update them for every problem.
- **Self-monitoring:** KEEP revising your strategies in reading, thinking, coding, and your training plan.

You could practice for many hours and still have slow progress!

- It is a matter of quality, not quantity!
- It is a matter of smart work, not hard work.

> **Work smart, not hard = Zone 2 + Self-Monitoring + Discipline**, for EVERY solving phase.

### Compilation

We talked about discipline for reading, many thinking tools, verification and implementation.

- In a real contest, we can't check all the notes! We need a summary!
- The most important discipline is for the order of the many tools!
  - E.g. should we think about problem simplification first, or problem domain re-interpretation? Develop your own.

Let's put it all in one summarized document! See the [ACM Algo Sheet (PDF)](ACMAlgoSheet.pdf).

### How to Practice to Achieve the Goal

**<ins>Theoretically</ins>**, when you face a problem, you should exhaust all your time until you reach a **<ins>"Stuck in thinking"</ins>** state.

- In this state, you can't do anything at all anymore!
- You shouldn't declare a fake "I am stuck" to yourself! Stuck means stuck!
- In other words, if you administrated lots of thinking algorithms and tools... you should try them all.

After declaring "I am stuck", you should summarize everything you tried and WHY you couldn't make use of it.

- E.g. I can't think of a problem reverse to try!
- E.g. I can't model it as a divide and conquer problem!

Then you start to get hint by hint from the editorial/coach... and see how each could help. If you still can't, get more hints.

Once you read the whole solution and understand it, ask yourself the most important question on earth!!!

> **WHY COULDN'T I DO IT MYSELF?**

- Is it your fault?
  - You made a mistake in calculations!
  - You calculated the order wrong and discarded the problem!
  - It is divide and conquer, but you did not think enough.
  - ...
- Or is it because it is something outside your skills?

If it is the first one, you should see how to do better next time! Otherwise, you should update your notes to manage it next time.

**<ins>Practically</ins>**, this could consume much, much time! From time to time, try to do just a subset of these to solve a problem.

- E.g. you may consider some algorithms? Some thinking tools? Give each like 5 minutes, not more!
- E.g. sometimes you read the whole solution at once, and sometimes you read it hint by hint.

So you do all these steps, but it differs from problem to problem!

Finally, even when we solve the problem, we should **<ins>ASK ourselves how to solve it much faster next time!</ins>**

---
