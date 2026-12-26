# React to broken blocks

`BlockBreakEvent` fires when a player breaks a block.

```java
@EventHandler
public void onBreak(BlockBreakEvent event) {
    if (event.getBlock().getType() == Material.STONE) {
        event.getPlayer().sendMessage("Stone!");
    }
}
```

```cheat
`BlockBreakEvent`, `event.setCancelled(true);`
```

```quiz
{
  "question": "Which event fires when a block is broken?",
  "options": [
    "BlockBreakEvent",
    "BlockEvent",
    "BreakEvent"
  ],
  "answer": 0,
  "explain": "The name says what happens.",
  "hints": [
    "Block + Break"
  ]
}
```

```fill
{
  "question": "Cancel the event so the block stays.",
  "code": "event.___(true);",
  "answers": [
    [
      "setCancelled"
    ]
  ],
  "explain": "A cancelled event does not happen.",
  "hints": [
    "set + Cancelled",
    "Solution: setCancelled"
  ]
}
```

```type
{
  "question": "If the broken block is DIRT, cancel the event.",
  "starter": "",
  "solution": "if (event.getBlock().getType() == Material.DIRT) {\n    event.setCancelled(true);\n}",
  "checks": [
    {
      "pattern": "if\\s*\\(\\s*event\\.getBlock\\(\\)\\.getType\\(\\)\\s*==\\s*Material\\.DIRT\\s*\\)",
      "message": "Check event.getBlock().getType() == Material.DIRT"
    },
    {
      "pattern": "event\\.setCancelled\\s*\\(\\s*true\\s*\\)\\s*;",
      "message": "Cancel with event.setCancelled(true);"
    }
  ],
  "hints": [
    "Read the question again, part by part."
  ]
}
```
