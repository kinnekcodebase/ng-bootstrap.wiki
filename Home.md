# Welcome to the kinnek-ng-bootstrap wiki!

### Release instructions! 
* Bump up version number in package.json
* run `grunt html2js && grunt build`
* delete the dist files from the root, and move the outputed files from the dist folder to the root, renaming them without the version numbers.
* commit your changes by `git commit -am 'chore(release): [version number]'`
* `git checkout release`
* `git merge master` or whatever your source branch was.  
* tag the commit: `git tag v[version number]`
* push changes: `git push --tags`
* go to your styleguide-staging directory and run `rm -rf node_modules/kinnek-ng-bootstrap && npm install kinnek-ng-bootstrap` 