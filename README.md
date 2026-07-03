# ofermend.github.io

Personal bio / links page, served at https://ofermend.github.io.

A single static `index.html` — inline CSS, no build step, no external requests.
`avatar.jpg` is the profile image; `qr.png` is a QR code pointing at the site.

## Editing

- Change a link or text: edit `index.html`.
- Swap the avatar: replace `avatar.jpg` (square image works best).
- Regenerate the QR (needs `pip install segno`):

  ```
  python3 -c "import segno; segno.make('https://ofermend.github.io', error='m').save('qr.png', scale=12, border=3, dark='#111111', light='#ffffff')"
  ```

Pushing to the default branch publishes the site via GitHub Pages.
