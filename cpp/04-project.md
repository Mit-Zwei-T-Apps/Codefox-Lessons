# Project: scoreboard

Combine a variable, a decision and output.

```cheat
Variable, if and output together.
```

```type
{
  "question": "Create an int called score with the value 120.",
  "starter": "",
  "solution": "int score = 120;",
  "checks": [
    {
      "pattern": "int\\s+score\\s*=\\s*120\\s*;",
      "message": "Write int score = 120;"
    }
  ],
  "hints": [
    "Read the question again, part by part."
  ]
}
```

```type
{
  "question": "If score is at least 100, print \"Win\".",
  "starter": "",
  "solution": "if (score >= 100) {\n    std::cout << \"Win\";\n}",
  "checks": [
    {
      "pattern": "if\\s*\\(\\s*score\\s*>=\\s*100\\s*\\)",
      "message": "Check score >= 100."
    },
    {
      "pattern": "std::cout\\s*<<\\s*\"Win\"[^;]*;",
      "message": "Print \"Win\"."
    }
  ],
  "hints": [
    "Read the question again, part by part."
  ],
  "output": "Win"
}
```
