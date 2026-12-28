Henryk Turski research website

Open index.html to preview. For publishing, upload all files to the root of a GitHub Pages repository.

PROJECT MANAGEMENT
Edit projects.json (on GitHub click the file, pencil icon, Commit changes).
- order: smaller numbers appear first within each category
- status: ongoing or completed (exact spelling)
- featured: true to show on Home; at most 4 are displayed
- slug: short URL name; each project needs a matching slug.html page
- start_year: optional, use null if unknown
To add a project, copy one JSON object, give it a unique slug, and copy an existing project HTML page under that slug. Keep valid JSON syntax.
The project cards load from projects.json on the published website. A built-in fallback keeps the initial cards visible when opening index.html directly from disk; edits to projects.json are best previewed via GitHub Pages or a local web server.

PHOTO
Replace the portrait placeholder in index.html with an img tag pointing to your own photograph.

PUBLICATIONS
ORCID synchronization is not connected yet.
