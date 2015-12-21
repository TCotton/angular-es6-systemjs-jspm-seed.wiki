The following npm command line is configured in the package.json file:

### 'npm run start'

This will create the initial build. 'npm run install' will download and install all npm dependencies followed by 'npm run modernizr'.

### 'npm run modernizr'

Creates from the Modernizr file from the modernizr-config.json settings

### 'npm run security'

This will run the [snyk](https://snyk.io/) npm module and will highlight any known security issues in the npm packages.

### 'npm run clean'

Will recursively remove all files from the following directories: node_modules, src/assets/vendor, jspm_packages, dist.

### 'npm run bump'

Uses the version-bump-prompt module. You will then be given a choice about how to bump the version number in the package.json file:

![screen shot of command line using version-bump-prompt npm module](http://images-css.testing-domain.net/version-bump.png)

### 'run run changelog'

Need to find a decent NPM module for automatically adding changelog entries