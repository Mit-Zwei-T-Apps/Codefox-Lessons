# Boxes and classes

`<div>` is a box. A **class** gives it a name you can style.

```html
<style>
  .card { padding: 10px; border: 1px solid gray; }
</style>
<div class="card">Hello</div>
```

```cheat
`<div class="card">`, select with `.card`.
```

```quiz
{
  "question": "How do you select the class card in CSS?",
  "options": [
    "card",
    ".card",
    "#card"
  ],
  "answer": 1,
  "explain": "A class selector starts with a dot.",
  "hints": [
    "One small sign."
  ]
}
```

```fill
{
  "question": "Give the box a class.",
  "code": "<div ___=\"card\"></div>",
  "answers": [
    [
      "class"
    ]
  ],
  "explain": "The attribute is called class.",
  "hints": [
    "It names a group.",
    "Solution: class"
  ]
}
```

```type
{
  "question": "Create a div with the class box and some text.",
  "starter": "",
  "solution": "<div class=\"box\">Hi</div>",
  "checks": [
    {
      "pattern": "<div\\s+class=\"box\"\\s*>[^<]+</div>",
      "message": "Use <div class=\"box\">text</div>"
    }
  ],
  "hints": [
    "Read the question again, part by part."
  ],
  "lang": "html",
  "preview": true
}
```
