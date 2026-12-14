# Dr. Meisam Mohebbi — GitHub Pages CV

A responsive multilingual professional profile in Persian, English, Russian, and Simplified Chinese.

## Files
- `index.html` — website homepage.
- `robots.txt` — crawler access rules and sitemap location.
- `sitemap.xml` — sitemap for Google and other search engines.

## Publish
1. Upload all three files to the repository root: `mohebbi1982/mohebbi1982.github.io`.
2. Replace the existing `index.html`, and add/replace `robots.txt` and `sitemap.xml`.
3. Commit the changes to the publishing branch (`main`).
4. Check `https://mohebbi1982.github.io/`, `https://mohebbi1982.github.io/robots.txt`, and `https://mohebbi1982.github.io/sitemap.xml`.
5. In Google Search Console, submit `https://mohebbi1982.github.io/sitemap.xml`, then inspect the homepage and request indexing once if needed.

## Profile photo
The page currently references the previously supplied external image URL. If that host blocks or fails to serve the image, the page displays a designed `MM` fallback. For a reliable permanent photo, upload the original portrait into the repository as `assets/profile.jpg` and update the image `src` in `index.html` to `assets/profile.jpg`.

## Search indexing
The page includes a canonical URL, index/follow directives, descriptive metadata, Open Graph basics, and Schema.org ProfilePage/Person structured data. Indexing and ranking are controlled by search engines and cannot be guaranteed.
