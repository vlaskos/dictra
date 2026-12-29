<div align="center">

<img src="images/icon.png" width="128" alt="Dictra icon: the letter D, from teal to orange">

# Dictra for Mac

Hold a shortcut and speak. Your words appear in the app you are in, translated if you like.<br>
The text, links and pictures you copy wait on a shelf with your dictations, one shortcut away.

[**Download the beta**](https://github.com/vlaskos/dictra/releases) · [Install](#install) · [Privacy](#privacy) · [Українською](README.uk.md)

macOS 26 or later · free while in beta

</div>

![The Dictra shelf on the right side of the screen, with two dictations and a picture](images/shelf-side.jpg)

## Say it instead of typing it

Hold `⌥⌘D`, talk, let go. The text appears where your cursor is. Hold `⌥⌘T` instead and it arrives in another language.

![Ukrainian speech became an English sentence in a draft, and both versions are on the shelf](images/dictation.jpg)

- **It detects the language you speak.** There is nothing to switch.
- **Translation into English, Ukrainian, Polish or Russian**, done by macOS on your Mac. Download the languages you need once, in
  Settings → Translation. Without them the text arrives as you said it.
- **Both versions are kept.** The card shows what you said and what was pasted, and you can search for either.
- **Four speech models**, from a small 75 MB one to Parakeet v3, which knows 25 European languages.
- **Tidier text.** With Apple Intelligence on, Dictra adds punctuation and drops “um” and repeated words. Apple Intelligence does
  not read Ukrainian, Russian or Polish yet, so text in those languages stays as you said it.

## Find what you copied an hour ago

Press `⌥⌘V` to open the shelf. It remembers text, links and pictures. Start typing to search, choose a
card and press `Return`: it is copied, and `⌘V` pastes it. If you want Dictra to paste it for you, choose **Into the active app** in
Settings → General.

![The shelf at the bottom of the screen in light mode, with tabs for history and three boards](images/shelf-bottom.jpg)

- **Boards** for things you use often. What is on a board stays there when history is cleared.
- **Any edge of the screen will do**, and the shelf can be light, dark or follow macOS.
- **Works without a mouse.** You can search, paste, pin, preview and delete from the keyboard.
- **You decide how long history lasts:** a day, a week, a month, a year or forever.
- **Backup to one file**, with a password if you want one.

## Install

1. Download `Dictra-<version>.dmg` from [Releases](https://github.com/vlaskos/dictra/releases) and open it.
2. Drag Dictra to Applications and open it from there.
3. macOS will say it cannot check the app. Close that message without moving Dictra to the Trash, open **System Settings →
   Privacy & Security**, scroll down and click **Open Anyway** next to Dictra. The warning comes back once more: confirm that you want
   to open it. macOS may ask for your password.
4. Follow the welcome window. It asks for the microphone, for permission to paste, and for a speech model to download.

> [!NOTE]
> Step 3 is there because the beta is not notarized by Apple yet. Each release lists a SHA-256 checksum, so you can make sure the
> file you downloaded is the one published here: `shasum -a 256 ~/Downloads/Dictra-<version>.dmg`

**Updating:** quit Dictra, then replace the app in Applications with the new one. History, boards and settings are kept. Until the
app is notarized, macOS may block the new version too, so repeat step 3, and it may ask for the permissions again.

## Shortcuts

| | |
|---|---|
| Dictate | hold `⌥⌘D` |
| Dictate and translate | hold `⌥⌘T` |
| Open or close the shelf | `⌥⌘V` |
| Paste, or paste as plain text | `Return`, `⇧Return` |
| Paste one of the first nine cards | `⌘1` to `⌘9` |
| Look closer, copy, open a link | `Space`, `⌘C`, `⌘O` |
| Delete, undo | `⌫`, `⌘Z` |
| Pin to a board | `⌥1` to `⌥9` |
| Next translation language | `⌘L` |
| New board, new text on a board | `⇧⌘N`, `⌘N` |

The first three work in every app and can be changed in Settings. The paste keys copy the card until you choose **Into the active app**
in Settings → General. To dictate without holding a key, right-click the menu bar icon and choose Dictate.

## Privacy

![Settings for speech models and privacy](images/settings.jpg)

- **Speech is recognized and translated on your Mac.** Recordings are not kept.
- **No account, no analytics, no ads.** Dictra has no server.
- **It goes online to download a speech model** from Hugging Face. Translation languages come from Apple when
  you ask for them in Settings. After that dictation and translation work offline.
- **Passwords are skipped** when the app you copy from marks them as secret. Some browser extensions do not, so you can list apps
  that Dictra should ignore, or pause it.
- **History stays in a folder on your Mac**, `~/Library/Application Support/Dictra`. Dictra does not encrypt it, so FileVault is
  worth turning on.

Dictra asks for two permissions. The **microphone** is for dictation. **Accessibility** lets it press `⌘V` for you. Without the
second one your text is copied and you paste it yourself.

## Good to know

- Dictra needs macOS 26. It is built for Apple silicon and Intel, but has not been tried on an Intel Mac yet.
- `⌥⌘D` also hides the Dock in macOS. If that bothers you, choose another shortcut.
- The interface is in English and Ukrainian.

## Feedback

Found a bug, or is something missing? [Open an issue](https://github.com/vlaskos/dictra/issues/new/choose). Issues are public, so please
cover private text in screenshots of the shelf.

## License

Dictra is free to use, but it is not open source. This repository holds the description and the releases, not the code. See
[LICENSE](LICENSE), and [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) for the libraries and models it is built with.

© 2026 Vladyslav Kosyi
