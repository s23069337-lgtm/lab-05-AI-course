# Lab 05 — Conclusion

## 1. Which layer changed your results the most?

Layer 1 changed the outcomes most directly: the baseline was 16 / 4 / 4 (correct / wrong / no answer), and layer 1 became 18 / 6 / 0. Returning tool errors to the model let it continue, turning all four no-answers into attempts; two became correct and two became wrong. Layer 2 had exactly the same counts, so its five-step budget did not affect these runs. Layer 3 kept 18 correct answers but changed the balance to 18 / 4 / 2 by refusing two unsupported answers. Layer 1 changed what the agent could do after an error; layer 3 changed what it was willing to report.

## 2. One failure the full harness did not fix

Question q08 remained wrong with all three layers enabled. The trace shows that compare_regions returned the 2024 wage comparison, but the model replied “Jambyl” without the required ANSWER line. The harness asked it to finish in the required format, and it then reported “ANSWER: Jambyl.” The number of a tool result was not at issue: the model selected the wrong region from a grounded comparison. Grounding can check whether a value or name appears in tool output, but that does not prove the model interpreted the ranking correctly. I would add a deterministic rank check that compares the selected region with the minimum or maximum in the returned list. This costs a small amount of code and computation, and a parser or ranking-rule bug could still produce a bad check.

## 3. Workflow or agent for the monthly ranking?

For a monthly question with a known form—highest or lowest region for one indicator in one year—I would ship the fixed workflow. In my Part 1 run it got 13 of 15 fixed-shape questions correct, used 15 model calls and 3,852 tokens, and took 15.9 seconds. The bare agent got 9 of 15 correct, used 26 calls and 19,835 tokens, and took 51.0 seconds. A rank query has predictable inputs, so the workflow can extract the indicator and year once and use the comparison tool without asking the model to reason through a longer loop. I would choose the agent for open-ended questions that do not fit the fixed workflow; it answered 7 of the 9 open questions correctly in this run.

Written with ChatGPT, with the instructor's permission to use AI.
