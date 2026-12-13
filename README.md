# LexLab website (WordPress theme)

The new website of LexLab, UC Law San Francisco's legal technology lab, packaged as a WordPress theme. Everything needed to run it is in this repository.

## 1. See it in your browser (no install, no account)

Open this link:

**https://playground.wordpress.net/?blueprint-url=https://raw.githubusercontent.com/rikiosso/lexlab-wordpress-demo/main/blueprint.json**

- It starts a real, temporary WordPress site inside your browser, with the LexLab theme installed. The first load takes about 10 to 20 seconds.
- Nothing is saved. Closing the tab deletes it, and every visit starts fresh, so you can click and change anything without risk.
- To see the WordPress admin side, type `/wp-admin/` in the address bar at the bottom of the Playground window. You are logged in automatically.
- Works best in a recent Chrome, Safari or Edge on a computer.

## 2. What is in this repository

| File | What it is |
|---|---|
| `lexlab-theme.zip` | The theme to install on a WordPress site (49 MB, most of it the home page film and images). |
| `lexlab/` | The same theme, unzipped, for reading the code. |
| `blueprint.json` | The recipe the browser demo above uses. |

## 3. Install on a real WordPress site (for IT and Computer Courage)

### 3.1 Read this first

1. **Install it on its own WordPress site, never on the school's main site.** While it is active, the theme draws every page of the site in the LexLab design. Use a fresh WordPress install for LexLab, or a separate subsite if the school runs WordPress Multisite. (On a site that already has content, it leaves the site's settings alone, see 3.3, but it still takes over how every page looks.)
2. **The zip is 49 MB.** Many hosts limit uploads to between 2 and 64 MB. If the upload in 3.2 A fails, raise `upload_max_filesize` and `post_max_size` above 60M for the install, or use method B or C.
3. **Tested on** the latest WordPress with PHP 8.3. It uses no plugins and no database tables of its own.
4. **Pretty links must work** on the server (Apache `mod_rewrite`, or the standard nginx rule for WordPress), because the theme switches them on.
5. **The pages load two outside resources**, the animation library GSAP from `cdnjs.cloudflare.com` and fonts from Google Fonts. If the site sends a Content Security Policy, allow both.

### 3.2 Install, any one of three ways

**A. From the WordPress admin**
1. Download `lexlab-theme.zip` from this repository (open the file, then **Download raw file**).
2. In WordPress, go to **Appearance → Themes → Add New Theme → Upload Theme**, choose the zip, then **Install Now**.
3. Click **Activate**.

**B. With WP-CLI**
```
wp theme install lexlab-theme.zip --activate
```

**C. By SFTP**
1. Unzip `lexlab-theme.zip`. It contains one folder, `lexlab`.
2. Upload that folder to `wp-content/themes/`.
3. In WordPress, go to **Appearance → Themes** and activate **LexLab**.

### 3.3 What happens when you activate it

It always creates one WordPress Page for each page of the site (118 pages, the home page included). Activating it again never duplicates them.

**On a brand-new WordPress** (nothing on it but WordPress's own sample post and Sample Page, in any status, drafts and private posts included), it also sets the site up, once only. Activating it again later never resets anything you have changed since.
- It sets the home page to the LexLab home page.
- It sets the site title to **LexLab** and the tagline to **UC Law San Francisco**.
- It sets links to the "Post name" style (`/events/`, `/people/`).
- It deletes WordPress's default **Sample Page**.

**On a site that already has content**, it changes none of those settings. It shows the administrator a notice instead, saying to set the home page to "Home" in **Settings → Reading** and the link style to "Post name" in **Settings → Permalinks**.

### 3.4 Check it worked

If you installed from the command line (WP-CLI) or by SFTP, first open wp-admin once, go to **Settings → Permalinks** and press **Save Changes** without changing anything. This writes the web server's link rules, which WordPress can only do from the dashboard. An admin upload does not need it.

Open the home page. The LexLab film plays as you scroll, and the menu (Events, Certifications, Research, Accelerator, People) sits at the top. Then open `/events/` and `/people/`. An address that is not on the site goes to the home page, and searches and archive pages, which the site does not use, show the LexLab home design with a proper "not found" status.

### 3.5 Point the address

Once it runs, IT points `lexlab.uclawsf.edu` at this WordPress site (today the address points to the old site on Strikingly), and sets both addresses in **Settings → General** to `https://lexlab.uclawsf.edu`.

### 3.6 Undo

Activate any other theme in **Appearance → Themes**. The pages the theme created stay in **Pages**, where they can be deleted, and the site title and link style can be changed back in **Settings**.

## 4. How the content works

- Each page of the site is a finished HTML page inside the theme, in `lexlab/site/pages/`. The WordPress Pages only tell WordPress which address shows which page.
- So the text is **not edited in the WordPress page editor**. Changes, such as adding next semester's events, are made in the theme files, and the theme is uploaded again as a new version. A new page in an update shows at its address straight away, and its WordPress Page is added the next time an administrator opens the dashboard. LexLab makes these updates.
- For AI tools and search, every page also has a plain-text copy, at `/llms.txt` (an index) and `/<page>.md` (for example `/events.md`).

## 5. Questions

Ricardo Álvarez-Ossorio Castro at LexLab built the site and can walk anyone through it.
