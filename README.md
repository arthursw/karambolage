# karambolage

This is a Hugo website created with [Quick Site Handbook](https://quick-site-handbook.pages.dev/quick-site-handbook).

## Development

### Prerequisites

This project uses [Pixi](https://pixi.sh/) to manage dependencies.

### Available Commands

All commands should be run with `pixi run`:

```bash
# Start development server
pixi run hugo server -D

# Create new content
pixi run hugo new content posts/hello.md

# Build the site
pixi run hugo
```

### Project Structure

- `content/` - Website content (markdown files)
- `themes/` - Hugo themes
- `static/` - Static assets (images, CSS, JS)
- `hugo.toml` - Site configuration

## Deployment

This site is configured for deployment on Cloudflare Pages:

1. Push to GitHub
2. Connect repository to Cloudflare Pages
3. Select "Hugo" as the framework preset
4. Deploy!

## Theme

This site uses the [hugo-coder](https://github.com/luizdepra/hugo-coder.git) theme.

See the theme documentation for customization options.
