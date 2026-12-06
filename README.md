# No-Sew Hot Glue Christmas Stocking Studio

Interactive step-by-step web application for crafting no-sew hot-glued Christmas stockings from fabric, including:
- **Step-by-Step Interactive Workbench (7 steps)** with fabric compatibility testing, live dimensions, interactive perimeter gluing, curve notching & inside-out flip preview, cardboard guard & cuff assembly, and decoration toggles
- **Batch Fabric Planner** with yardage calculator, glue-stick estimator, cut list, and fabric-saving nested cutting layout
- **Hot Glue Rescue Guide** with interactive troubleshooting and no-burn safety tips

## Deploy to GitHub + Vercel (Zero-404 Checklist)

1. **Upload the files to the root of your GitHub repository:**
   - Upload `index.html`, `vercel.json`, and `README.md` directly into the **root** of your GitHub repo (not nested inside an extra subfolder).
   - If you previously uploaded `christmas_stocking_studio.html`, you can delete that old file from GitHub so there is no confusion.
2. **Check Vercel Project Settings:**
   - **Framework Preset:** `Other`
   - **Root Directory:** `./` (or if you keep the files inside the `christmas-stocking-studio` subfolder, set Root Directory to `christmas-stocking-studio`)
   - **Build Command:** leave blank / default (no build step needed)
   - **Output Directory:** leave blank / default (serves from root)
3. **Redeploy:**
   - Push/commit to GitHub (or click **Redeploy** in Vercel). Your root URL will load immediately with no 404.
