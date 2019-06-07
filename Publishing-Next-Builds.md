Before doing any of this, makes sure you NPM account has access to publish for this repo. If you don't please contact an admin.

1. Publish the NPM package
    1. Login to NPM if you haven't already `npm login`
    1. Navigate to the `packages/gravity-ui-web` folder
    1. Run `sh ./publish-prerelease.sh`
1. Release branch maintenance
    1. Create a new branch titled `release/[PACKAGE.JSON VERSION]`. `PACKAGE.JSON VERSION` being what NPM automatically generated as a version name
    1. Commit and push your code
    1. Create a pull request to merge back into `next` so the version number is bumped for the next release