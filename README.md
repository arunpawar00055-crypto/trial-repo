# Bio with Saloni – cloud reel renders

Every reel lives in `projects/<name>/` (index.html + assets). Running the **Render reel** workflow
(Actions tab, or `gh workflow run render.yml -f project=<name>`) renders it with HyperFrames on
GitHub's servers, so the PC can stay off. The finished `final.mp4`, `cover.jpg` and a check strip
`sheet.jpg` land in the `renders` branch, and are uploaded to Supabase when signed upload URLs are given.
