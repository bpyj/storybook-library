# Storybook Library

A static multilingual storybook catalogue and reader hosted on GitHub Pages. No backend is required.

## Add a book

1. Create a directory under `books/<book-id>/`.
2. Add a `book.json` using `books/christmas-in-japan/book.json` as a template.
3. Add text-free WebP illustrations under `pages/` and optional MP3 recordings under `audio/<language>/`.
4. Add a matching book record to `books/catalog.json` with a unique id, matching bookFile, cover image, languages, ageGroup, themes, difficulty and actual pageCount.
5. Commit the files. GitHub Pages will publish the updated library.

Reading modes are defined per book with a display label, locale, textKey, optional speechKey, and optional vocabIndex for the three-column vocabulary entries. Page audio is optional and mapped by locale. The default reader uses browser speech synthesis, and AI recordings are optional previews. Favourites and reading position are stored locally in each browser.

## Add a game (optional)

Add a `game` object to a book JSON containing `version`, `locale`, and `questions`. Each question has `type` (`choice` or `picture`), `prompt`, optional `romaji` and `english` hints, `options` (2–4 entries with a `label` and optional `icon`, `image`, `alt`, `romaji`, or `english`), a zero-based `answer`, `explanation`, and optional `explanationEnglish`. Image paths resolve relative to the book JSON. The final page links to `game.html?book=<book-id>`. Set the catalogue's `gameVersion` to match the game's version so the library can display the locally saved completion star. Questions are read using the device voice; no API is required. Increase game version when questions change. The game CSS adapts picture choices to portrait and landscape.
