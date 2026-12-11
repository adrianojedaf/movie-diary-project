# Design: Proposal 1 "Projector"

The chosen design for Movie Diary. This file explains what the PDFs cannot show: exact values, what each component looks like with real data, and which parts of the PDFs are only sample content.

The project rules (`README.md`, `CLAUDE.md`, `PLAN.md`) always come first. If this file disagrees with them, follow the rules.

## 1. Files

| File | What it shows |
|---|---|
| `projector-full-page.pdf` | The finished pages. Page 1 is the desktop Home, page 2 the desktop Journal, pages 3–4 the same pages on mobile (390 px). |
| `projector-presentation.pdf` | The design board: cover, style guide (page 2), annotated Home, search dialog, loading and error states, annotated Journal, empty journal and mobile, team notes. |

## 2. Sample content in the PDFs: do not copy it

- **Movies, titles, ratings, notes and counts are invented.** The real ones come from TMDB and `localStorage`.
- **Posters are coloured gradients with the title written on them.** In the app they are real TMDB images (see section 5).
- **The genre on cards and journal entries** ("Sci-Fi", "Drama"…) is not available directly: TMDB only sends `genre_ids`, and our favourite object does not store genres. Show **year and rating only**. Genres are an optional extra for later.
- **The count badge next to "My Reel" in the navbar** is an optional extra, not part of FR001–FR017.
- **The loading frames** (countdown circle and grey skeleton cards) are optional too. The requirements only ask for error and empty messages (FR013).

## 3. Who builds what

- **Static layout** (FR006 and FR008): head, navbar, hero, section titles, footer and the empty dialog shell. It has its own prompt. It leaves these containers empty, for the JS:

  | id | Page | What JS puts in it |
  |---|---|---|
  | `popular-movies` | Home | the popular movie cards, or the error message |
  | `search-form`, `search-input` | Home | (read the query from here) |
  | `search-dialog` | Home | the `<dialog>`; open it with `showModal()` |
  | `search-title` | Home | `Results for “matrix”` |
  | `search-results` | Home | result cards, or the "no results" or error message |
  | `favourites-count` | Journal | `4 FRAMES ON THIS REEL` |
  | `favourites-list` | Journal | the journal entries, or the empty state |

- **Dynamic components** (FR009–FR017): cards, messages, journal entries. Each person who builds one of them with JS uses the markup in section 6. Writing the markup and the Tailwind classes is allowed help from Claude. The JS that creates the elements, fills them and reacts to clicks is written by the group.

## 4. Style guide

**Colours** (defined in the `@theme` block of both pages):

| Token | Hex | Use |
|---|---|---|
| `ink` | `#0d0b09` | page background, sprocket holes |
| `booth` | `#16120e` | navbar, dialog |
| `frame` | `#211b15` | cards, film strips, borders |
| `screen` | `#2b241c` | hero panel gradient |
| `amber` | `#e8a33d` | accent, main buttons, rating |
| `amber-light` | `#f7cd7e` | button hover, light beam |
| `cream` | `#f3e9d7` | main text, note card |
| `dust` | `#a8998a` | secondary text |
| `alarm` | `#d9534f` | errors, "Cut" hover |

**Fonts** (Google Fonts):
- `font-display`, Playfair Display: page and section titles, movie titles in big sizes. Italic amber for the highlighted word.
- `font-sans`, Inter: everything else.
- `font-type`, Special Elite (typewriter): small labels in capitals with `tracking-widest` (`NO POSTER`, `MY NOTE`, the count), and the note text.

**Shapes:**
- Buttons and inputs are pills (`rounded-full`).
- Panels and messages use `rounded-2xl`; cards use `rounded-lg`.
- Film-strip sprockets frame the navbar, footer, dialog, cards and journal entries.

**Wording** (the cinema theme):

| Thing | Text |
|---|---|
| Home link | Now Showing |
| Journal link | My Reel |
| Search button | Roll film |
| Add favourite | ＋ Add to my reel |
| Already saved | ✓ On my reel |
| Remove from journal | Cut |

## 5. TMDB data on screen

| Shown | From | Format |
|---|---|---|
| Poster | `poster_path` | `https://image.tmdb.org/t/p/w500` + `poster_path`. If it is `null`, show the "NO POSTER" fallback. |
| Title | `title` | Cut to one line on cards (`truncate`); full title in the `title` attribute. |
| Year | `release_date` | First 4 characters. It can be an empty string: then leave the year out. |
| Rating | `vote_average` | One decimal, amber: `★ 7.4` |
| Overview | `overview` | Journal only, 2 lines max (`line-clamp-2`). It can be empty. |

