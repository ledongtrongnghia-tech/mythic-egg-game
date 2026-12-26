# Mythic Egg: putting it online (HTTPS)

Keep `index.html` and the `assets` folder together.

## Vercel (quickest)
1. On a computer, unzip the package.
2. Create a project at vercel.com and upload the folder. Or, with Node.js installed, run `npx vercel --prod` inside the folder.
3. Open the `https://...vercel.app` link in Safari on the iPhone.

## GitHub Pages
1. Create a repository on github.com (public on a free account).
2. "Add file" > "Upload files", then drag in `index.html` and the `assets` folder. Commit.
3. Settings > Pages > Source: "Deploy from a branch", branch `main`, folder `/ (root)`. Save.
4. After a minute or two, open `https://<username>.github.io/<repository>/`.

## On the iPhone
- Share > Add to Home Screen gives a full-screen icon.
- Sound starts after your first tap. Check the silent switch and the volume if you hear nothing.
- Progress is saved per web address. It does not carry over from a file opened locally.

## Your own voice files (optional)
Put files in `assets/voice/`, then list them in `index.html`:
`const VOICE_ASSETS = {'Zeus':'assets/voice/zeus.mp3'};`
Sound effects work the same way with `SOUNDS` and `assets/sfx/`.
Custom sprites: `CUSTOM.Zeus = 'assets/zeus.png';` (transparent PNG).
