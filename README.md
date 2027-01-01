# Video Card Studio

**Make video-player-style graphics without opening Photoshop, installing 47 dependencies, or questioning your career choices.**

Video Card Studio is a lightweight, browser-based editor for creating customizable video-player-style cards from static images. Design social media graphics, mockups and visual assets with a live preview, then export them as PNGs.

## Features

- **Image framing:** Upload or drag and drop an image, crop, fit, stretch, zoom and reposition it directly in the preview.
- **Playback mockups:** Customize playback progress, buffering, timestamps and player icons.
- **Typography:** Edit titles, metadata, font, alignment and text sizes.
- **Engagement:** Customize likes, comments, shares and bookmarks.
- **Appearance:** Adjust colors, spacing, corner radius, card width and placement.
- **Canvas presets:** 9:16, 4:5, 1:1, 16:9 and custom dimensions from 240 to 4096 pixels per side.
- **PNG export:** Export the card with configurable padding and optional transparency.
- **Editable projects:** Save and reopen JSON project files containing settings and the uploaded image.
- **Local processing:** No backend, accounts, external libraries or image uploads to a server in the supplied implementation.

## Getting started

1. Download the HTML file from this repository.
2. Open it in a modern browser.
3. Upload an image and customize your card.
4. Click **Save PNG** to export, or **Save project** to continue editing later.

That's it. No `npm install`. No `.env`. No Docker container. Society can heal.

## Tech stack

| Technology | Purpose |
| --- | --- |
| HTML5 | Application structure |
| CSS | Editor layout and styling |
| Vanilla JavaScript | Editor state, controls and project management |
| Canvas 2D API | Live rendering and PNG export |
| FileReader and Blob APIs | Local image loading and file downloads |

## Things to know

- This is a static image editor, not a video editor or functional media player.
- Playback controls and engagement metrics are decorative and manually configurable.
- Canvas presets determine the preview dimensions; exported PNGs are cropped to the card bounds plus the selected padding, so final dimensions may differ from the preset.
- Project JSON files embed the uploaded image. Keep that in mind before sharing them.
- Save your project before closing or resetting the editor.

## Contributing

Issues, suggestions and pull requests are welcome. Keep it lightweight, dependency-free and easy to use.

## License

Released under the [MIT License](LICENSE), accompanied by a completely unnecessary declaration of developer self-preservation.

Made with HTML, JavaScript and a suspicious amount of confidence.
