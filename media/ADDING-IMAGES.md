# Adding an image

1. Upload the image to the media folder. Use a descriptive filename.
2. Open media/index.html and copy the card below immediately before the ADD NEW IMAGE CARDS HERE comment (or before any existing card to change the order).
3. Replace the filename, destination, alt text, title and caption. Use the actual image dimensions. Remove or add secondary links as needed.
4. Commit the image and HTML together. The grid adjusts automatically. The sitemap does not need changing for additional cards on this page.

```html
<article>
  <a href="DESTINATION_URL">
    <img src="IMAGE_FILENAME.webp" width="1200" height="800" alt="Describe the image" loading="lazy">
  </a>
  <div class="copy">
    <h2>Image title</h2>
    <p>Short caption.</p>
    <nav>
      <a href="DESTINATION_URL">Read more</a>
      <a href="RELATED_URL">Related research</a>
    </nav>
  </div>
</article>
```

Existing portrait references the site's existing /images/glenn-layne-stoner.jpg; verify this path after deployment. Verify the Facebook group link before publishing.
