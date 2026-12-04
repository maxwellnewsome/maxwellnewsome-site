# maxwellnewsome-site

My firmware portfolio: **<https://maxwellnewsome-site.vercel.app/>**

It's a single static page, `index.html`, with inline CSS and vanilla JS. There is no framework
and no build step. Vercel deploys it straight from `main`.

## How it's built

- **Project data lives in one array.** Each project in the `P` array in the `<script>` block
  has a title, dates, filter tags, headline numbers, write-up sections and photos. The page
  renders the project tiles and detail sheets from that array.
- **Filters.** The project list can be filtered to Drivers & bare metal, RTOS & concurrency,
  Hardware, or Work & teams.
- **Detail sheets.** Clicking a tile opens a native `<dialog>` with stats, the write-up,
  captioned photos, and previous/next links. Each project has a deep link
  (`/#can-fd`, `/#arcade`, …).
- **Accessibility.** Focus goes back to the tile when the sheet closes. Images have alt text,
  and the dialog has a label.
- **Fonts.** Newsreader and Figtree, from Google Fonts.

## Add a project

1. Put its images in `img/<project-id>/`.
2. Add an object to the `P` array in `index.html`:

   ```js
   { id:'my-proj', f:['drivers'], who:'Personal', when:'Jan 2027',
     title:'Project title',
     blurb:'One line for the tile.',
     nums:[['2x','headline stat']],                 // optional, shown on the tile
     body:[['Overview','Paragraph…', [['img/my-proj/a.png','alt text','caption']]]],
     tags:['C','STM32'] }
   ```

   Filter keys: `drivers`, `rtos`, `hardware`, `work`.

## Run locally

```sh
python -m http.server 8000     # then open http://localhost:8000
```
