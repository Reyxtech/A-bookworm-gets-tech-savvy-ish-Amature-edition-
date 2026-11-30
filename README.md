# A Bookworm Gets Tech-Savvy-ish (Amateur Edition)

I like reading. I've been reading since the day I realised it was an option. I didn't even know the alphabet very well, but I'd still read shop signs and repeat them out loud during car rides.

So, now, at 24, it's no surprise that I have a 763-book TBR (To Be Read) list that I need to get through.

But Goodreads is built like it's still 2016 (because it is), so I need a better solution to help me navigate my ever-growing list.

## The Problem?

I have a Goodreads TBR (To Be Read) list of over 700 books. The problem? I keep adding books, but rarely remember what is actually on the list.

I want to browse my TBR without having to remember a book's title or author first. Goodreads doesn't quite offer the discovery experience I'm looking for, and its UI/UX feels rather outdated.

So, I decided to build my own solution.

## What I Want to Build?

A personal book database that lets me explore, filter, and discover books from my ever-growing TBR.

### Core Features:

- **Filter by page count:** Find books based on their length.
- **Filter by rating:** Discover books based on their Goodreads ratings.
- **Reading status:** Mark books as read without deleting them from the database. Read books should be hidden from the default TBR view but remain accessible through a separate filter.

### Nice to Have!!

- **Book covers:** Make browsing more visual.
- **Physical copy tag:** Identify books I already own.
- **Random book recommender:** Pick a random book from my TBR when I can't decide what to read.

## Goodreads Integration??

A direct, live connection to Goodreads would be ideal, but its API is no longer available for new public integrations.

For now, the plan is to use Goodreads CSV exports to import and update my collection without creating duplicate records or losing my reading progress.

## Tech Stack

- PostgreSQL – Database management
- DBeaver – Database interface and SQL development
- Python – Data processing and CSV imports
- Streamlit – User interface

## Project Status

Currently in development.
