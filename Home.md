# ΔOS: Decentralized Operating System
<table>
  <tbody>
    <tr>
    </tr>
    <tr>
      <td>
          <h5>Table of Contents</h5>
          <b>﹂</b> <a href="#terminology">
          Terminology
          </a><br>
          <b>﹂</b> <a href="#security-principles-summary-chart">
          Security Principles Summary Chart
          </a><br>
          <b>﹂</b> <a href="#performance-principles-summary-chart">
          Performance Principles Summary Chart
          </a><br>
          <b>﹂</b> <a href="#bitcoin">
          Bitcoin
          </a><br>
          <b>&nbsp;&nbsp;&nbsp;﹂</b> <a href="#data-structures">
          Data Structures
          </a><br>
      </td>
    </tr>
  </tbody>
</table>

## Rules

### Style

* Use descriptive names for globals, short names for locals.
* Be consistent.
* Use active names for functions.
* Be accurate.
* Indent to show structure.
* Use the natural form for expressions.
* Parenthesize to resolve ambiguity.
* Break up complex expressions.
* Be clear.
* Be careful with side effects.
* Use a consistent indentation and brace style.
* Avoid function macros.
* Parenthesize the macro body and arguments.
* Give names to magic numbers.
* Define numbers as constants, not macros.
* Use character constants, not integers.
* Use the language to calculate the size of an object.
* Don't belabor the obvious.
* Comment functions and global data.
* Don't comment bad code, rewrite it.
* Don't contradict the code.
* Clarify, don't confuse.

### Interfaces

* Hide implementation details.
* Choose a small orthogonal set of primitives.
* Don't reach behind the user's back.
* Do the same thing the same way everywhere.
* Free a resource in the same layer that allocated it.
* Detect errors at a low level, handle them at a high level.
* Use exceptions only for exceptional situations.

### Debugging

* Look for familiar patterns.
* Examine the most recent change.
* Don't make the same mistake twice.
* Debug it now, not later.
* Get a stack trace.
* Read before typing.
* Explain your code to someone else.
* Make the bug reproducible.
* Divide and conquer.
* Study the numerology of failures.
* Display output to localize your search.
* Write self-checking code.
* Write a log file.
* Draw a picture.
* Use tools.
* Keep records.

### Testing

* Test code at its boundaries.
* Test pre- and post-conditions.
* Use assertions.
* Program defensively.
* Check error returns.
* Test incrementally.
* Test simple parts first.
* Know what output to expect.
* Verify conservation properties.
* Compare independent implementations.
* Measure test coverage.
* Automate regression testing.
* Create self contained tests.