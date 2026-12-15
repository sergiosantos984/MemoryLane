# MEMORY LANE — on GitHub

Everything lives in **one GitHub repository**: the website, the album data and the photographs.
GitHub Pages publishes it for free. There's no other service to sign up for.

The 12 best photos are already included, in three published albums:
*A Visit with Santa* (3), *Leaves & Laughter* (5) and *The Winter Garden* (4).
Downloads are high-quality 3200 px JPEGs (about 1–3 MB each), and the whole site is about 22 MB.

```
index.html        ← the whole website + admin studio
data/site.json    ← albums, photo details and settings (the studio edits this for you)
media/            ← photographs (created automatically when you upload)
.nojekyll         ← tells GitHub Pages to publish files as they are
```

**Already have the site on GitHub?** To update to the new Christmas design, replace only `index.html` in your repository (GitHub → `index.html` → ✏️ / Upload files). Your photos and albums stay as they are.

## 1. What’s on the site — a 3D Christmas film

The homepage is a **real-time 3D world** (built with Three.js / WebGL). **Scrolling plays the film.** Scrolling back up plays it backwards.

| Scroll | Scene |
|---|---|
| **01 The departure** | The North Pole at night. Elves carry presents from Santa’s Workshop to the sleigh. Santa walks over and climbs in, the reindeer start to run, and the sleigh takes off. |
| **02 The journey** | The camera follows behind and beside the sleigh over snowy hills and mountains, with snow falling, stars and a moon. Santa leans into the turns. |
| **03 The village** | The sleigh comes down over a village: houses with glowing windows and fairy lights, streetlights, a giant decorated tree, elves walking, waving and climbing a ladder. |
| **04 Gift delivery** | Santa stops above a rooftop. An elf on the roof takes the present from the sleigh and carries it to the chimney. The present starts to glow. |
| **05 The magical reveal** | The lid opens, a golden burst of sparkles comes out, and one of your photographs rises out of the present in a gold frame. The camera flies into it. |
| **06 The memories** | The photo becomes the full-screen opening of “The memories”: **every photograph, one after another**, in a clean 3-column grid (4 on large screens), then the footer. |

- A **“Skip to the photos”** button is always visible. One click goes straight to the albums.
- A thin progress bar runs along the bottom, and each scene has a short caption.
- The photo inside the present is the **featured photo** chosen in the Studio (Settings → “Use on homepage”). A portrait photo works best. The big title and the line under it come from Studio settings too.
- **All characters are original 3D models made in code**: Santa, the sleigh, five reindeer (one with a glowing red nose), elves, the workshop, houses, trees and mountains. No outside images or copyrighted characters are used. Licensed 3D models (.glb) can replace them later if you buy some.
- **The photo feed:** no albums on the public site. All photos from published albums appear in one continuous grid, newest uploads first. Inside the same upload day, they keep the album order and your photo order. The grid loads more as you scroll, so it stays fast with hundreds or thousands of photos. A **Download all** button and **My favourites** sit above it. The **Gallery** link in the menu opens the same feed on its own page.
- **Browsing photos with an elf:** open any photo full screen. When you go to the next one (arrow, key or swipe), the photo shrinks into a polaroid and an elf runs off carrying it, while a second elf brings the next photo in and it grows back to full screen. This takes under a second. If you press quickly, it switches straight away. With reduced motion turned on, it simply fades.
- Old album links (`/#/album/...`) still open, for anyone who already has one.

## External dependencies

| What | Where it loads from | Used for |
|---|---|---|
| Three.js 0.170.0 (about 170 KB gzipped) | cdn.jsdelivr.net | The 3D film (homepage only) |
| Cormorant Garamond + Inter fonts | fonts.googleapis.com | Typography |
| client-zip 2.6.0 | cdn.jsdelivr.net | ZIP downloads (loaded only when someone downloads) |
| GitHub REST API | api.github.com | Studio saving (admin only) |

## Performance & accessibility

- The world is built from shared, repeated shapes (instancing), so the whole village draws in a few batches.
- Computers get anti-aliasing and a soft glow effect (bloom). Phones get a lighter version with fewer houses, trees and snowflakes, no bloom and a lower resolution.
- **Automatic safety net:** if a device can’t keep a smooth frame rate, the film switches off the glow and then lowers the resolution by itself.
- The film stops drawing when it is off-screen or the tab is hidden.
- **Reduced motion** (system setting), or a browser without WebGL, gets a calm still version: the illustrated village, then the memories and albums. Nothing is lost.
- The gallery is never delayed: “Skip to the photos” works straight away, even while the 3D world is still loading.

---

## 2. Put the site on GitHub (≈5 min)

1. Create a GitHub account at <https://github.com> if you don't have one.
2. Click **New repository** and name it, e.g. `memory-lane`. Choose **Public**, because free GitHub Pages needs a public repository.
3. Click **uploading an existing file**. Unzip `memory-lane.zip`, then drag in **everything inside the `memory-lane` folder** (`index.html`, `data`, `media` and `.nojekyll`) and click **Commit changes**. The upload is about 22 MB.
   - `.nojekyll` is a hidden file on Mac. Press `Cmd + Shift + .` in Finder to see it. If it's missing, don't worry: the studio adds it the first time you save.
