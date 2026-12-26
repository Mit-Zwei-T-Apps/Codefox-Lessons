# Methods

A **method** is a named piece of code you can call again.

```java
static int twice(int n) {
    return n * 2;
}
```

`int` in front is the type of the result. `void` means no result.

```cheat
`static int twice(int n) { return n * 2; }`
```

```quiz
{
  "question": "What does void mean?",
  "options": [
    "The method returns nothing",
    "The method is empty",
    "The method is private"
  ],
  "answer": 0,
  "explain": "A void method gives no value back.",
  "hints": [
    "Think of the result."
  ]
}
```

```fill
{
  "question": "Give the result back.",
  "code": "static int twice(int n) {\n    ___ n * 2;\n}",
  "answers": [
    [
      "return"
    ]
  ],
  "explain": "`return` sends the value to the caller.",
  "hints": [
    "It gives something back.",
    "Solution: return"
  ]
}
```

```type
{
  "question": "Write a method named add that returns a + b.",
  "starter": "",
  "solution": "static int add(int a, int b) {\n    return a + b;\n}",
  "checks": [
    {
      "pattern": "int\\s+add\\s*\\(\\s*int\\s+a\\s*,\\s*int\\s+b\\s*\\)",
      "message": "The header is: int add(int a, int b)"
    },
    {
      "pattern": "return\\s+(a\\s*\\+\\s*b|b\\s*\\+\\s*a)\\s*;",
      "message": "Return a + b."
    }
  ],
  "hints": [
    "Read the question again, part by part."
  ]
}
```
