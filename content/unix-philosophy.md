# Unix Philosophy

**Summary**: A set of design principles for building composable, robust, and simple software, which serves as the foundation for modern batch processing.

**Sources**: raw/chapter10

**Last updated**: 2026-04-18

---

The Unix philosophy, articulated by Doug McIlroy, emphasizes building programs that do one thing well and work together through a uniform interface (source: chapter10, p. 394).

## Core Principles

1.  **Do one thing well**: Each program should be a specialized tool.
2.  **Expect the output of every program to become the input to another**: Enables composition via pipes.
3.  **Design and build software to be tried early**: Encourages iterative development.
4.  **Use tools in preference to unskilled help**: Automate repetitive tasks (source: chapter10, p. 394).

## Uniform Interface

In Unix, the uniform interface is the **file** (or file descriptor), which is an ordered sequence of bytes. This allows disparate tools (awk, grep, sort) to be chained together because they all treat input and output as ASCII text (source: chapter10, p. 395).

## Separation of Logic and Wiring

Unix tools use `stdin` and `stdout` for communication, allowing the shell user to "wire" them together. This is a form of **loose coupling** or **inversion of control**, where the tool doesn't know where its input comes from or where its output goes (source: chapter10, p. 396).

## Related pages

- [[batch-processing]]
- [[mapreduce]]
- [[simplicity]]
