# greenhestu.github.io

Personal website built with Jekyll and a trimmed [Academic Pages](https://github.com/academicpages/academicpages.github.io/tree/c433dbd4f9f8295b9c010e33d764699220abf83b) theme. The stylesheet in assets/academicpages.css is compiled from the default light and dark themes at that revision. The layout, masthead and profile are adapted for two links and a single research essay. See LICENSE.

- Edit _config.yml for the site title, name, photo, affiliation and contact links.
- Edit _pages/about.md for the landing page.
- Edit _pages/research.md for the essay. Keep the front matter at the top.
- Replace `assets/cv.pdf` to update both the profile and the About Me CV links.
- Edit `_data/publications.yml` to update papers in display order. Set `selected: true` to feature a paper on the home page.
- Edit _data/navigation.yml to change the header links. The name always links to the home page.
- Put visual overrides in assets/site.css.

The profile uses [Simple Icons](https://github.com/simple-icons/simple-icons/tree/14.15.0/icons) for Google Scholar, ORCID, GitHub and X, and [Simple Icons v13](https://cdn.jsdelivr.net/npm/simple-icons@v13/icons/linkedin.svg) for LinkedIn. The [OpenReview logo](https://github.com/openreview/openreview-web/blob/master/public/images/openreview_logo_192.png) is available in the icons folder.

GitHub Pages builds the root of the main branch with Jekyll. For a local preview, run `bundle install` and `bundle exec jekyll serve`.
