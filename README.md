# room118solutions.com (closed)

The page that replaces room118solutions.com now that Room 118 Solutions has
closed: a thank-you to our clients and contact details for Jim and Chris.

It is one hand-written HTML page with one stylesheet and no dependencies, so
nothing here needs maintenance. It is published with GitHub Pages.

## Layout

    public/                 the site
      index.html            the page (all of the copy lives here)
      css/site.css          styles
      img/                  logo and social share image
      fonts/                Crimson Pro and Libre Franklin (SIL Open Font License)
    bin/check               checks that every file the page refers to exists
    bin/build               assembles the published site in _site/
    .github/workflows/      deploy to GitHub Pages on pushes to main

## Preview locally

    cd public && python3 -m http.server 8118

Then open http://localhost:8118/.

## Deploying

Every push to `main` runs `.github/workflows/deploy.yml`, which runs
`bin/check`, then `bin/build`, and publishes `_site/` to GitHub Pages.

One-time setup:

1. In the repository, open Settings → Pages and set **Source** to
   **GitHub Actions**.
2. Push to `main` (or run the workflow by hand from the Actions tab). The site
   comes up at https://room118solutions.github.io/room118solutions.com-closed/.
3. To switch the live domain over, in Settings → Pages set **Custom domain**
   to `room118solutions.com`, then point DNS at GitHub:
   - `room118solutions.com`: four `A` records, `185.199.108.153`,
     `185.199.109.153`, `185.199.110.153` and `185.199.111.153`
   - `www.room118solutions.com`: a `CNAME` record to
     `room118solutions.github.io`
4. Once GitHub has issued the certificate, tick **Enforce HTTPS** on the same
   settings page. GitHub redirects `www` to the bare domain by itself.

The custom domain is a repository setting. No `CNAME` file is needed when
Pages is published from a workflow.

## Old URLs

GitHub Pages serves `404.html` for any address it does not recognise.
`bin/build` makes that file a copy of the closing notice, so old links and
bookmarks (blog posts, the About page) land on it.

Paths to the stylesheet, fonts and images are relative, so the page works both
at the domain root and under the github.io project path. `bin/check` fails if
one of them starts with `/`.

## Logo

The images in `public/img/` were exported from the designer's original files
(`logo-on-dark-color.tif` and `logo-on-light-color.tif`).
