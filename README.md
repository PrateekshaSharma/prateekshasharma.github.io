# prateekshasharma.github.io

Personal website of Prateeksha Sharma, live at https://prateekshasharma.github.io

## How to update it

| To change | Edit |
|---|---|
| Projects (home page cards and Projects page) | `_data/projects.yml`: change `status`, add a `repo` link when a repository is public, add an `image` |
| Home page text | `index.html` |
| CV | `cv/index.html` |
| Look and colours | `assets/css/site.css` |
| Add a blog post | copy `_drafts/project-writeup-template.md` into `_posts/`, rename it `YYYY-MM-DD-title.md`, write, commit |

Every push to `master` rebuilds the site automatically (GitHub Actions, about 1–2 minutes).