## 6. Dynamic components

Every snippet below is the **target markup with its Tailwind classes**, for whoever builds that part. It is not code to paste as it is: the group decides how to create and fill it from JS. `{…}` marks the data.

### Utilities to add to the style block

Add these next to the `@theme` block (not inside it), in the same `<style type="text/tailwindcss">`. They keep `class` attributes free of underscores (a project naming rule):

```css
/* Sprocket strip on the sides of a card */
@utility film-strip-card {
  width: 0.75rem;
  flex-shrink: 0;
  background-image: repeating-linear-gradient(to bottom, var(--color-ink) 0 10px, transparent 10px 18px);
  background-size: 5px 14px;
  background-position: center;
  background-repeat: repeat-y;
}
/* Wider strip on the sides of a journal entry */
@utility film-strip-entry {
  width: 1.25rem;
  flex-shrink: 0;
  background-color: var(--color-frame);
  background-image: repeating-linear-gradient(to bottom, var(--color-ink) 0 10px, transparent 10px 18px);
  background-size: 8px 18px;
  background-position: center;
  background-repeat: repeat-y;
}
/* Lined index card behind the note text */
@utility note-lines {
  background-image: repeating-linear-gradient(to bottom, transparent 0 23px, #e4d6bd 23px 24px);
}
/* Journal entry: poster column and text column (use as sm:entry-grid) */
@utility entry-grid {
  grid-template-columns: 9rem 1fr;
}
```

### Movie card (FR011, with FR012 and FR014)

Used in both `popular-movies` and `search-results`.

```html
<article class="flex overflow-hidden rounded-lg bg-frame shadow-lg ring-1 ring-white/5 transition hover:-translate-y-1 hover:ring-amber/40">
  <div class="film-strip-card"></div>
  <div class="flex min-w-0 flex-1 flex-col py-3">
    <img src="{poster url}" alt="{title} poster" class="aspect-2/3 w-full rounded-sm object-cover" />
    <div class="flex flex-1 flex-col px-1 pt-3">
      <h3 class="truncate font-semibold" title="{title}">{title}</h3>
      <p class="mt-1 flex items-center gap-2 text-xs text-dust">
        <span>{year}</span><span aria-hidden="true">·</span><span class="text-amber">★ {rating}</span>
      </p>
      <button type="button" data-movie-id="{id}" aria-pressed="false"
        class="group mt-3 flex items-center justify-center gap-2 rounded-full border border-amber/40 py-2 text-xs font-semibold text-amber transition hover:bg-amber/10 aria-pressed:border-amber aria-pressed:bg-amber aria-pressed:text-ink">
        <span class="group-aria-pressed:hidden">＋ Add to my reel</span>
        <span class="hidden group-aria-pressed:inline">✓ On my reel</span>
      </button>
    </div>
  </div>
  <div class="film-strip-card"></div>
</article>
```

- **FR014:** the button's look is driven by `aria-pressed`. JS only sets it to `"true"` or `"false"`, and the classes show the right text and colour. Set it when the card is created (is this id already saved?) and flip it on click.
- **No poster:** instead of the `<img>`:

  ```html
  <div class="flex aspect-2/3 flex-col items-center justify-center gap-3 rounded-sm bg-ink text-dust">
    <span class="font-type text-xs tracking-widest">NO POSTER</span>
  </div>
  ```

**Grids:**
- Popular movies: `grid grid-cols-2 gap-5 sm:grid-cols-3 lg:grid-cols-4 xl:grid-cols-6`.
- Search results: `grid grid-cols-2 gap-5 sm:grid-cols-3 md:grid-cols-4`, inside a wrapper with `max-h-[65vh] overflow-y-auto`, so long result lists scroll inside the dialog.
- Above the results, a small line: `<p class="mb-4 text-sm text-dust">{n} films found</p>`.

### Messages: error and empty (FR013)

One layout for every message:

```html
<div class="mx-auto flex max-w-lg flex-col items-center rounded-2xl border border-dashed border-frame px-6 py-14 text-center">
  <h3 class="font-display text-2xl font-bold">{title}</h3>
  <p class="mt-2 text-sm text-dust">{text}</p>
</div>
```

| Where | Title | Text |
|---|---|---|
| `popular-movies`, the fetch failed | The projector jammed | We couldn't load the popular movies. Check your connection or your TMDB token, then try again. |
| `search-results`, nothing found | No reels match “{query}” | Check the spelling or try another title. |
| `search-results`, the fetch failed | Search failed | Something went wrong while searching TMDB. Please try again. |

