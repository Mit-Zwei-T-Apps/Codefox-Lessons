# Project: starter kit

Build a small starter kit for new players.

```cheat
A kit is several `addItem` calls.
```

```type
{
  "question": "Give the player 16 pieces of bread.",
  "starter": "",
  "solution": "player.getInventory().addItem(new ItemStack(Material.BREAD, 16));",
  "checks": [
    {
      "pattern": "addItem\\s*\\(\\s*new\\s+ItemStack\\s*\\(\\s*Material\\.BREAD\\s*,\\s*16\\s*\\)\\s*\\)\\s*;",
      "message": "Add 16 BREAD."
    }
  ],
  "hints": [
    "Read the question again, part by part."
  ]
}
```

```type
{
  "question": "Give one stone sword (Material.STONE_SWORD).",
  "starter": "",
  "solution": "player.getInventory().addItem(new ItemStack(Material.STONE_SWORD, 1));",
  "checks": [
    {
      "pattern": "Material\\.STONE_SWORD\\s*,\\s*1\\s*\\)\\s*\\)\\s*;",
      "message": "Add 1 STONE_SWORD."
    }
  ],
  "hints": [
    "Read the question again, part by part."
  ]
}
```

```type
{
  "question": "Tell the player that the kit is ready.",
  "starter": "",
  "solution": "player.sendMessage(\"Your kit is ready!\");",
  "checks": [
    {
      "pattern": "player\\.sendMessage\\s*\\(\\s*\"((?:[^\"\\\\\\n]|\\\\.)*)\"\\s*\\)\\s*;",
      "message": "Use player.sendMessage(\"...\");",
      "capture": "kit"
    }
  ],
  "hints": [
    "Read the question again, part by part."
  ],
  "chat": [
    "{kit}"
  ]
}
```
