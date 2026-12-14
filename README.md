# MEMORY LANE — on GitHub

Everything lives in **one GitHub repository**: the website, the album data and the photographs.
GitHub Pages publishes it for free. There's no other service to sign up for.

Your 21 photos are already included, in three published albums:
*A Visit with Santa* (8), *Leaves & Laughter* (7) and *The Winter Garden* (6).
The homepage opens on the family photo in the woods. The whole site is about 79 MB of the 1 GB allowed.

```
index.html        ← the whole website + admin studio
data/site.json    ← albums, photo details and settings (the studio edits this for you)
media/            ← photographs (created automatically when you upload)
.nojekyll         ← tells GitHub Pages to publish files as they are
```

---

## 1. Put the site on GitHub (≈5 min)

1. Create a GitHub account at <https://github.com> if you don't have one.
2. Click **New repository** and name it, e.g. `memory-lane`. Choose **Public**, because free GitHub Pages needs a public repository.
3. Click **uploading an existing file**. Unzip `memory-lane.zip`, then drag in **everything inside the `memory-lane` folder** (`index.html`, `data`, `media` and `.nojekyll`) and click **Commit changes**. The upload is about 80 MB, so give it a minute.
   - `.nojekyll` is a hidden file on Mac. Press `Cmd + Shift + .` in Finder to see it. If it's missing, don't worry: the studio adds it the first time you save.
4. Go to **Settings → Pages**. Under *Build and deployment*, choose **Deploy from a branch**, then branch **main**, folder **/ (root)**, then **Save**.
5. After about a minute your site is live at `https://YOUR-USERNAME.github.io/memory-lane/`.

## 2. Open the studio

Go to `https://YOUR-USERNAME.github.io/memory-lane/#/admin` and type the code **122026**.

**The first time on each device**, the studio asks for a GitHub access key. That key is what allows it to save photos into your repository:

1. Open <https://github.com/settings/personal-access-tokens/new>.
2. Name: *Memory Lane studio*. Expiration: up to 1 year.
3. Repository access: **Only select repositories** → `memory-lane`.
4. Permissions → Repository permissions → **Contents: Read and write**.
5. Click **Generate token**, copy it (it starts with `github_pat_`) and paste it into the studio.

The key is saved only in that browser. After that, you only ever type the code.
When the key expires, the studio asks for a new one.

## 3. Daily use

- **Albums → New album**: add a title, description, date and visibility (Listed, or Unlisted for link-only). Switch on **Published** when it's ready.
- **Upload**: pick an album and drop in your photos.
  - The original file is saved exactly as it is. A 2048 px preview and a 720 px thumbnail are made automatically.
  - Each photo shows its progress, and you can cancel or retry it.
  - Photos are saved to GitHub in groups of 20.
  - Keep the tab open until everything says **Saved**.
- **Photographs**: rename (the title is also the download filename), add descriptions, drag to reorder, move, multi-select and delete, set the album cover, or choose the homepage photo.
- **Settings**: change the homepage headline and introduction, change the studio code, or disconnect a device.

**Changes appear on the public site about a minute after saving**, because GitHub Pages has to republish. The studio itself shows them straight away.

## 4. Limits to know

| Limit | What it means |
|---|---|
| **1 GB per GitHub Pages site** | All originals + previews must fit in 1 GB. That's roughly 80–150 photos straight from a camera, or many more if you export JPEGs at about 3–5 MB each. The studio shows how much space is used and refuses uploads that won't fit. |
| **50 MB per photo** | GitHub warns about files above 50 MB and rejects files above 100 MB. |
| **100 GB traffic per month** | GitHub Pages' soft bandwidth limit. That's plenty for family and client galleries. |
| **Public repository** | Anyone who finds the repository on GitHub can browse its files, including draft albums. Drafts and unlisted albums are hidden from the *site*, not from GitHub. |
| **Studio code** | The code only opens the studio screens. Nothing can be saved without the GitHub key on that device, so someone who guesses the code still can't change your site. |
| **No download statistics** | A static site has no server to count downloads, so that section was removed. |
| **HEIC (iPhone) files** | Not accepted. Export as JPEG first. |
| **ZIP downloads** | Chrome and Edge on desktop save directly to disk, so any size works. Safari, Firefox and phones download large selections in parts of about 200–480 MB. |

## 5. Custom domain (optional)

To use something like `memorylane.pt`:
1. In **Settings → Pages → Custom domain**, enter it and follow GitHub's DNS instructions.
2. Open `index.html` and fill in `GITHUB_OWNER` and `GITHUB_REPO` in the CONFIG block at the top of the script. On a custom domain the studio can't work these out from the address.

## 6. What was tested

The site and studio were run in a real browser against a stand-in for GitHub's API and Pages.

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
