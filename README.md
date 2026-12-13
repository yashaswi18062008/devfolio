# Yashaswi's DevFolio

A responsive developer portfolio for Yashaswi, an aspiring web developer. The page introduces Yashaswi, shares a short learning journey, and showcases three friendly project concepts: LensLeaf, PixelPulse and SoleMate.

## Features

- Semantic, accessible HTML with About, Projects and Contact navigation.
- A polished purple, white and dark theme with responsive layouts and subtle hover effects.
- Three custom CSS project illustrations and project summaries.
- Contact links with editable email, GitHub and LinkedIn placeholders.
- Responsive project cards: one column on mobile, two on tablet and three on desktop.

## Technologies

- HTML5
- CSS3 (Flexbox, CSS Grid, custom properties and media queries)

No JavaScript, frameworks or build tools are required.

## Run locally

1. Download or clone this repository.
2. Open `index.html` in a browser, or open the folder in Visual Studio Code and use a local preview extension such as Live Server.
3. Before publishing, replace the example email and profile links in `index.html` with your own contact details.

## GitHub repository

Repository URL: `https://github.com/yashaswi18062008/devfolio` (replace `your-username` with your GitHub username).

## GitHub Pages

Live URL placeholder: `https://yashaswi18062008.github.io/devfolio/` (replace `your-username` with your GitHub username after enabling GitHub Pages).

## Publish and submit

The commands below use the GitHub CLI (`gh`) and PowerShell. Install and authenticate it first with `gh auth login`. Run them from this project folder.

### Create a public repository and push `main`

```powershell
git init
git add index.html style.css README.md
git commit -m "Build responsive DevFolio portfolio"
git branch -M main
gh repo create devfolio --public --source . --remote origin --push
```

### Enable GitHub Pages

```powershell
$owner = gh api user --jq .login
gh api --method POST "repos/$owner/devfolio/pages" -f "source[branch]=main" -f "source[path]=/"
```

GitHub Pages may take a few minutes to publish. The expected live URL is `https://<your-github-username>.github.io/devfolio/`. If Pages is already configured, check **Settings → Pages** instead of repeating the API command.

### Create and push a submission branch

Update the repository and live URL placeholders in this README with the real URLs, then run:

```powershell
git switch -c submission/module-2-4
git add README.md
git commit -m "Add DevFolio deployment links"
git push -u origin submission/module-2-4
```

### Open a pull request

```powershell
$owner = gh api user --jq .login
$repoUrl = "https://github.com/$owner/devfolio"
$liveUrl = "https://$owner.github.io/devfolio/"
$body = @"
## Module 2.4 DevFolio submission

- Repository: $repoUrl
- Live website: $liveUrl

## Assignment checklist
- [x] Semantic HTML and required section IDs
- [x] Responsive mobile, tablet and desktop project grid
- [x] CSS variables, Flexbox navigation and CSS Grid cards
- [x] About, three project cards, contact links and footer
- [x] Contact placeholders ready to personalize
"@
gh pr create --base main --head submission/module-2-4 --title "Submit Module 2.4 DevFolio" --body $body
```