The boards also show:
- a "Try again" button on the popular error (optional);
- an icon above the title: a broken film strip in `text-alarm` for errors, an empty reel in `text-dust` for "no results". It is optional; copy the SVGs from the board if you want them.

### Search dialog behaviour (FR010)

- Submitting the form (Enter or "Roll film") fetches the search and opens the dialog with `showModal()`. An empty query does nothing.
- `search-title` shows `Results for “{query}”`.
- It closes with the X button (already in the HTML), the Escape key (built into `<dialog>`) and, optionally, a click on the backdrop.

### Journal entry (FR015, FR016, FR017)

One entry per saved movie, inside `favourites-list`. The list wrapper is `space-y-1 rounded-2xl bg-ink`, so the entries look like one long film strip.

```html
<article data-movie-id="{id}" class="flex overflow-hidden rounded-xl bg-frame ring-1 ring-white/5">
  <div class="film-strip-entry"></div>
  <div class="grid flex-1 gap-6 py-5 pr-2 sm:entry-grid">
    <img src="{poster url}" alt="{title} poster" class="mx-auto aspect-2/3 w-32 rounded object-cover sm:w-36" />
    <div class="flex min-w-0 flex-col">
      <div class="flex items-start justify-between gap-4">
        <div>
          <h2 class="font-display text-2xl font-bold">{title}</h2>
          <p class="mt-1 text-sm text-dust">{year} · <span class="text-amber">★ {rating}</span></p>
        </div>
        <button type="button" class="flex shrink-0 items-center gap-1.5 rounded-full border border-frame bg-ink/40 px-3 py-1.5 text-xs text-dust transition hover:border-alarm hover:text-alarm">Cut</button>
      </div>
      <p class="mt-3 line-clamp-2 text-sm text-dust/90">{overview}</p>
      <label for="note-{id}" class="mt-4 mb-1.5 font-type text-xs tracking-widest text-dust">MY NOTE</label>
      <div class="rounded-lg bg-cream p-1 shadow-inner">
        <textarea id="note-{id}" rows="2" placeholder="What did you think? Where did you watch it?"
          class="note-lines block w-full resize-none rounded-md bg-cream px-3 py-1 font-type text-sm leading-6 text-ink placeholder:text-ink/40 focus:outline-none">{note}</textarea>
      </div>
      <div class="mt-2 flex items-center justify-end gap-3">
        <span class="hidden font-type text-xs text-amber">✓ NOTE SAVED</span>
        <button type="button" class="rounded-full bg-amber px-4 py-1.5 text-xs font-semibold text-ink hover:bg-amber-light">Save note</button>
      </div>
    </div>
  </div>
  <div class="film-strip-entry"></div>
</article>
```

- `sm:entry-grid` is the `entry-grid` utility above. It replaces `sm:grid-cols-[9rem_1fr]`, which needs an underscore.
- **FR016:**
  - "Save note" stores the textarea's text in that favourite's `note` field;
  - "✓ NOTE SAVED" is shown for a moment after saving, as feedback;
  - after a reload, the textarea shows the saved note.
- **FR017:** "Cut" removes the favourite from `localStorage` and removes this `<article>` from the page, with no reload. Then update `favourites-count`.
- **Count text:** `{n} FRAMES ON THIS REEL`, or `1 FRAME ON THIS REEL` for one.

### Empty journal

Shown in `favourites-list` when there are no favourites: on first visit, and right after the last one is cut.

```html
<div class="flex flex-col items-center rounded-2xl border border-dashed border-frame px-6 py-20 text-center">
  <h2 class="font-display text-3xl font-bold">Your reel is empty</h2>
  <p class="mt-2 max-w-sm text-dust">Add films from the homepage or from a search, and they'll be spliced in here.</p>
  <a href="index.html" class="mt-6 rounded-full bg-amber px-6 py-2.5 text-sm font-semibold text-ink hover:bg-amber-light">Browse popular movies</a>
</div>
```

The board shows a slowly spinning empty reel above the title (optional, use `motion-safe:animate-spin`).

## 7. Naming and accessibility

- **Names:** ids, classes, `data-` attributes and custom utilities are kebab-case, in English, short and with no abbreviations. No underscores.
- **Ids are unique.** For things that repeat (cards, entries), put the movie id in `data-movie-id` instead, and find the element from there.
- **Buttons** that are not in a form use `type="button"`.
- **Images** have an `alt` with the movie title.
- **Animations** go inside `motion-safe:`.
- **Mobile (390 px):**
  - cards are 2 per row;
  - journal entries stack the poster above the text;
  - the navbar must not wrap.
