Place image files here for the blog pages.

Notes:
- The blog pages reference images using relative paths like `../../images/ai.jpg` or absolute `/images/ai.jpg` depending on how you serve the site.
- If you serve the `web/html` folder directly (for example with `python -m http.server 8000 --directory .\web\html`), copy the images from `..\images` into this folder so paths like `/images/ai.jpg` will work.

PowerShell command to copy existing images into this folder (run from workspace root):

```powershell
# copy images from web/images to web/html/images
Copy-Item -Path .\web\images\* -Destination .\web\html\images -Force
```

If you'd like, I can also copy those files for you now. Reply `copy` and I'll do it.