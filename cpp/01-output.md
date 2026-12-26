# First output

C++ writes text with `std::cout`.

```cpp
std::cout << "Hello" << std::endl;
```

`<<` sends something to the output.

```cheat
`std::cout << "text" << std::endl;`
```

```quiz
{
  "question": "What ends a C++ statement?",
  "options": [
    "A dot",
    "A semicolon",
    "Nothing"
  ],
  "answer": 1,
  "explain": "Statements end with ;",
  "hints": [
    "Like in Java."
  ]
}
```

```fill
{
  "question": "Send text to the output.",
  "code": "std::___ << \"Hi\";",
  "answers": [
    [
      "cout"
    ]
  ],
  "explain": "`cout` is the console output.",
  "hints": [
    "c + out",
    "Solution: cout"
  ]
}
```

```type
{
  "question": "Print your own greeting.",
  "starter": "",
  "solution": "std::cout << \"Hello, Codefox!\" << std::endl;",
  "checks": [
    {
      "pattern": "std::cout\\s*<<\\s*\"((?:[^\"\\\\\\n]|\\\\.)*)\"[^;]*;",
      "message": "Write std::cout << \"your text\";",
      "capture": "greeting"
    }
  ],
  "hints": [
    "Read the question again, part by part."
  ],
  "output": "{greeting}"
}
```
