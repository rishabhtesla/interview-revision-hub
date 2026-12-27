# Study Method

Use the same five-pass cycle for every chapter.

## Pass 1: Understand

Read the chapter README and draw the mechanism yourself. Do not start by memorizing an interview answer.

Questions to answer:

- What problem is being solved?
- What assumptions does the solution make?
- What state exists and who owns it?
- What happens when the happy path fails?

## Pass 2: Run and observe

Run the chapter tests and demonstration program. Inspect the output rather than accepting that the command passed.

For example:

- Inspect thread names in concurrency lessons.
- Inspect SQL execution plans in database lessons.
- Inspect Kafka keys, partitions and offsets in messaging lessons.
- Inspect Spark physical plans in data-engineering lessons.

## Pass 3: Break and repair

Follow the chapter's failure exercise. Remove a lock, duplicate an event, make a dependency time out, remove an index, introduce a hot key, or send late data. Predict the result before running it.

## Pass 4: Implement from memory

Complete the exercise without opening the solution. Tests define the acceptance criteria. If stuck, use hints in order rather than reading the complete solution immediately.

## Pass 5: Explain

Close the code and answer the chapter's interview questions aloud:

1. Give a 30-second definition.
2. Give a two-minute explanation with an example.
3. Explain internals, failure modes and trade-offs.
4. Connect the concept to professional experience.

## Spaced revision

Revisit a completed chapter after:

- One day.
- One week.
- One month.
- Before an interview involving that topic.

Use each chapter's `REVIEW.md` during these short reviews.

## Definition of done

A chapter is complete when you can:

- Run it from a clean checkout.
- Explain every public type and important decision.
- Pass all tests.
- Complete its exercise without the solution.
- Reproduce and repair its failure case.
- State its limitations and alternatives.
