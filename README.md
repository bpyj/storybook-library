# Storybook Library

A static multilingual storybook catalogue and reader hosted on GitHub Pages. No backend is required.

## Add a book

1. Create a directory under `books/<book-id>/`.
2. Add a `book.json` using `books/christmas-in-japan/book.json` as a template.
3. Add text-free WebP illustrations under `pages/` and optional MP3 recordings under `audio/<language>/`.
4. Add a matching book record to `books/catalog.json` with a unique id, matching bookFile, cover image, languages, ageGroup, themes, difficulty and actual pageCount.
5. Commit the files. GitHub Pages will publish the updated library.

Reading modes are defined per book with a display label, locale, textKey, optional speechKey, and optional vocabIndex for the three-column vocabulary entries. Page audio is optional and mapped by locale. The default reader uses browser speech synthesis, and AI recordings are optional previews. Favourites and reading position are stored locally in each browser.
