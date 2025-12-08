# CMPS 6610 Extra Credit Answers
  
In this extra credit assignment, we will test and review concepts you
   have learned since the midterm exam. Please add your written answers
   to `answers.md` which you can convert to a PDF using
   `convert.sh`. Alternatively, you may scan and upload written
   answers to a file named `answers.pdf`.



1. **Algorithmic Paradigms**

My favorite algorithmic paradigm is *dynamic programming* because it transforms seemingly intractable problems into efficiently solvable ones by exploiting overlapping subproblems and optimal substructure.

 What I find most interesting is how dynamic programming reveals hidden structure of a problem that looks like exponential time at the first hand such as edit distance, knapsack and optimal binary search tree, often collapses into a polynomial time solution. The main idea of dynamic-programming-based algorithms is to identify the optimal substructure property, which also helps establish the correctness of the algorithm. By breaking problems into overlapping subproblems and storing intermediate results, dynamic programming avoids redundant work.

 We can minimize redundant computation by memoizing solutions to all subproblems. This can be done top-down by saving the result of a recursive call the first time we encounter it. Or, we can compute the optimal substructure property bottom-up by starting with the base case and working our way up.

 ---


2. **Divide and Conquer**

No. Not all the problems with Divide and Conquer approach have optimal substructure property. 

While many problems that can be solved with a divide and conquer approach also exhibit the optimal substructure property such as merge sort, it is not a universal requirement. We can give two counterexamples here.

(i) Finding the longest simple path in an unweighted and undirected graph.

Suppose we want to find the longest simple path from a vertex *u* to a vertex *v*. Lets Divide and Conquer divides the problem in an intermediate vertex *w* on a potential path from *u* to *v*. This divides the problem into two subproblems: finding the longest simple path from *u* to *w* and finding the longest simple path from *w* to *v*. Here, the two sub-paths could share vertices other than *w*, creating a cycle and violating the simple path constraint.

(ii) Finding the pair with minimum Euclidean distance from a set of points.

Let first Divide and Conquer split the points by x-coordinate into *L* and *R*, recursively and find the closest pair in *L* and in *R*. Then it handles pairs that cross the split using a special combine step. Thus the global closest pair need not be the closest pair of either *L* or *R*. Hence the global optimum is not necessarily obtainable by combining the optima of the two subproblems alone.

---

3. **Randomization**

- 3a. 

Let $Y(n)$ be the number of comparisons made by Quicksort. We are given that 
$
\mathbb{E}[Y(n)] = O(n \log n).
$
That means $\mathbb{E}[Y(n)] \le c n \log n$, for some constant $c \gt 0$. 

We want the probability of Quicksort that takes $\Omega(n^2)$ comparisions.
So we want $P[Y(n) \ge kn^2]$ for some constant $k > 0$. 

Using Markov inequality:

$
\Pr[X \ge \alpha] \le \frac{\mathbb{E}[X]}{\alpha}
$

Set $\alpha = kn^2$. Then:

$
\Pr\big[Y(n) \ge kn^2\big] \le \frac{\mathbb{E}[Y(n)]}{kn^2} = \frac{cn \log n}{kn^2} = \frac{c \log n}{kn} = O\left(\frac{\log n}{n}\right)
$

So the probability that Quicksort takes quadratic work is = $O\left(\frac{\log n}{n}\right)$.

- 3b.

Now we want the probability of Quicksort that takes $10^cn \log n$ comparisions.
So we want $P[Y(n) \ge 10^cn \log n]$ for some constant $c > 0$. 

So, 
$
\Pr\big[Y(n) \ge 10^cn \log n\big] \le \frac{\mathbb{E}[Y(n)]}{10^cn \log n} = \frac{cn \log n}{10^cn \log n} = \frac{c}{10^c}
$

So the probability is at most $\frac{c}{10^c}$. 

If we set,

$c = 1: Pr \le \frac{1}{10} = 0.1$

$c = 2: Pr \le \frac{2}{100} = 0.02$

$c = 3: Pr \le \frac{3}{100} = 0.003$



Interpretation: Here we can see that the denominator $10^c$ grows exponentially with $c$ while the numerator grows only linearly. So, the chance that Quicksort uses a much larger number of comparisons than expected is very small according to this Markov bound.


---

4. **Greedy Algorithms**

Let the schedule be an ordering of jobs $j_{(1)}, j_{(2)}, ..., j_{(n)}$.
Let $p_{(k)}$ be the processing time of the job at position $k$.
The waiting time for job $j_{(k)}$ is:

$w_{(k)} = \sum_{i=1}^{k-1} p_{(i)}$.


The total waiting time is $W(S) = \sum_{k=1}^{n} w_{(k)}$. Minimizing $W(S)$ also minimizes the average waiting time.

*Proof by contradiction:*

