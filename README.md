# Sequential Circuits: Latches

In this lab, you’ve learned about edge sensitive circuits and explored some of the power therein.

## Rubric

| Item | Description | Value |
| ---- | ----------- | ----- |
| Summary Answers | Your writings about what you learned in this lab. | 25% |
| Question 1 | Your answers to the question | 25% |
| Question 2 | Your answers to the question | 25% |
| Question 3 | Your answers to the question | 25% |

## Lab Questions
In this lab, we made a circuit that was based on a clock, but that clock was button C. In that case, the "clock" was what decided what our program did. When button C was pressed, it mimicked the D latch we did last week, where Q was stored as whatever the D input was. This worked in our lab because the D flipflop worked: which was the same as last week. In that case, it was easy to build the JK flipflop and the T flipflop, because JK was just a store/reset program, and T flipflop just built off of JK flipflop. Overall, this lab was a challenge, but super fun!

### What is different between edge and level sensitive circuits?
Edge-sensitive circuits react only when the clock flips, which stores data whenever we flip button C on or off in this lab. Level-sensitive circuits stay active the whole time the signal is on, which in comparison to last lab, button C toggles off and on.

### Why is it important to declare initial state?
Declaring an initial state makes sure the circuit starts with Q. We must declare an intial state otherwise Q will be unknown.

### What do edge sensitive circuits let us build?
Edge sensitive systems let us build systems that run on time or interaction, which allows for more precision on circuits that require time.
