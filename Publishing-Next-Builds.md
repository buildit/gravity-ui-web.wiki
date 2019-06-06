Before doing any of this, makes sure you NPM account has access to publish for this repo. If you don't please contact an admin.

1. Create a new branch titled `release/next/3.0.0-alpha.X`. `x` being your new version 
1. Navigate to the `packages/gravity-ui-web` folder
1. Edit `packages/gravity-ui-web/package.json` to bump the version. Example `3.0.0-alpha.5` to `3.0.0-alpha.6`
1. Run `npm run bundlesize` to create a build
1. Run `npm publish --tag next --dry-run` to test the build (verify logs look correct)
1. Run `npm publish --tag next` to publish the build
1. Create a pull request to merge back into `next` so the version number is bumped for the next release