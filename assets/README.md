# Media replacement guide

Keep these filenames unchanged so the links in the repository README continue to work:

| File | Replace with | Recommended export |
|---|---|---|
| `preview.png` | Hero screenshot of the fully assembled coin | 1600×900 or larger, PNG, under 5 MB |
| `demo.gif` | 8–15 second build → rotate → zoom sequence | 1200 px wide, 15–24 fps, optimized, under 10 MB |
| `developer.png` | K.RANAA profile portrait or brand avatar | Square 800×800 PNG; keep the subject centered |

Drop the final files directly in this `assets/` directory and overwrite the placeholders. Commit the replacements with:

```powershell
git add assets/preview.png assets/demo.gif assets/developer.png
git commit -m "docs: add final project media"
git push
```

