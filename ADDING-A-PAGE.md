# How to add a page

You write the words in one text file. The header, footer, fonts and colours are added for you.

## Add a case study or an article

1. Open the example for the kind of page you want, and copy all of its text:
   [case study](_templates/case-study.md?plain=1) or [article](_templates/article.md?plain=1).
2. Go to the matching folder, `_case_studies` or `_articles`, and choose **Add file**, then **Create new file**.
3. Name the file in lowercase with hyphens, ending in `.md`. The name becomes the web address:
   `_case_studies/aeonmall-app-launch.md` appears at `/case-studies/aeonmall-app-launch/`.
4. Paste the example and replace its text with yours.
5. Choose **Commit changes**, then **Create a new branch**, and open a pull request.
   Merging it into `main` publishes the page, usually within a few minutes.

The page also appears, newest first, on the list at `/case-studies/` or `/articles/`.
The home page shows the three newest case studies.

## The block at the top of the file

The lines between the two `---` marks describe the page. Keep both marks, and keep the quotation marks around text.

| Line | What it does |
| --- | --- |
| `title` | The main heading and the browser tab name. |
| `description` | The introduction under the heading, the text on the list page, and the text in link previews. |
| `date` | Year-month-day. Sets the order in the list. Articles also show it. |
| `label` | Optional. The small red text above the heading. |
| `logo` | Optional. A file name from `assets/logos/`, such as `"viction.webp"`. The logo shows on the home page card. |
| `facts` | Optional. The short row of details, such as role, company and dates. Delete the whole block if you don't need it. |
| `results` | Optional. The large number cards. Delete the whole block if you don't need it. |

## Useful to know

- **Images:** upload them to `assets/images/`, then write `![What the image shows](/assets/images/file-name.png)`.
- **Drafts:** add the line `published: false` to the top block and the page stays off the website.
  The file is still visible on GitHub, because this repository is public.
- **Shared parts:** the header is `_includes/nav.html`, the footer is `_includes/footer.html`, and the colours and
  fonts are in `_includes/site.css`. A change there reaches every page, including the home page.
- **Home page:** its text is still in `index.html`.
