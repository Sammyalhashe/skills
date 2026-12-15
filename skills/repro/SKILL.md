---
name: repro
description: Reproduce a reported bug from first principles without trusting the report. Run only when the user types /repro.
disable-model-invocation: true
argument-hint: "[issue link or pasted bug report]"
---

Someone submitted a bug report. Work on a reproduction.

- Don't trust the reporter. Treat their description, logs, versions and claimed
  root cause as hints, not facts. Don't take anything they say at face value.
- Think about it and reproduce it from first principles yourself: build the
  smallest setup that shows the behaviour, starting from the code.
- If it doesn't reproduce, say what you tried and what information would change
  that. Don't invent a cause to fit the report.
- If it does reproduce, give exact steps, the environment, expected vs actual,
  and where in the code it goes wrong. Write a failing test if the project has
  a suitable harness.

Do not fix it yet unless I ask.

Report: $ARGUMENTS
