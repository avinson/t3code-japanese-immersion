# Japanese Immersion

Learn Japanese from the coding replies you already read. This is an **unofficial add-on for T3 Code Desktop v0.1.18**, independent of T3 Tools, Inc. It is not endorsed or maintained by T3 Tools.

[Download the latest release](https://github.com/avinson/t3code-japanese-immersion/releases/latest) · [Upstream custom frontend guide](https://github.com/pingdotgg/t3code/blob/v0.1.18/docs/user/custom-frontends.md)

## Install on macOS

1. Check **About T3 Code** for version **0.1.18**. Other releases may have incompatible desktop APIs.
2. Download **Japanese-Immersion.zip** from the release assets. The automatic GitHub source archives only contain documentation.
3. Unzip it into a folder you want to keep. The package includes the compiled add-on, Core 2k6k vocabulary and offline pronunciation clips. The installer downloads the matching upstream source and builds the frontend on your Mac. You'll need Git, Node.js **26.15.1**, pnpm **12.26.0**, internet access for installation and several GB of free space.
4. Open Terminal in the extracted folder and run `bash install.sh`. The first build may take several minutes. Copy the folder path it prints.
5. Save unsent drafts. Choose **View → Use Custom Frontend…** and paste that path. Custom frontends run with desktop privileges, including access to conversations and tools. Review the installer and only choose **Trust and Use** if you trust the package. This reloads the window.

## Start reading

Open **あ** in a thread header to switch immersion on or off. Try a reply containing “I’ll finish today. We can deploy tomorrow.” You might see **きょう** for “today” and **あした** for “tomorrow.” Hover or focus a word to see the original English, romaji and meaning. Click to pin, press the speaker to listen or use **ⓘ** for details. Escape closes the card.

| Intensity | Maximum substitutions |
| --- | --- |
| Light | One per reply |
| Casual | One per paragraph |
| Balanced | Three per paragraph |
| Intensive | Five per paragraph |
| Full | Every eligible occurrence |

In **Advanced**, turn on **Include katakana** for Core loanwords plus 2,000 extra words, including サーバー (server), ファイル (file) and データベース (database). All have offline audio.

Set **Native vocabulary intensity** and **Katakana intensity** independently. Native vocabulary starts at Balanced and katakana starts at Light when enabled. For reading practice, try **Full** for native vocabulary and **Light** for katakana. You’ll see every eligible native match plus at most one katakana word per reply. Both groups share the daily new-word target.

**Include katakana** and **Include verbs** both start unchecked. You can also choose kana, kanji or furigana and adjust the daily target. Choose **Full** and **All vocabulary** to see every eligible match without scheduling filters. Code blocks, links and many ambiguous English words are skipped. Only finished assistant replies are eligible. Copying keeps the original English.

## How learning works

The default FSRS mode favors due reviews and words already introduced today. New words are picked from the reply in Core frequency order. The daily target starts at 20 different new words. After that, a reply with no due or already introduced match can still introduce one new word. The target resets at local midnight. Old replies can also introduce vocabulary when first rendered.

- **❌ Again**, **👍 Good** and **🚀 Easy** update one word’s review schedule. The selected grade follows the word across replies. Click another emoji to correct the latest review, or click the same one to confirm without changing the schedule. When the word is due, the selection clears. Words reviewed several times in v0.1.0 become editable after their next review.
- **Seen** counts distinct messages in which at least half the word was on screen for a continuous second in a visible tab. Reopening a reply doesn't count twice. Sightings never grade a word.
- The catalog has 5,999 Core entries and 2,000 supplemental katakana entries. Conservative matching makes a subset eligible for substitution. The audio uses original Anki recordings where available and ElevenLabs for missing words. You don't need API keys. Matching, playback and progress tracking run locally. Your usual coding agents still use their normal connections.

## Update or remove

Extract each new release into a fresh folder, run its installer and select the new build path. The app needs the selected folder to stay in place. **View → Restore Bundled Frontend** returns to the standard app, even if the custom page fails to load. Restore it before deleting the folder or upgrading to an unsupported desktop version.

Progress belongs to your local desktop profile. It doesn't sync to Anki or other devices. Clearing desktop site data can erase it.
