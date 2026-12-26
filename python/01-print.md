# Say hello

In Python, `print` shows text. No semicolon is needed.

```python
print("Hello")
```

```cheat
`print("text")`
```

```quiz
{
  "question": "Which line is correct Python?",
  "options": [
    "print(\"Hi\")",
    "echo \"Hi\"",
    "System.out.println(\"Hi\")"
  ],
  "answer": 0,
  "explain": "Python uses print().",
  "hints": [
    "Shortest one with brackets."
  ]
}
```

```fill
{
  "question": "Show a text.",
  "code": "___(\"Python is fun\")",
  "answers": [
    [
      "print"
    ]
  ],
  "explain": "`print` writes a line.",
  "hints": [
    "It starts with p.",
    "Solution: print"
  ]
}
```

```type
{
  "question": "Print your own greeting.",
  "starter": "",
  "solution": "print(\"Hello, Codefox!\")",
  "checks": [
    {
      "pattern": "print\\s*\\(\\s*\"([^\"\\n]*)\"\\s*\\)",
      "message": "Write print(\"your text\")",
      "capture": "greeting"
    }
  ],
  "hints": [
    "Read the question again, part by part."
  ],
  "lang": "python",
  "output": "{greeting}"
}
```
