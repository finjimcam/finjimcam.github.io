# Blog

Plain HTML pages sharing `blog.css`. Each post is a folder with an `index.html`.

## Add a post
1. Make a new branch, copy the latest post's folder and rename it.
2. Change the text. For charts, set `--v` on each bar to its value, and update the number beside it and the table.
3. Add a card for it at the top of the list in `blog/index.html`.

## Before a post goes live
Merging to `main` publishes it. First:
- write every `todo` box, and delete the boxes and the `draft` box
- delete the `noindex` line in the post's head
- change "Draft" to the date on its card in `blog/index.html`
- open each source and check the numbers
