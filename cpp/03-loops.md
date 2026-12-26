# Loops

A for loop looks like in Java.

```cpp
for (int i = 0; i < 3; i++) {
    std::cout << i;
}
```

```cheat
`for (int i = 0; i < 3; i++) { }`
```

```quiz
{
  "question": "What does this output?\n\nfor (int i = 0; i < 3; i++) std::cout << i;",
  "options": [
    "123",
    "012",
    "0123"
  ],
  "answer": 1,
  "explain": "i runs from 0 to 2.",
  "hints": [
    "Start at 0."
  ]
}
```

```order
{
  "question": "Order the loop.",
  "lines": [
    "for (int i = 0; i < 2; i++) {",
    "    std::cout << \"Hi\";",
    "}"
  ],
  "explain": "Head, body, closing brace.",
  "hints": [
    "for comes first."
  ]
}
```

```type
{
  "question": "Print \"Go\" three times with a for loop.",
  "starter": "",
  "solution": "for (int i = 0; i < 3; i++) {\n    std::cout << \"Go\" << std::endl;\n}",
  "checks": [
    {
      "pattern": "for\\s*\\(\\s*int\\s+\\w+\\s*=\\s*0\\s*;\\s*\\w+\\s*<\\s*3\\s*;\\s*\\w+\\+\\+\\s*\\)",
      "message": "Start at 0 and loop while i < 3."
    },
    {
      "pattern": "std::cout\\s*<<\\s*\"Go\"[^;]*;",
      "message": "Print \"Go\"."
    }
  ],
  "hints": [
    "Read the question again, part by part."
  ],
  "output": "Go\nGo\nGo"
}
```
