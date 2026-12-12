# Time Blocks Planner
===================
One static file: index.html. No build step, no server, no accounts.

Deploy (pick one)
- Cloudflare Pages: Workers & Pages > Create > Pages > Upload assets, drop this folder.
- Netlify: drag this folder onto app.netlify.com/drop.
- GitHub Pages: put index.html in a repo and turn on Pages.

Where your data lives
Your blocks and hidden hours are saved in your browser's local storage on each
device. They are NOT inside index.html, so a public URL does not expose them.
- Each phone or browser keeps its own separate planner.
- Clearing site data or using private browsing erases it.
- On iPhone, tap Share > Add to Home Screen so Safari keeps the data.
