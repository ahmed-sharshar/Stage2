# BLOCKMIND Stage 2: second annotator

19 walks (12 photographs each) from 18 buildings, chosen so that every kind of scene is
covered: outdoor and semi-outdoor exteriors; enclosed porches, open terraces and roofed spaces with open sides; roofs,
slats and open sky; clear, frosted and solid doors that are open, ajar or closed; glass, wood, metal and mirror doors;
single, double and wide glass doors; and blocked doorways.

The site, the questions and the red points are exactly those of the main Stage 2 site; only the list of walks is
shorter. Start with your annotator ID, keep the scope at **Level 2 — required scene facts**, and work through the walks
in order with **Next scene**. Read `ANNOTATION_GUIDE.md` before the first walk.

**Time.** The first annotator needed about 4.6 hours for these walks (about
2.9 hours for the first 10). If time is short, do the walks in order and
stop after walk 10: by then every kind of scene has been covered once.

**Saving.** Work is saved in this browser (same browser, same annotator ID). Press **Save draft** at the end of every
sitting and send the JSON file; when every walk is finished, use the final export.

## Run or host

```bash
cd annotation-site-stage2-second
python3 -m http.server 8081      # then open http://localhost:8081
```

It is a static site (GitHub Pages works). Do not open `index.html` directly from disk.

Dataset build `086c77833a83310f…` (unchanged); task package `l2tasks-7ef6ec0d063e0686…` (the selected walks of
the main package `l2tasks-9e0423d988495363…`, entries unchanged).
