# Qatra

**Live:** https://qatra-perfume-vert.vercel.app

![A glass perfume bottle on a dune at sunrise](img/cover.jpg)

A concept shop for a made-up perfume house in Doha, Qatar. *Qatra* (قطرة) is Arabic for a drop. One bottle stands still while the country changes around it: sunrise on the dunes, the inland sea, the spice lanes, a majlis at night and the first rain.

## What is in it

- One continuous 3D scene in three.js with no models or image textures. The dunes, sea, camp, rug, camels and rain are all built in code.
- Perfume that sways and settles inside the bottle when you scroll or turn it.
- Real refraction: the bottle bends a live picture of its surroundings, and sunlight through the perfume lands on the sand in its own colour.
- A bottle builder. Pick the perfume, glass and stopper, then type a name in English or Arabic and see it cut into the glass.
- A menu made from an Al Sadu ribbon that hangs lower the further you read.
- An occasion picker, an ingredients table with filters, a measured drawing of the bottle and a working bag. Nothing is charged or sent.
- Picture quality that adjusts itself to the visitor's graphics chip. Add `?q=0` for the best quality or `?q=7` for the lightest.
- Keyboard support, reduced-motion support and layouts from phone to wide desktop.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | Page content and styles |
| `app.js` | Ribbon, menu, perfumes, builder and bag |
| `scene.js` | The 3D scene |
| `img/` | Stills rendered from the scene |

It is a static site with no build step. Serve the folder with any web server.

Designed and built by [Muhammad Aawaiz Ijaz](https://portfolio1-hazel-seven.vercel.app).
