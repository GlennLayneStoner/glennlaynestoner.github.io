# Publishing The Quantum Cowboy Chronicles

This is a static, free-to-read publication hosted on GlennStoner.com. Glenn can request "Publish this version to Chronicles, please." Only publish the version he has approved. Preserve his title, wording, formatting, attribution, source links and images. Do not publish drafts, silently alter claims or invent missing facts.

## New article checklist

1. Read the latest versions of the archive, feed and sitemap from GitHub `main`. Choose a unique, permanent lower-case hyphenated slug. Confirm any missing image rights or essential information; use author-supplied images where available.
2. Create `chronicles/<slug>/index.html` with complete static HTML, not JavaScript-rendered prose. Use `/chronicles/styles.css`, `.wrap`, `.site-nav`, `.article-wrap`, `.article-header`, `.dek`, `.post-meta`, and `.article-body`. Use one h1 and semantic article, header, main, time, paragraphs, headings, figures and captions. Include all text and credits. Add MathJax only when needed; ensure equations are readable.
3. Include page-specific title, description, absolute canonical URL, Open Graph article title/description/type/url/image (when an appropriate image exists), author and publication date; Twitter card; RSS discovery; and JSON-LD BlogPosting with matching headline, canonical URL, author, datePublished, description and image if present. Use the approved publication date, not an invented original date. Link back to Chronicles and the homepage. Use the same Statcounter code as the archive.
4. Add a list entry between the archive markers, newest first: a li.post-card with a time datetime, h3 linked to the article, category if appropriate, and a short accurate excerpt. Add has-image and an accessible image if approved. Remove the initial empty state once the first article is published.
5. Add a corresponding RSS item between the feed markers, newest first, including title, link, guid (the permanent URL), pubDate (RFC 822 format), and description. Escape XML characters. Add the URL to the root sitemap.xml.
6. Verify the published article, archive, feed and sitemap after GitHub Pages deployment. Check links, title, author, metadata, image and exact approved body. Keep unrelated pages and existing analytics intact.
7. Return the article's direct URL to Glenn. He can import that URL on Medium using its Import a story button, which should set the canonical URL. Do not publish to Medium unless he separately asks.

For older articles already on Medium, preserve their original publication date only if verified and agreed. No content should be copied or migrated until Glenn provides or approves the exact article.

## Article layout

Use the HTML archive head as a starting point: replace archive-specific metadata with the article-specific values. The article body layout should follow:

```html
<div class="wrap">
  <nav class="site-nav" aria-label="Main navigation">
    <a href="/">Home</a><a href="/chronicles/">Chronicles</a>
    <a href="/vegas-interpretation/">Vegas Interpretation</a>
    <a href="/qri/">QRI &amp; QUARI</a>
  </nav>
  <main class="article-wrap">
    <article>
      <header class="article-header">
        <h1>Article title</h1>
        <p class="dek">Optional subtitle</p>
        <p class="post-meta">By <a href="/">Glenn Layne Stoner</a> ·
          <time datetime="YYYY-MM-DD">Publication date</time></p>
      </header>
      <div class="article-body">
        <!-- Exact approved article content. -->
      </div>
    </article>
    <p><a href="/chronicles/">All Chronicles</a></p>
  </main>
  <footer>© Glenn Layne Stoner. All rights reserved.</footer>
</div>
```
