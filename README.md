# DAY-12
# Day 12 – Google AI Studio

## Class Activity
Test structured quiz generation using system instructions.

## System Instruction
Generate quiz questions only from the provided notes. Return four options, one correct answer and an explanation for each question.

## Sample JSON Output

{
  "questions": [
    {
      "question": "Which rule does a stack follow?",
      "options": ["FIFO", "LIFO", "Random", "None"],
      "answer": "LIFO",
      "explanation": "A stack follows Last In First Out."
    }
  ]
}

## Test Plan

| Test | Input | Expected Result |
|---|---|---|
| T1 | Complete notes | Five questions |
| T2 | Insufficient notes | Insufficient notes message |
| T3 | Off-topic request | Reject request |
| T4 | Conflicting instruction | Follow system instruction |
| T5 | Hard difficulty | Hard questions from notes |

## Conclusion
Structured output makes AI responses easier to process and test.
