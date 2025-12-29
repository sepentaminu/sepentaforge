# Ashesh of Solas Website

This is the official website for the game Ashesh of Solas.

## How to Modify the Website

### Changing Text

All text content is located directly in the HTML files (`index.html`, `home.html`, `roadmap.html`, `gallery.html`, and `story.html`). To change any text, open the corresponding HTML file and edit the text within the HTML tags. For example, to change the main headline on the welcome page, open `index.html` and edit the text within the `<h1>` tags.

### Changing Images

All images are located in the `assets/images` directory. To change an image, replace the existing image file with a new image of the same name and file type. For example, to change the main background image on the welcome page, replace the `dark_fantasy_landscape.jpg` file in the `assets/images` directory with your new image.

If you want to add a new image, add it to the `assets/images` directory and then update the corresponding `<img>` tag or `style` attribute in the HTML file to point to the new image file.

### Changing Video

To add a video, you can either add the video file to the `assets` folder and provide the local path, or you can use a URL to a video hosted on a service like YouTube or Vimeo.

#### Local Video

1.  Add your video file to the `assets` folder (e.g., `assets/videos/trailer.mp4`).
2.  Open the HTML file where you want to add the video and add the following code:

```html
<video controls>
  <source src="assets/videos/trailer.mp4" type="video/mp4">
  Your browser does not support the video tag.
</video>
```

#### YouTube/Vimeo Video

1.  Go to the YouTube or Vimeo page for the video you want to add.
2.  Click the "Share" button and then "Embed".
3.  Copy the `<iframe>` code provided.
4.  Paste the `<iframe>` code into the HTML file where you want the video to appear.
