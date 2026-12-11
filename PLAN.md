# Plan

## What we are building

We are building a movie diary for film fans who want to keep a personal list of the movies they like.

We will complete a two-page site: a homepage that loads popular movies from TMDB and searches the whole TMDB catalogue in a pop-up, a favourite button on every movie, and a journal page that lists the saved movies with a personal note on each and a way to remove them.

We leave out user accounts, extra pages and any feature beyond FR001–FR017.

## Team

- Adrian - adrianojedaf@hotmail.com
- Daniel - daniel.rohrlack@gmx.de
- Sebastian - <Sebastian's git email>

## Tasks

### Setup and layout

- [ ] Style the UI of both pages with Tailwind CSS utilities via the CDN script, homepage and journal HTML after the design (FR006) - Adrian
- [x] Set up the two pages: index.html with main.js, journal.html with journal.js (FR007) - Daniel
- [ ] Navbar on both pages, switching between the homepage and the journal (FR008) - Adrian

### Homepage (`main.js`)

- [ ] Fetch popular movies and render them on the homepage on load (FR009) - Daniel
- [ ] Search input; show the results or a message in a dialog modal (FR010) - <Name>
- [ ] Movie card: image, title and info of each movie (FR011) - <Name>
- [ ] "Add to favourites" button that stores the movie as an object in an array in localStorage (FR012) - <Name>
- [ ] Empty and error states: say so when the movies cannot load or a search finds nothing (FR013) - <Name>
- [ ] Favourite button shows if the movie is already in the journal, and flips on click (FR014) - <Name>

### Journal (`journal.js`)

- [ ] Journal page lists the favourite movies from localStorage, with image, title and info (FR015) - <Name>
- [ ] Personal text notes on each saved movie, stored in localStorage (FR016) - <Name>
- [ ] Remove a saved movie from localStorage and update the view without a full reload (FR017) - <Name>

## Favourite in localStorage

- Key: `"favourites"`, an array of objects.
- Fields of each object: `id`, `title`, `poster_path`, `release_date`, `vote_average`, `overview`, `note`.
- "The same movie" means the same TMDB `id`: the favourite button, the journal and remove all look a movie up by its id.
