# room118solutions.com (closed)

The page that replaces room118solutions.com now that Room 118 Solutions has
closed: a thank-you to our clients and contact details for Chris and Jim.

It is one hand-written HTML page with one stylesheet. There is no build step
and there are no dependencies, so nothing here needs maintenance.

## Layout

    public/                 everything that gets published
      index.html            the page (all of the copy lives here)
      css/site.css          styles
      img/                  logo and social share image
      fonts/                Crimson Pro and Libre Franklin (SIL Open Font License)
      _headers              Cloudflare Pages response headers
    bin/check               checks that every file the page refers to exists
    .github/workflows/      deploy to Cloudflare Pages on pushes to main

## Preview locally

    cd public && python3 -m http.server 8118

Then open http://localhost:8118/. Asset paths are absolute (`/css/site.css`),
so open it through a server like this, not as a file.

## Deploying

Every push to `main` runs `.github/workflows/deploy.yml`, which runs
`bin/check` and publishes `public/` to the Cloudflare Pages project
`room118solutions-com`. The workflow creates that project the first time it
runs.

One-time setup:

1. In Cloudflare, create an API token with the **Account → Cloudflare Pages →
   Edit** permission (My Profile → API Tokens → Create Token → Custom token).
2. Add two repository secrets (Settings → Secrets and variables → Actions):
   - `CLOUDFLARE_API_TOKEN`: the token from step 1
   - `CLOUDFLARE_ACCOUNT_ID`: the account ID shown on the Workers & Pages
     overview page
3. Push to `main` (or run the workflow by hand from the Actions tab). The site
   comes up at `room118solutions-com.pages.dev`, or a close variant if that
   name is taken.
4. In the Pages project, open Custom domains and add `room118solutions.com`
   and `www.room118solutions.com`. This is the step that switches the live
   domain over from the old site.

## Old URLs

There is deliberately no `404.html`. Without one, Cloudflare Pages serves
`index.html` for any path it does not recognise, so old links and bookmarks
(blog posts, the About page) land on the closing notice. The canonical link in
the page tells search engines these are all the same page.

## Logo

The images in `public/img/` were exported from the designer's original files
(`logo-on-dark-color.tif` and `logo-on-light-color.tif`).
