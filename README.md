# Sign Maker

A single-page tool for making consistent, printable A4 landscape signs: headings, direction arrows, big numbers, price lists, instructions and notices.

- Type is sized automatically from a fixed scale, so signs stay consistent.
- Optional large, faint background icons from the free [HugeIcons](https://hugeicons.com) set.
- Price lists can show an "accepted payments" row (payment marks from [Font Awesome Free](https://fontawesome.com/license/free), CC BY 4.0).
- Save signs in your browser (localStorage) and print one or all of them.
- Export a sign (or all saved signs) to a `.json` file and import it in another browser.

## Making a PDF

Click **Print / save PDF**, choose **Save as PDF**, set margins to **None** and scale to 100%.

## Hosting

It's one static `index.html` with no build step, served by GitHub Pages from the `main` branch.
