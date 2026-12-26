# Variables

Every variable has a type.

```cpp
int age = 12;
std::string name = "Alex";
```

```cheat
`int n = 1;` `std::string s = "a";`
```

```quiz
{
  "question": "Which type holds text?",
  "options": [
    "int",
    "std::string",
    "bool"
  ],
  "answer": 1,
  "explain": "std::string is for text.",
  "hints": [
    "Not a number."
  ]
}
```

```fill
{
  "question": "Create a number.",
  "code": "___ lives = 3;",
  "answers": [
    [
      "int"
    ]
  ],
  "explain": "int is for whole numbers.",
  "hints": [
    "Short for integer.",
    "Solution: int"
  ]
}
```

```type
{
  "question": "Create a std::string called name.",
  "starter": "",
  "solution": "std::string name = \"Alex\";",
  "checks": [
    {
      "pattern": "std::string\\s+name\\s*=\\s*\"((?:[^\"\\\\\\n]|\\\\.)*)\"\\s*;",
      "message": "Write std::string name = \"...\";",
      "capture": "name"
    }
  ],
  "hints": [
    "Read the question again, part by part."
  ],
  "output": "name = {name}"
}
```
