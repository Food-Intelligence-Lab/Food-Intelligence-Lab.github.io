# Food-Intelligence-Lab.github.io

Source for the Food Intelligence Lab's GitHub Pages site, https://food-intelligence-lab.github.io/.

| File or folder | Live at |
|---|---|
| `index.html` | https://food-intelligence-lab.github.io/ (forwards to https://www.fsi.org/food-intel-lab) |
| `tastebench/` | https://food-intelligence-lab.github.io/tastebench/ |
| `egbo/` | https://food-intelligence-lab.github.io/egbo/ |
| `excel/` | The Food Optimizer add-in for Excel, which loads its panel from https://food-intelligence-lab.github.io/excel/panel.html |

Each project folder is a self-contained static page (`index.html` plus `static/images/`). There is no build step.

## Updating a page

1. Edit the files on a branch and open a pull request into `main`.
2. To preview, open the folder's `index.html` in a browser.
3. After the pull request is merged, the site updates within a few minutes.

The `excel/` folder is different: it is built, not edited by hand. Replace the whole folder with a new build, as described in [food_opt](https://github.com/thomasat/food_opt/blob/main/deployments/README.md). Don't move or rename it: installed add-ins point to it.

## Adding a project

Add a new folder (for example `newproject/`) with its own `index.html`. It will be live at `https://food-intelligence-lab.github.io/newproject/`.

## Note

Do not turn on GitHub Pages in the `tastebench` or `egbo` code repositories. A project site there would take over the `/tastebench` or `/egbo` address served from this repository.
