# Parab Plot 3D Site Planner

A single-page 3D planner for a small land plot. Open `index.html` in a browser (it needs the `lib` folder next to it). No build step, no server code.

## Files
- `index.html`: the whole app (page, styles and script).
- `lib/three.min.js`, `lib/OrbitControls.js`, `lib/GLTFLoader.js`: three.js version r128 (3D engine, camera controls, .glb model loader).

## How it works (overview)
1. **One project object.** Everything you create lives in a plain JavaScript object called `proj`: the plot corners (`boundary`), a list of `objects` (houses, pools, trees, roads, props, spot levels and so on), brush strokes, and display settings. Saving, copying and loading just turn this object into text (JSON).
2. **Coordinates.** All positions are in metres from the plot centre: `e` is east, `n` is north. Lon/lat values you paste are converted with a simple flat-earth formula (fine for a plot this small).
3. **Terrain.** A grid of heights (0.5 m cells). Heights come from a base slope plus your spot levels (inverse-distance weighting), plus brush strokes, plus a cut for any pool. The grid becomes a mesh, and `H(e, n)` reads the height at any point. Everything else sits on terrain by calling `H`.
4. **Ground picture.** A 2048 pixel canvas is drawn from the satellite screenshot, then gardens, pool decks, parking, roads and paths painted on top. That canvas is the terrain's texture. So flat things are just paint, and 3D things (houses, trees, fences, props) are real meshes.
5. **Objects to meshes.** Each object type has a builder function (`buildHouse`, `buildTree`, `buildFence`, `buildProp`...). Changing a field in the side panel rebuilds only that object.
6. **Picking and dragging.** Clicks are tested against the 3D meshes first, then against the 2D shapes painted on the ground. A ray is marched along the height grid to find the ground point under your finger or mouse.
7. **Side panel.** Forms are generated from a table called `SCHEMA` (field name, label, kind). Add a row there and a new field appears.

## Add your own prop (for example a cow, a tent, a solar panel)
Find `PROP_KINDS` in `index.html` and add an entry. Units are metres, the ground is y = 0, and the object faces along the x axis.

```js
solar: { label: 'Solar panel', build: function (g, o) {
  g.add(box(2, 0.05, 1, M(o.color), 0, 1.2, 0));      // the panel
  g.add(box(0.08, 1.2, 0.08, M('#555'), 0, 0.6, 0));  // the post
}},
```
Then give it a default colour in `PROP_COLORS` (for example `solar: '#1f3a8a'`). It shows up in the "Prop to place" list automatically. Helpers you can use: `box(w, h, d, material, x, y, z)`, `cyl(radiusTop, radiusBottom, height, material, x, y, z)`, `sph(radius, material, x, y, z)`, and `M('#rrggbb')` for a coloured material.

## Add a brand new kind of object
Checklist: (1) a default in `defaults()`, (2) a builder and a line in `build3D()`, (3) a row in `SCHEMA`, (4) a button in `TOOLS` and a line in `HINTS`, (5) add the type to the placement list in `onUp()`.

## Use real 3D models
In the Objects tab, import a `.glb` file (single-file models work best). Set the height in metres, then tap the ground. Models are not stored in the project text, so import the file again after reloading. Check each model's licence before using it.

## Put it on GitHub and make it a web page
Using the GitHub website:
1. Sign in at github.com, click the **+** at the top right, then **New repository**. Give it a name such as `parab-plot-3d`. Choose Public (GitHub Pages on private repositories may need a paid plan). Click **Create repository**.
2. On the new repository page click **uploading an existing file**.
3. Unzip the download. Drag `index.html`, `README.md` and the whole `lib` folder into the browser window. Check that `lib` keeps its three files inside. Click **Commit changes**.
4. Go to **Settings**, then **Pages**. Under Build and deployment choose **Deploy from a branch**, pick the `main` branch and the `/ (root)` folder, and click **Save**.
5. Wait a minute or two. The page address is `https://YOUR-USERNAME.github.io/parab-plot-3d/`.

Using git on your computer:
```
git init
git add index.html README.md lib
git commit -m "Parab Plot 3D planner"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/parab-plot-3d.git
git push -u origin main
```

## Good to know
- Your saved layout lives in the browser you use, per web address. The copy on GitHub Pages will not see layouts saved elsewhere. Use **Project, Copy project text** to move a layout between them.
- The satellite screenshot is not saved. Upload it again after reloading.
- Elevation quality depends entirely on your spot levels. Public elevation data is too coarse for a small plot.
- Totals and drawings are for visualisation only. Check them against the sanctioned plan and local rules.