4. Go to **Settings → Pages**. Under *Build and deployment*, choose **Deploy from a branch**, then branch **main**, folder **/ (root)**, then **Save**.
5. After about a minute your site is live at `https://YOUR-USERNAME.github.io/memory-lane/`.

## 3. Open the studio

Go to `https://YOUR-USERNAME.github.io/memory-lane/#/admin` and type the code **122026**.

**The first time on each device**, the studio asks for a GitHub access key. That key is what allows it to save photos into your repository:

1. Open <https://github.com/settings/personal-access-tokens/new>.
2. Name: *Memory Lane studio*. Expiration: up to 1 year.
3. Repository access: **Only select repositories** → `memory-lane`.
4. Permissions → Repository permissions → **Contents: Read and write**.
5. Click **Generate token**, copy it (it starts with `github_pat_`) and paste it into the studio.

The key is saved only in that browser. After that, you only ever type the code.
When the key expires, the studio asks for a new one.

## 4. Daily use

- **Albums → New album**: add a title, description, date and visibility (Listed, or Unlisted for link-only). Switch on **Published** when it's ready.
- **Upload**: pick an album and drop in your photos. Albums are now just folders inside the Studio. Visitors see one feed.
  - **Download quality** (remembered on each device):
    - **High quality, 3200 px** (recommended). Big photos are saved as a sharp 3200 px JPEG of about 1–2 MB, good for prints up to A3. About 500–600 photos fit in GitHub's 1 GB.
    - **Exact original files**. The file is kept byte for byte. Camera files fill the 1 GB after about 70–120 photos.
  - A 2048 px preview and a 720 px thumbnail are made automatically.
  - Each photo shows its progress, and you can cancel or retry it.
  - Photos are saved to GitHub in groups of 20.
  - Keep the tab open until everything says **Saved**.
- **Photographs**: rename (the title is also the download filename), add descriptions, drag to reorder, move, multi-select and delete, set the album cover, or choose the homepage photo.
- **Settings**: change the homepage headline and introduction, change the studio code, or disconnect a device.

**Changes appear on the public site about a minute after saving**, because GitHub Pages has to republish. The studio itself shows them straight away.

## 5. Limits to know

| Limit | What it means |
|---|---|
| **1 GB per GitHub Pages site** | All photos and previews must fit in 1 GB. With the recommended *High quality, 3200 px* setting that's roughly **500–600 photos**. With *Exact original files* it's about 70–120 camera photos. The Studio shows how much space is used and refuses uploads that won't fit. For thousands of photos you would need a second site or another host. |
| **50 MB per photo** | GitHub warns about files above 50 MB and rejects files above 100 MB. |
| **100 GB traffic per month** | GitHub Pages' soft bandwidth limit. That's plenty for family and client galleries. |
| **Public repository** | Anyone who finds the repository on GitHub can browse its files, including draft albums. Drafts and unlisted albums are hidden from the *site*, not from GitHub. |
| **Studio code** | The code only opens the studio screens. Nothing can be saved without the GitHub key on that device, so someone who guesses the code still can't change your site. |
| **No download statistics** | A static site has no server to count downloads, so that section was removed. |
| **HEIC (iPhone) files** | Not accepted. Export as JPEG first. |
| **ZIP downloads** | Chrome and Edge on desktop save directly to disk, so any size works. Safari, Firefox and phones download large selections in parts of about 200–480 MB. |

## 6. Custom domain (optional)

To use something like `memorylane.pt`:
1. In **Settings → Pages → Custom domain**, enter it and follow GitHub's DNS instructions.
2. Open `index.html` and fill in `GITHUB_OWNER` and `GITHUB_REPO` in the CONFIG block at the top of the script. On a custom domain the studio can't work these out from the address.

## 7. What was tested

The site and studio were run in a real browser against a stand-in for GitHub's API and Pages.

- **The 3D film:** rendered and checked at every scene on a 1280 px screen and a 390 px phone. Also checked: scrolling backwards (the film rewinds correctly), the skip button, the photo rising from the present, the Studio headline appearing in the film, and the fallbacks for reduced motion and no WebGL. No errors and no sideways scrolling at 375–1920 px.
- **Photo feed:** 48 test photos, loading 36 then 12 more on scroll. Also tested: opening photos, the elf swap (cleaned up every time, including fast key presses), favourites from the grid, and phone and desktop layouts with no sideways scrolling. A 4000×3000 upload was saved as a 3200×2400 JPEG.
- **Public site:** works at 375–1920 px with no sideways scrolling and photos never cropped. Tested:
  - gallery, albums, full-screen viewer (keys and swipe);
  - favourites, single and ZIP downloads (valid ZIPs);
  - search, unlisted, draft and 404 pages, back/forward;
  - empty-site states.
- **Studio:**
  - code login (wrong code rejected, auto-submit after 6 digits), GitHub key check (bad key rejected);
  - create, edit and delete albums, block duplicate addresses, reorder;
  - real uploads with generated previews, saved in grouped commits; a non-image is rejected;
  - edit, delete and move photos;
  - settings, changing the studio code, locking the studio.
- **Not yet tested against the real GitHub.** Upload a few photos after setup and check they appear on the site about a minute later.
