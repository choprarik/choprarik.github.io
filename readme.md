# choprarik.github.io

Template README for a personal GitHub Pages website.

## Overview
This repository hosts the source for the GitHub Pages site at:

- `https://choprarik.github.io/`

Use this project to publish a portfolio, blog, resume, or landing page.

## Live Site
Replace with your actual URL when published:

- `https://choprarik.github.io/`

## Tech Stack
Update this section based on your project.

- HTML/CSS/JavaScript (static site)
- Optional: Jekyll theme/plugins

## Project Structure
Adjust this tree to match your repository.

```text
.
|-- index.html
|-- assets/
|   |-- css/
|   |-- js/
|   `-- images/
|-- _config.yml        # only if using Jekyll
`-- readme.md
```

## Local Development
Choose the method that matches your project setup.

### Option 1: Static files only
Open `index.html` directly in your browser.

### Option 2: Jekyll (recommended for parity with GitHub Pages)
Prerequisites:

- Ruby
- Bundler

Commands:

```powershell
bundle install
bundle exec jekyll serve
```

Then open:

- `http://127.0.0.1:4000`

## Deployment (GitHub Pages)
For a user site repository (`<username>.github.io`):

1. Push changes to the `main` branch.
2. GitHub Pages builds and deploys automatically.
3. Wait 1-5 minutes, then refresh your live URL.

If needed, confirm settings in GitHub:

- **Repository** -> **Settings** -> **Pages**
- **Source** -> **Deploy from a branch**
- **Branch** -> `main` (root)

## Customization Checklist
- [ ] Update site title and description
- [ ] Add favicon and social preview image
- [ ] Replace placeholder text/content
- [ ] Add navigation links
- [ ] Optimize images and assets
- [ ] Add analytics (optional)
- [ ] Configure custom domain (optional)

## Common Tasks
### Add a custom domain
1. Create a `CNAME` file at repo root with your domain, for example:
   - `www.example.com`
2. Update DNS records at your domain provider.
3. Enable HTTPS in GitHub Pages settings.

### Fix stale page after deploy
- Hard refresh the browser (`Ctrl + F5`)
- Check GitHub Actions/Pages deploy status
- Confirm file paths and case sensitivity

## Contributing
Contributions are welcome. Open an issue or submit a pull request with a clear description of changes.

## License
Choose a license and add it here, for example:

- MIT License (`LICENSE`)

---

If you are using this as a template, search for placeholders like `<your-username>` and replace them before publishing.

