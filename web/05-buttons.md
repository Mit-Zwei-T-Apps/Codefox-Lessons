# Buttons and spacing

`<button>` creates a button. `padding` is space inside, `margin` is space outside.

```cheat
`padding` inside, `margin` outside.
```

```quiz
{
  "question": "Which is the space inside a box?",
  "options": [
    "margin",
    "padding",
    "border"
  ],
  "answer": 1,
  "explain": "Padding is between content and border.",
  "hints": [
    "Inside."
  ]
}
```

```fill
{
  "question": "Round the corners.",
  "code": "button { border-___: 8px; }",
  "answers": [
    [
      "radius"
    ]
  ],
  "explain": "`border-radius` rounds corners.",
  "hints": [
    "Think of a circle.",
    "Solution: radius"
  ]
}
```

```type
{
  "question": "Write a button with the text Play.",
  "starter": "",
  "solution": "<button>Play</button>",
  "checks": [
    {
      "pattern": "<button[^>]*>\\s*Play\\s*</button>",
      "message": "Use <button>Play</button>"
    }
  ],
  "hints": [
    "Read the question again, part by part."
  ],
  "lang": "html",
  "preview": true
}
```
