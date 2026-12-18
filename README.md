<p align="center"><img src="vierai-bunny-192.png" width="96" alt="VierAI bunny" style="image-rendering: pixelated"></p>

<h1 align="center">VierAI</h1>
<p align="center"><b>AI-powered XIV addon forks: features and fixes</b></p>

> [!WARNING]
> **AI "vibe code" disclaimer:** these forks are built with heavy AI assistance. They are tested in real play, but use them at your own risk. They are unofficial and not endorsed by the original authors.

> [!CAUTION]
> **UNINSTALL the official plugin before installing a VierAI fork. Disabling it is NOT enough.**
> A disabled official copy can still clash with the fork (same settings, commands or hooks), and the fork won't work right. In `/xlplugins`, open **Installed Plugins**, find the official version and click **Uninstall**, then install the VierAI-fied one. Uninstalling does not delete your settings: they stay on disk. Most VierAI-fied forks are drop-in replacements that pick them up, so there's nothing to reconfigure: PlayerSync, Customize+ and Chat Bubbles+ use them as-is, and XIV Instant Messenger, Chat 2, XIVDeck and QuickSymbols copy them over on first start, and Glamourer uses the same settings folder as the official plugin. Wholist (VierAI-fied) is the exception and starts with fresh settings. Advanced Party Finder and Friend Status Sweep are original VierAI plugins, so there is no official version to uninstall.

## 🧩 Dalamud custom repo

```
https://raw.githubusercontent.com/VierAI/DalamudPlugins/main/vierai.json
```

1. In game, type `/xlsettings` and open the **Experimental** tab.
2. Paste the URL above into an empty **Custom Plugin Repositories** row, then click **+**.
3. Tick **Enabled** and click **Save and Close**.
4. Open `/xlplugins` and search for the plugin.

## 📦 Plugins

| Plugin | Source | Notes |
|---|---|---|
| **PlayerSync** (VierAI-fied) | [VierAI/MareSynchronosClient](https://github.com/VierAI/MareSynchronosClient) | Fixed freezes and half-loaded players, and added features such as a Noises window to mute modded sounds, five-tier download priority, an optional memory budget, a UID blocklist, and a one-line pair-request window. |
| **Customize+** (VierAI-fied) | [VierAI/CustomizePlus](https://github.com/VierAI/CustomizePlus) | Performance fixes to how character bone changes are applied. |
| **XIV Instant Messenger** (VierAI-fied) | [VierAI/XIVInstantMessenger](https://github.com/VierAI/XIVInstantMessenger) | Fixed interface issues and added features such as drag-to-select text (down to single characters, across messages), Ctrl+C and right-click copy, Copy link, and a scroll position that holds while you read back. |
| **Chat 2** (VierAI-fied) | [VierAI/ChatTwo](https://github.com/VierAI/ChatTwo) | Fixed FPS drops with long chat history and added features such as drag-to-select text with Ctrl+C and Copy link, and folding spammy system lines into one clickable line. |
| **Chat Bubbles+** (VierAI-fied) | [VierAI/ChatBubbles](https://github.com/VierAI/ChatBubbles) | Fixed the settings crash when Dalamud's chat-type list outgrew the plugin's channel slots, and added slider controls for bubble timer, scales, yalm distance and queue (Ctrl+click to type). |
| **XIVDeck** (VierAI-fied) | [VierAI/XIVDeck](https://github.com/VierAI/XIVDeck) | Use an Elgato Stream Deck as a hotbar. Adds real action and hotbar icons on your keys and lighter hotbar scanning. Needs the XIVDeck Stream Deck plugin too. |
| **Wholist** (VierAI-fied) | [VierAI/Wholist](https://github.com/VierAI/Wholist) | A compact list of nearby players, like WoW's `/who`. Adds an Open in Messenger option and a lighter nearby-player counter. |
| **Friend Status Sweep** | [VierAI/FriendStatusSweep](https://github.com/VierAI/FriendStatusSweep) | Original VierAI plugin. Refreshes every off-world friend's online status one at a time and tells you when it's done. |
| **QuickSymbols** (VierAI-fied) | [VierAI/QuickSymbols](https://github.com/VierAI/QuickSymbols) | Adds a quick special-symbol picker beside the chat mode button. `/qs` and the symbol picker also work when the game chat is hidden, sending symbols to Chat 2 or XIM or copying them to the clipboard. |
| **Advanced Party Finder** | [VierAI/AdvancedPartyFinder](https://github.com/VierAI/AdvancedPartyFinder) | Original VierAI plugin. Captures Party Finder listings across pages, decodes stylized glyphs, merges duplicate venue ads, tags venues, and travels there with Lifestream. |
| **Glamourer** (VierAI-fied) | [VierAI/Glamourer](https://github.com/VierAI/Glamourer) | Change and save the appearance of players. Adds Keep Sticky Outfit, which re-applies your last look after zone changes, and fixes bust size and dyes being reset. |

Versions are always current in `/xlplugins`.

## 🙏 Credits

All credit for the original plugins goes to their authors and communities. These forks only add features and fixes on top of their work. Original authors are welcome to contact me if they would like any change PR'd back upstream.
