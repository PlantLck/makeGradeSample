# hw01

### Problems from the book:
![Problem 1.6](docs/1.6.png "Problem 1.6")

### Instructions
- Complete all work in the python files labeled for each problem. These are the files that will be graded.
- You must use the provided names for each problem.
- We are using the package `automata-lib` for DFAs in python. Install it using pip: `pip3 install automata-lib`.

### Tips
- The package we're using doesn't allow the list of final states to be empty. If you find the need to circumvent this you can create an extra state that has no transitions to it, and list that in the final states list.
- `*`: Kleene star operation, language repeated zero or more times. Ex: `a*`,`(ab)*`
- Concatenation. Ex: `abcd`
- `|`: Union. Ex: `a|b`
- Full syntax can be found here: https://github.com/caleb531/automata/blob/main/docs/regular-expressions.md
- The basic format is `your_nfa = NFA(...)` and fill in parameters.
- Use `''` for the empty string (lambda), and if a state has two transitions with the same value leading to different states then enter a list of states where you would normally enter the destination. Here is an example to illustrate both of these:
`'q0': {'': {'q1', 'q2'}}`
- If you are interested in the documentation: https://github.com/caleb531/automata/tree/main/docs

## Environment Setup

Use the standard CS container:

**Docker (Windows/Mac/Linux):**
```bash
./.docker/docker_run.sh

## How to use this autograder

Type `make help` to see an overview of the autograder.

Type `make` to run the whole grading pipeline.

Type `make test` to run all tests.

Type `make summary` to see which tests pass/fail.

Type `make grade` to compute your final score.

## Individual test debugging

If a test fails, you can:
1. `cd tests/00_unit_prob_1_6g/`
2. Read the test files to understand what's being tested
3. Run `make` to re-run just that test
4. Run `make debug` to enter the debugger

## When is this due?
See Canvas!