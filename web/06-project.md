# Project: profile card

Build a small card about yourself.

```cheat
A card: heading, paragraph, list.
```

```type
{
  "question": "Add a heading with your name.",
  "starter": "",
  "solution": "<h1>Alex</h1>",
  "checks": [
    {
      "pattern": "<h1>\\s*([^<]+?)\\s*</h1>",
      "message": "Use <h1>Name</h1>",
      "capture": "heading"
    }
  ],
  "hints": [
    "Read the question again, part by part."
  ],
  "lang": "html",
  "preview": true
}
```

```type
{
  "question": "Add a paragraph about you.",
  "starter": "",
  "solution": "<p>I like code.</p>",
  "checks": [
    {
      "pattern": "<p>\\s*([^<]+?)\\s*</p>",
      "message": "Use <p>...</p>",
      "capture": "text"
    }
  ],
  "hints": [
    "Read the question again, part by part."
  ],
  "lang": "html",
  "preview": true
}
```

```type
{
  "question": "Add a list with two hobbies.",
  "starter": "",
  "solution": "<ul>\n  <li>Games</li>\n  <li>Music</li>\n</ul>",
  "checks": [
    {
      "pattern": "<ul>\\s*<li>[^<]+</li>\\s*<li>[^<]+</li>\\s*</ul>",
      "message": "Use a ul with two li items."
    }
  ],
  "hints": [
    "Read the question again, part by part."
  ],
  "lang": "html",
  "preview": true
}
```
