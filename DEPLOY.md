# Deploy Notes

Before pushing this site to GitHub/Vercel, copy these files into `assets/`:

- `C:\Users\shear_000\Downloads\mood_board_tag_i_want_202605030014.jpeg`
- `C:\Users\shear_000\Downloads\make_objest_move_202605030209.mp4`
- `C:\Users\shear_000\Downloads\take_out_the__&__and_202605030321.jpeg`

Then update the local `file:///C:/Users/shear_000/Downloads/...` references in `index.html` and `styles.css` to relative paths:

- `./assets/mood_board_tag_i_want_202605030014.jpeg`
- `./assets/make_objest_move_202605030209.mp4`
- `./assets/take_out_the__and__and_202605030321.jpeg`

After that:

```powershell
git init
git add .
git commit -m "Build Denim Barber Shop landing page"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPO-NAME.git
git push -u origin main
```

Import the GitHub repository in Vercel as a static site.
