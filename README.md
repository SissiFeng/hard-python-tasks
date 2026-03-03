# Hard Python Tasks for LLM Evaluation

5 Python problems where frontier models (GPT-4, Claude) consistently produce wrong answers.

Each task includes:
- The problem code
- Typical LLM wrong answer (with explanation of why)
- Correct answer with precise technical explanation

## Topics covered
1. Late binding closures + mutable default arguments
2. Generator `.send()` protocol and `StopIteration.value`
3. Walrus operator `:=` scope leak in comprehensions
4. `__init_subclass__` execution order in diamond inheritance
5. `asyncio.CancelledError` inheritance change (Python 3.8+)

## Purpose
Designed for AI training data — evaluating whether models can correctly reason about Python's execution model rather than pattern-matching.
