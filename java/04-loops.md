# Loops

A **loop** repeats code.

```java
for (int i = 0; i < 3; i++) {
    System.out.println(i);
}
```

This prints 0, 1 and 2. `i++` adds 1 after each round.

```cheat
`for (int i = 0; i < 3; i++) { }`
```

```quiz
{
  "question": "How often does this run?\n\nfor (int i = 0; i < 5; i++)",
  "options": [
    "4 times",
    "5 times",
    "6 times"
  ],
  "answer": 1,
  "explain": "i takes the values 0 to 4.",
  "hints": [
    "Count from 0."
  ]
}
```

```fill
{
  "question": "Count up by one.",
  "code": "for (int i = 0; i < 10; i___) {\n}",
  "answers": [
    [
      "++"
    ]
  ],
  "explain": "`i++` adds 1.",
  "hints": [
    "Two plus signs.",
    "Solution: ++"
  ]
}
```

```type
{
  "question": "Print \"Go\" three times with a for loop.",
  "starter": "",
  "solution": "for (int i = 0; i < 3; i++) {\n    System.out.println(\"Go\");\n}",
  "checks": [
    {
      "pattern": "for\\s*\\(\\s*int\\s+(\\w+)\\s*=\\s*0\\s*;\\s*\\w+\\s*<\\s*3\\s*;\\s*\\w+\\+\\+\\s*\\)",
      "message": "Start at 0 and loop while i < 3."
    },
    {
      "pattern": "System\\.out\\.println\\s*\\(\\s*\"Go\"\\s*\\)\\s*;",
      "message": "Print \"Go\" inside the loop."
    }
  ],
  "hints": [
    "Read the question again, part by part."
  ],
  "output": "Go\nGo\nGo"
}
```
