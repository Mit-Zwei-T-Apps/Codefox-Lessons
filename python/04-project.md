# Project: counting game

Use a variable, a loop and print.

```python
for i in range(3):
    print(i)
```

```cheat
`for i in range(3):`
```

```type
{
  "question": "Create a variable rounds with the value 3.",
  "starter": "",
  "solution": "rounds = 3",
  "checks": [
    {
      "pattern": "(?:^|\\n)\\s*rounds\\s*=\\s*3\\s*(?=\\n|$)",
      "message": "Write rounds = 3"
    }
  ],
  "hints": [
    "Read the question again, part by part."
  ],
  "lang": "python"
}
```

```type
{
  "question": "Loop rounds times and print \"Go\".",
  "starter": "",
  "solution": "for i in range(rounds):\n    print(\"Go\")",
  "checks": [
    {
      "pattern": "for\\s+\\w+\\s+in\\s+range\\s*\\(\\s*rounds\\s*\\)\\s*:",
      "message": "Use for i in range(rounds):"
    },
    {
      "pattern": "\\n[ \\t]+print\\s*\\(\\s*\"Go\"\\s*\\)",
      "message": "Indent print(\"Go\")."
    }
  ],
  "hints": [
    "Read the question again, part by part."
  ],
  "lang": "python",
  "output": "Go\nGo\nGo"
}
```
