# Miriam Kim Lab website

This folder is the whole website. GitHub Pages turns these files into **miriamkimlab.com**. When you save a change on GitHub, the live site updates by itself, usually within 1–2 minutes.

## How to make a change on github.com

1. Open the file you want to change (see the list below).
2. Click the **pencil icon** (Edit this file).
3. Make your change.
4. Click **Commit changes…**, then **Commit changes** again.

**To add a photo or PDF:** open the folder it belongs in, for example `assets/images/team`. Click **Add file → Upload files**, drag the file in, and click **Commit changes**.

## Which file to edit

| To change… | Edit this file | Put new files in |
|---|---|---|
| Team members and alumni | `_data/team.yml` | photos → `assets/images/team/` |
| News | `_data/news.yml` | photos → `assets/images/news/` |
| Key publications and the full publication list | `_data/publications.yml` | cover images → `assets/images/publications/`, PDFs → `assets/papers/` |
| The menu at the top | `_data/navigation.yml` | |
| Text on other pages | that page's `index.html`, e.g. `research/index.html` (the home page is `index.html`) | images → `assets/images/site/` |
| Site name, footer text | `_config.yml` | |

Each `.yml` file starts with short instructions. To add something, copy an existing entry and change it.

### Editing text on a page

Pages such as `research/index.html` contain a lot of code. Press Ctrl+F (⌘F on a Mac) to find the sentence you want to change. Then change only the words, not the `<...>` tags around them.

## Rules for `.yml` files

- **Indentation matters.** Use spaces, never tabs, and line new entries up with the ones above them.
- If a piece of text contains a **colon followed by a space** (`: `), or starts with a quote mark, wrap the whole text in double quotes, for example `text: "Update: new paper out"`.
- **File names are case-sensitive.** `Photo.JPG` and `photo.jpg` count as different files.
- **Keep photos under about 1 MB.** JPG is best for photos.

## If the site doesn't update

Open the **Actions** tab of the repository. A red ✗ means the last change has a mistake. Click it to see which file and line is wrong, fix it, and commit again. The live site keeps showing the last version that worked until you fix it.

## Folder overview

```
_config.yml          site settings
_data/               team, news, publications, menu (the files you edit most)
_layouts/default.html  header, menu and footer shared by every page
index.html           home page
research/, publications/, team/, miriam-kim/, philosophy/, news/, contact-us/, opportunities/   one folder per page
assets/images/       photos and illustrations
assets/papers/       PDFs of publications
assets/css/, assets/fonts/, assets/js/   design files carried over from the old WordPress site (no need to touch)
404.html             "Page not found" page
```
