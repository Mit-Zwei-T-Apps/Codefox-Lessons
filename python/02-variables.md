# Variables

A variable is created when you first give it a value.

```python
name = "Alex"
age = 12
print(name)
```

```cheat
`name = "Alex"`
```

```quiz
{
  "question": "What does this print?\n\nx = 2\nprint(x * 3)",
  "options": [
    "x * 3",
    "6",
    "23"
  ],
  "answer": 1,
  "explain": "x is 2 and 2 * 3 is 6.",
  "hints": [
    "Replace x."
  ]
}
```

```fill
{
  "question": "Store a number.",
  "code": "points ___ 10",
  "answers": [
    [
      "="
    ]
  ],
  "explain": "`=` stores a value.",
  "hints": [
    "One sign.",
    "Solution: ="
  ]
}
```

```type
{
  "question": "Create a variable name with your name.",
  "starter": "",
  "solution": "name = \"Alex\"",
  "checks": [
    {
      "pattern": "(?:^|\\n)\\s*name\\s*=\\s*\"([^\"\\n]*)\"",
      "message": "Write name = \"...\"",
      "capture": "name"
    }
  ],
  "hints": [
    "Read the question again, part by part."
  ],
  "lang": "python",
  "output": "name = {name}"
}
```
