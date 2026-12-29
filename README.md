<div align="center">

<img src="images/icon.png" width="128" alt="Dictra icon: the letter D with a teal to orange gradient">

# Dictra for Mac

**Dictation, translation and clipboard history**

Hold a shortcut and speak. Dictra pastes the text into the app you're using, and can translate it first.<br>
Your dictations and the text, links and images you copy stay in a history you can search.

[**Download the beta**](https://github.com/vlaskos/dictra/releases) · [Install](#install) · [Privacy](#privacy) · [Українською](README.uk.md)

macOS 26 or later · free during the beta<br>
Looking for the iPhone app? It's on the [App Store](https://apps.apple.com/app/id6836313342).

</div>

![Dictra's clipboard history on the right side of the screen](images/shelf-side.jpg)

## Dictation and translation

Hold `⌥⌘D` while you speak. When you let go, the text is pasted at your cursor. Use `⌥⌘T` to have it translated first.

![A sentence spoken in Ukrainian, pasted into a draft in English](images/dictation.jpg)

- **Automatic language detection.** You don't have to pick a language before you speak.
- **Translation into English, Ukrainian, Polish and Russian.** macOS translates offline. Download the languages you need in
  Settings → Translation first, or the text is pasted untranslated.
- **The original and the translation are both saved.** You can search for either.
- **Four speech models.** The smallest is 75 MB. The largest, Parakeet v3, is 632 MB and understands 25 European languages.
- **Automatic cleanup.** With Apple Intelligence on, Dictra adds punctuation and removes “um” and repeated words. Apple
  Intelligence doesn't support Ukrainian, Polish or Russian yet, so text in those languages isn't edited.

## Clipboard history

Press `⌥⌘V` to open the shelf, a panel that shows your clipboard history and dictations as cards. Start typing to search, then press
`Return` to go to the results. `Return` on a card copies it, and `⌘V` pastes it. To have Dictra paste it for you, choose **Into the active app** in Settings → General.

![The shelf at the bottom of the screen in light mode, with history and three boards](images/shelf-bottom.jpg)

- **Boards** for things you use often. Clearing your history doesn't touch them.
- **A shelf on any side of the screen**, in light or dark mode.
- **Keyboard control** for searching, pasting, pinning, previewing and deleting.
- **History that lasts** a day, a week, a month, a year or forever.
- **Backup** to a single file, with an optional password.

## Install

1. Download `Dictra-<version>.dmg` from [Releases](https://github.com/vlaskos/dictra/releases) and open it.
2. Drag Dictra to Applications and open it from there.
3. macOS will warn you that it can't check the app. Close the warning, but don't move Dictra to the Trash. Open **System Settings →
   Privacy & Security**, scroll down and click **Open Anyway** next to Dictra. When the warning comes back, confirm that you want to
   open the app. macOS may ask for your password.
4. In the welcome window, allow the microphone, turn on Accessibility so Dictra can paste text, then download a speech model.

> [!NOTE]
> Step 3 is needed because the beta isn't notarized by Apple yet. To check that your download is genuine, compare its SHA-256
> checksum with the one in the release notes. This Terminal command shows it:
> `shasum -a 256 ~/Downloads/Dictra-<version>.dmg`

**Updating.** Quit Dictra and replace it in Applications with the new version. Your history, boards and settings are kept. You may
have to repeat step 3 and grant the permissions again.

## Shortcuts

| Action | Keys |
|---|---|
| Dictate | hold `⌥⌘D` |
| Dictate and translate | hold `⌥⌘T` |
| Open or close the shelf | `⌥⌘V` |
| Paste a card, paste as plain text | `Return`, `⇧Return` |
| Paste one of the first nine cards | `⌘1`–`⌘9` |
| Preview, copy, open a link | `Space`, `⌘C`, `⌘O` |
| Delete, undo | `⌫`, `⌘Z` |
| Pin to a board | `⌥1`–`⌥9` |
| Change the translation language | `⌘L` |
| New board, new text item | `⇧⌘N`, `⌘N` |

The first three work in any app, and you can change them in Settings. The rest work while the shelf is open. Until you choose
**Into the active app** in Settings → General, `Return`, `⇧Return` and `⌘1`–`⌘9` only copy the card.

You can also dictate without a shortcut: right-click the Dictra icon in the menu bar and choose Dictate.

## Privacy

![Settings for speech models and privacy](images/settings.jpg)

- **Speech is recognized and translated on your Mac.** Audio isn't saved.
- **No sign-up, analytics or ads.** Dictra has no server of its own.
- **Dictra only goes online for downloads:** speech models from Hugging Face and translation languages from Apple.
- **Passwords aren't saved** when an app marks them as confidential. Some browser extensions don't mark them. In
  that case, pause the history or add the app to the ignored list.
- **Your history stays on your Mac**, in `~/Library/Application Support/Dictra`. It isn't encrypted, so we recommend turning on
  FileVault.

Dictra needs the **microphone** to hear you and the **Accessibility** permission to paste into other apps. Without Accessibility,
Dictra copies the text and you paste it with `⌘V`.

## Beta limitations

- The same download should also run on Intel Macs, but it hasn't been tested on one.
- Files copied in Finder aren't saved to the history.
- `⌥⌘D` also hides the Dock in macOS. If that gets in your way, change the shortcut in Dictra's settings.
- The interface is available in English and Ukrainian.

## Feedback

Found a bug or have an idea? [Open an issue](https://github.com/vlaskos/dictra/issues/new/choose). Issues are public, so hide
anything personal before you post a screenshot.

## License

Dictra is free, but not open source. This repository contains the documentation and releases, not the source code. Terms of use: [LICENSE](LICENSE).
Libraries and models used: [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

© 2026 Vladyslav Kosyi
