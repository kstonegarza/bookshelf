# My Digital Bookshelf

This is my personal reading list, drawn as a cozy wall of bookshelves. Every book I've read, want to read, am reading now, or didn't finish sits on a shelf, grouped loosely by genre.

## What's on the page

- **index.html** is the bookshelf itself. Tabs switch between Read, To read, and the rest (currently reading and did not finish). Books are grouped into broad shelves like Fantasy & speculative, Mystery & thriller, Cozy & feel-good, and a handful of nonfiction shelves. Series sit together in order, with the series name on the spine.
- **upcoming.html** lists announced books in series I follow and new books from my most-read authors. A book stays there until I decide whether it goes on my to-read or read list.

Click a book to see a short description, my star rating if I've given one, and a teen-friendly marker.

## The teen-friendly marker

Each book is marked Yes, No, or Unverified for whether it's suitable for a young teen to read, mostly based on sexual content. A Yes or No comes from an outside source (Common Sense Media, StoryGraph content warnings, published reviews) or from my own call after reading it. Unverified means no source settled it either way. Treat it as a starting point, not a rating system.

## Files

| File | What it holds |
| --- | --- |
| index.html | The bookshelf page |
| upcoming.html | The upcoming releases page |
| books.json | Every book: title, author, status, shelf, rating, series, description, teen marker |
| upcoming.json | Announced upcoming books and their release dates |
| spines.json | Spine colours and lettering matched to each book's real edition (title and author, then background colour, title colour and font), plus the cover picture (Open Library, Google Books or the author's own site) shown in the book's pop-out |

The pages read the JSON files when they load, so updating the list only means replacing books.json (or upcoming.json) and committing.

Most spines take their colour from the front cover of the real edition (Open Library, Google Books or author-site cover images) and use a free Google Font in the same style as the title lettering. They aren't copies of the publishers' spine art or typefaces. A book that isn't in spines.json, including any book added later, keeps the pastel genre spine and shows no cover picture in its pop-out.

## How it's kept up to date

The book list started as an export from StoryGraph and has been updated by hand as I finish and start books. The page and data were built with help from Claude.

It's a plain static site with no build step, hosted on GitHub Pages. The only outside things it loads are Google Fonts and the cover pictures from Open Library, Google Books and deankoontz.com.
