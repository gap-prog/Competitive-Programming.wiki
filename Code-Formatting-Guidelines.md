# Code Guidelines
List of formatting requirements for code files.
* Each code file should have a comment at the top with a link to the problem (external link).
  * `// <website> Problem Link: <link>`
  * `<website>` is the external site on which the problem was found (e.g. CodeChef, CodeForces, USACO, etc.).
* Each code file should have a metadata comment after the problem link comment that contains any tags related to the problem, I/O type (e.g., `file`, `stdin`) and a short description of the approach to solve the problem. The metadata should begin with:
```cpp
/*
Details
-------
*/
```
  * Tags can be algorithms (sliding window, bubble sort, etc.), data structures (queue, stack, etc.), or implementation approach (simulation, greedy, etc.). Tags should be prefixed with `STRATEGY: <list of tags>`.
    * `STRATEGY: simulation`
  * I/O type specifies the way in which the input is supposed to arrive and output is supposed to go. I/O can be specified together using the `I/O: <type>` prefix or individually using `Input: <type>` '\n' `Output: <type>`. I/O types are `file` (from file), `terminal/stdin` (from standard input/terminal), or `problem provided` (given by problem, primarily used for `LeetCode` problems where only the main function is given to edit).
    * `I/O: terminal/stdin`
  * The short description should contain a quick overview of the thought process and technique used to solve the problem. The short description should be prefixed with `APPROACH: <description>`
    * `APPROACH: simulate the events using if/else conditions`

**Final Code File:**

```cpp
// USACO Problem Link: http://usaco.org/

/*
Details
-------
STRATEGY: simulation
I/O: terminal/stdin
Approach: simulate the events using if/else conditions
*/

int main() {
  // Code here
}
```