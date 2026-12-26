# Give items

An **ItemStack** is a pile of items.

```java
player.getInventory().addItem(new ItemStack(Material.BREAD, 5));
```

```cheat
`player.getInventory().addItem(new ItemStack(Material.BREAD, 5));`
```

```quiz
{
  "question": "What does the 5 stand for?",
  "options": [
    "The slot",
    "The amount",
    "The damage"
  ],
  "answer": 1,
  "explain": "The second value is how many items.",
  "hints": [
    "How many?"
  ]
}
```

```fill
{
  "question": "Put it into the inventory.",
  "code": "player.getInventory().___(new ItemStack(Material.APPLE, 1));",
  "answers": [
    [
      "addItem"
    ]
  ],
  "explain": "`addItem` adds to the first free place.",
  "hints": [
    "add + Item",
    "Solution: addItem"
  ]
}
```

```type
{
  "question": "Give the player 3 diamonds.",
  "starter": "",
  "solution": "player.getInventory().addItem(new ItemStack(Material.DIAMOND, 3));",
  "checks": [
    {
      "pattern": "player\\.getInventory\\(\\)\\.addItem\\s*\\(\\s*new\\s+ItemStack\\s*\\(\\s*Material\\.DIAMOND\\s*,\\s*3\\s*\\)\\s*\\)\\s*;",
      "message": "Use addItem(new ItemStack(Material.DIAMOND, 3))"
    }
  ],
  "hints": [
    "Read the question again, part by part."
  ],
  "chat": [
    "You received 3 diamonds"
  ]
}
```
