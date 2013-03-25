## For every new stable build:

1. Make sure you have all three repositories (openseadragon, openseadragon.github.com, and site-build) cloned next to each other in the same folder.
1. Make sure they're all up to date, and that you're on their master branches.
1. In the openseadragon repository:
  1. Update the version number in package.json.
  1. Update the changelog.txt for what's changed since the last version.
  1. Commit, tag that commit with the new version number, and push to GitHub.
  1. `grunt publish` to build and publish to the site-build folder.
1. In the site-build repository:
  1. Commit the changes from the previous step, and push to GitHub.
  1. Run `grunt publish` to build and publish to the openseadragon.github.com folder.
1. In the openseadragon.github.com folder:
  1. Commit the changes and push to GitHub.
1. Let Ian know, and he'll tweet about it from @openseadragon.