# Project: number game

Put it together: a variable, a loop and a decision.

```cheat
Variable, loop and if work together.
```

```type
{
  "question": "Create an int variable called secret with any number.",
  "starter": "",
  "solution": "int secret = 7;",
  "checks": [
    {
      "pattern": "int\\s+secret\\s*=\\s*\\d+\\s*;",
      "message": "Write: int secret = 7;"
    }
  ],
  "hints": [
    "Read the question again, part by part."
  ]
}
```

```type
{
  "question": "Loop i from 1 to 10 (use i <= 10).",
  "starter": "",
  "solution": "for (int i = 1; i <= 10; i++) {\n}",
  "checks": [
    {
      "pattern": "for\\s*\\(\\s*int\\s+i\\s*=\\s*1\\s*;\\s*i\\s*<=\\s*10\\s*;\\s*i\\+\\+\\s*\\)",
      "message": "Use: for (int i = 1; i <= 10; i++)"
    }
  ],
  "hints": [
    "Read the question again, part by part."
  ]
}
```

```type
{
  "question": "Inside the loop: if i equals secret, print \"Found it\".",
  "starter": "",
  "solution": "if (i == secret) {\n    System.out.println(\"Found it\");\n}",
  "checks": [
    {
      "pattern": "if\\s*\\(\\s*(i\\s*==\\s*secret|secret\\s*==\\s*i)\\s*\\)",
      "message": "Compare with i == secret."
    },
    {
      "pattern": "println\\s*\\(\\s*\"Found it\"\\s*\\)\\s*;",
      "message": "Print \"Found it\"."
    }
  ],
  "hints": [
    "Read the question again, part by part."
  ],
  "output": "Found it"
}
```