Assume there is an optimal schedule $S$ that is not sorted by processing time.
If $S$ is not sorted, there must exist at least one pair of adjacent jobs, say $j_i$ at position $k$ and $j_k$ at position $k+1$, such that a longer job precedes a shorter one: $p_i > p_k$.

Create a new schedule S' by swapping $j_i$ and $j_k$. All other jobs remain in their positions.

Schedule $S: \dots, j_i, j_k, \dots $

Schedule $S': \dots, j_k, j_i, \dots $


Let $T$ be the total processing time of jobs before position $k$. 
The waiting times for jobs before $k$ and after $k+1$ are identical in both schedules.
We only need to compare the contribution of $j_i$ and $j_k$ to the total waiting time.

For schedule $S$:
- Waiting time for job at $k: w_i = T$ 	
- Waiting time for Job at $k+1: w_k = T + p_i$	
- Sum of these waiting times is $2T + p_i$

For schedule $S'$:
- Waiting time for job at $k: w'_i = T$ 	
- Waiting time for Job at $k+1: w'_k = T + p_k$	
- Sum of these waiting times is $2T + p_k$

Since we assumed $p_i \gt p_k$, it follows that $2T + p_i > 2T + p_k$.
This implies that the total waiting time $W(S') < W(S)$.


---


5. **Dynamic Programming**

(i) *Maximum (linear) Span*

To show the maximum span, we can select two problems:
- Factorial problem
- Fibonacci problem

*Factorial problem:*

We know that, to find the factorial of $n$:

$n! = n \cdot (n-1)!$, where $0! = 1$

*Recurrence*:

$F(n) = n * F(n-1)!$

$F(n) = n * F(n-1) * F(n-2)!$

Base case: $ F(0) = 1$

To compute $n!$, we only need to $(n-1)!$ and to compute $(n-1)!$, we need to $(n-2)!$. And so on. So it creates a linear chain of dependencies.

$F(n) \to F(n-1) \to F(n-2) \dots F(1) \to F(0)$

As each computation depends on the previous one, no parallelism is possible. So span is $O(n)$. 

*Fibonacci problem:* 

To find the Fibonacci sequence, we use

 $(Fib(n) = Fib (n-1) + Fib (n-2))$ where $Fib(0) = 0$ and $Fib(1) = 1.$

*Recurrence:*

$Fib(n) = Fib(n-1) + Fib(n-2)$

$Fib(n-1) = Fib(n-2) + Fib(n-3)$

Base case: $Fib(0) = 0$, $Fib(1) = 1$


Even though the recurrence has two subproblems, the longest dependency chain comes from repeatedly following the leftmost branch:

$Fib(n) \to Fib(n-1) \to Fib(n-2) \to \dots \to Fib(1) \to Fib(0)$

This forms a linear sequence of dependencies because each Fibonacci value depends on the previous one in this chain.  
Even though some branches can be computed in parallel, this longest chain cannot be parallelized. 
So, the span is: $O(n)$





(ii) *Logarithmic Span*

*Compute subtree sizes in a complete (or balanced) binary tree*: Given a binary tree with root $r$, compute the size of its subtree for each node $v$.

*Recurrence*: 
Let `size(v)` denote the size of the subtree rooted at node $v$:

$
\text{size}(v) = 1 + \text{size}(v_\text{left}) + \text{size}(v_\text{right})
$

where $v_\text{left}$ and $v_\text{right}$ are the left and right child of $v$. The base case is `size(v) = 1` for the leaf $v$.

Here, we can compute the $\text{size}(v_\text{left})$ and $\text{size}(v_\text{right})$ in parallel. As the tree is complete (or balanced), each level halves the number of processing nodes. So the depth will be $O(\log n)$ for $n$ nodes. So the span is $O(\log n)$. 

---

6. **Graphs**

The cycle property of MST states that - 

*If $(x, y)$ is an edge in $G$ and is the heaviest edge on some cycle $C$, then $(x, y)$ does not belong to any MST of $G$.*

If $(x, y)$ is an edge in a graph $G$ and is the heaviest edge on some cycle $C$, then it cannot belong to any MST of $G$. Lets assume for contradiction that $(x, y)$ is included in an MST $T^\prime$ with total weight of $w(T^\prime)$. Removing $(x, y)$ from $T^\prime$ breaks the tree into two components. Since $(x, y)$ is part of a cycle $C$, there exists an alternative path in $C$ that connects its the endpoints using edge $(u, v)$ which is lighter than $(x, y)$. Replacing $(x, y)$ with any such lighter edge $(u, v)$ forms a new spanning tree $T$ with weight $w(T)$. Here, $w(T) \lt w(T^\prime)$ because, $w(T) = w(T^\prime) - w(x, y) + w(u, v) \lt w(T^\prime)$, which contradicts the minimality of $T^\prime$. Therefore, the heaviest edge in a cycle can never be part of an MST, which is known as the cycle property of MSTs.
