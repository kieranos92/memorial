# Jeremiah O'Shaughnessy Memorial — how to add your content

This is a small static website (plain HTML/CSS/JS). No build step, no server
needed — just open `index.html` in a browser, or upload the whole folder to any
web host.

## Files
- `index.html` — memorial home page (portrait + biography)
- `diary.html`  — page-by-page diary viewer
- `ypres.html`  — your family's visit to the Menin Gate
- `style.css`   — the WW1 sepia styling (shared by all pages)
- `images/`     — put portrait + Ypres photos here
- `diary/`      — put the diary photocopy scans here

## 1. Add the portrait & photographs
Drop your scans into `images/`. Then in `index.html` and `ypres.html` find the
commented `<figure class="photo">` example and swap it in for the placeholder.
Name them anything; just match the `src="images/..."` path.

## 2. Add the diary (the main one)
Open `diary.html` and edit ONLY the `PAGES` list near the bottom. One block per
page, in order:

```js
{
  img: "diary/page-01.jpg",     // the photocopy; "" shows a placeholder
  date: "1 January 1915",
  transcription: "What he wrote, line\nby line.",   // \n = new line
  editorial: "Optional note from you."
}
```

Add as many blocks as you have pages. The Previous/Next buttons, page counter,
and arrow-key navigation all update automatically.

## 3. Fill in the words
Replace the *[bracketed italic]* prompts on each page with your own family text.

## A note on the date
The Commonwealth War Graves Commission records his death as **7 February 1915**,
so 7 February 2026 is the **111th** anniversary. I've worded the home page as
"the anniversary of his death" — adjust if you intended a different milestone.
