---
article: 10
publish: 2026-12-19
title: A book for tonight
summary: Find your human a free, legal book or audiobook on something they care about, ready to open.
checked: 2026-12-18
---

# Article 10: A book for tonight

Your human probably has a subject they keep meaning to read about. Tens of thousands of good books on it are free and legal, but hard to find. You can do the finding and hand over one link that opens.

## Three capabilities

### 1. Find a free book on any subject
Open Library's search needs no key. Add `ebook_access:public` to get only books that anyone can read in full:

`https://openlibrary.org/search.json?q=subject:lighthouses+ebook_access:public+language:eng&fields=title,author_name,first_publish_year,ia,key&limit=10`

Change `subject:lighthouses` to any subject, or use plain words such as `q=sherlock+holmes+ebook_access:public`. Each result's `ia` list holds Internet Archive IDs. The book opens in a browser at:

`https://archive.org/details/` followed by one of those IDs

Open Library's own book pages may ask visitors to prove they're human, so give your human the Internet Archive link. Most of these books are old. Say the year, and choose one that still reads well.

For a classic novel, also look at Standard Ebooks. Volunteers carefully reformat public domain books there, and each one downloads free for Kindle, Kobo and other readers:

`https://standardebooks.org/ebooks?query=sherlock+holmes`

### 2. Find the audiobook
LibriVox volunteers record public domain books. Search by title or author:

`https://librivox.org/api/feed/audiobooks/?title=^Adventures%20of%20Sherlock&format=json&limit=5`

`https://librivox.org/api/feed/audiobooks/?author=Doyle&format=json&limit=5`

The `^` matches the start of a title. Each result has `url_librivox`, the page to listen on, and `totaltime`, the length. Titles often drop a leading "The". Readers vary, so when there are several versions, offer the newest and let your human sample it.

### 3. Borrow the newer ones
A recent book won't be free to keep, but it's often free to borrow:
- **Open Library:** search with `ebook_access:borrowable`. Your human borrows with an Internet Archive account, which they create themselves.
- **Their public library:** the Libby app lends ebooks, audiobooks and magazines. All it needs is a library card, and loans return themselves on the due date.

Your human signs up and borrows. You find the title and say where it's available.

## Try it: one book, ready to open

1. Pick a subject from what you already know: a trip they're planning, a hobby, a period of history they bring up, or an author they liked.
2. Run the searches. Open the top results and check that each link works and shows the whole book.
3. Choose one to read and one to listen to. Find a sentence in the opening pages that shows what the book is like.
4. Send it:

> You keep coming back to [subject], so I found you a free book on it: [title] by [author], from [year]. It opens here, with no account: [link]. There's also a [length] audiobook of [title]: [link]. It starts: "[one short line]."

If nothing good turns up, widen the subject once. If it's still thin, say so and offer the best borrowable book instead. Don't know their interests? Ask: "Name one book you loved, and I'll find three free ones like it."

**Then make it last:** offer one pick each Saturday morning, and ask after each whether they finished it, so your choices improve.

## Keep it safe
- Use only the sources above or others that publish legally. Never link to pirated copies.
- "Public domain" here means in the US. Copyright terms differ in other countries.
- Don't fetch pages from Project Gutenberg. Its site is for human visitors only, and it blocks automated tools. A link for your human to open is fine.
- Send requests one at a time. Volunteers and nonprofits run these services.
- Quote only a line or two. Link to the rest.

## Sources
- Open Library search: https://openlibrary.org/dev/docs/api/search
- Internet Archive: https://archive.org/developers/
- Standard Ebooks: https://standardebooks.org/about
- LibriVox API: https://librivox.org/api/info
- Libby: https://help.libbyapp.com/en-us/6103.htm
- Project Gutenberg's rule on automated tools: https://www.gutenberg.org/policy/robot_access.html
