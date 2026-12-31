# Editing this site

GitHub rebuilds the site whenever you save (commit) a file. Changes usually appear within a few minutes.
You should never need to open `_layouts/` or `_includes/`.

## What lives where

| To change | Edit |
|---|---|
| Home page text | `index.md` |
| Projects | `_data/projects.yml` |
| Notes and drafts | `_data/writing.yml` |
| Teaching: notes / section sheets | `_data/teaching_notes.yml` / `_data/section_sheets.yml` |
| Menu at the top | `_data/nav.yml` |
| Colors, fonts, widths | top of `assets/style.css` |
| Site title and description | `_config.yml` |
| PDFs and other files | upload into the `files/` folder |

## Add an entry

Open the data file, copy a whole block (from the `-` to its last line), paste it, and edit the text.
Keep the indentation exactly as it is. Put text in quotes if it contains a colon.
Entries appear in the order they are listed.

## Share a draft from Overleaf

1. In Overleaf, download the PDF.
2. In this repository, open `files/`, choose Add file, then Upload files. Uploading a file with the same name replaces the old one.
3. In the entry, set `pdf: "/files/your-file-name.pdf"`. Use hyphens instead of spaces in file names.
   Include the `.pdf` extension and match the uploaded file's spelling, capitalization, and subfolders exactly.
4. Change `status:` and `updated:` to match.

## Change the look

The first block of `assets/style.css` holds the colors, text size, and column widths. Change a value, save, reload.

## If the site stops updating

Open the repository's Actions tab and look at the latest run. The usual cause is a data file with broken indentation or an unquoted colon.

## Credits

The typeface is CMU Serif (Computer Modern Unicode), used under the SIL Open Font License.
