# v24 - GitHub publishing
1. Upload everything in this folder to the root of your GitHub repository (admin.html is now inside the folder, next to index.html).
2. Open <your site>/admin.html (or <your site>/#admin, which now redirects there).
3. Login with the email login, or open "Login with a GitHub token".
4. Admin > GitHub Publish: owner, repository, branch, token. Test connection, then "Publish everything now".
Every later Save publishes to the repository folder data/. Supabase stays as backup/fallback.
Use a fine-grained token: only this repository, Contents = Read and write, with an expiry date.
