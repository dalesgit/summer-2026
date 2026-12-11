---
_organized: true
---
This is where you configure SilverBullet to your liking. See [[^Library/Std/Config]] for a full list of configuration options.

```space-lua
config.set("plugs", {
  -- Add your plugs here (https://silverbullet.md/Plugs)
  -- Then run the `Plugs: Update` command to update them
})
```

```space-lua
-- managed-by: configuration-manager
-- boot: true
config.set("journal.prefix", "journal/")
command.update { name = "Open Command Palette", key = "Alt-/", mac = "" }
command.update { name = "Journal: Picker", key = "Alt-j", mac = "" }
command.update { name = "Navigate: Document Picker", key = "Alt-o", mac = "" }
command.update { name = "Navigate: Page Picker", key = "", mac = "" }
config.set("github.name", "Dale Hathaway")
config.set("github.email", "dhath12@gmail.com")
config.set("github.token", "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")
config.set("sync.documents", true)
```