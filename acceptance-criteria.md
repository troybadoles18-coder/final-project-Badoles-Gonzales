# Acceptance Criteria

Project: AniScope - Anime Discovery

### Feature: Browse anime by genre
US1: As an anime fan, I want to browse anime grouped by genre so that I can discover new shows easily.
- AC1.1: Given I open the AniScope page, when the anime finish loading, then I see sections for Action, Adventure, Comedy, Fantasy and Romance, and each anime card shows its cover image, title, rating, type and year.
- AC1.2: Given the page is still loading, when I look at the Explore section, then I see the message "Loading anime and covers..." until the results appear.
- AC1.3: Given the anime database cannot be reached (for example, no internet), when a genre fails to load, then I see "Unable to load this genre. Please try again." in that genre's section instead of a blank page.

### Feature: Search anime
US2: As an anime fan, I want to search by title so that I can quickly find a specific anime.
- AC2.1: Given the anime are loaded, when I type part of a title in the search box (for example "naruto"), then only the cards whose titles contain that text stay visible, regardless of uppercase or lowercase.
- AC2.2: Given I typed a title in the search box, when I clear the box, then all anime cards are shown again.
- AC2.3: Given I type text that matches no anime, when the search runs, then no cards are shown and no error appears.

### Feature: View anime details
US3: As an anime fan, I want to see more information about an anime so that I can decide whether to watch it.
- AC3.1: Given I see an anime card, when I click "View Details", then a popup opens showing the cover, title, genre, type, year, rating and a synopsis.
- AC3.2: Given the anime has no description in the database, when I open its details, then the synopsis shows "No description available."
- AC3.3: Given the details popup is open, when I click the close (✕) button or click outside the popup, then the popup closes and I return to the page.

### Feature: Manage watchlist
US4: As an anime fan, I want to save anime to a watchlist so that I can find them again later.
- AC4.1: Given an anime is not in my watchlist, when I click "Add to Watchlist" (on the card or in the details popup), then it appears in the My Watchlist section and the button changes to "Remove from Watchlist".
- AC4.2: Given an anime is in my watchlist, when I click "Remove" or "Remove from Watchlist", then it disappears from My Watchlist and the button changes back to "Add to Watchlist".
- AC4.3: Given I added anime to my watchlist, when I refresh or reopen the page in the same browser, then my watchlist is still there.
- AC4.4: Given I have not saved any anime, when I open the My Watchlist section, then I see "Your watchlist is empty."