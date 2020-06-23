## How to use to deploy clij artifacts to scijava maven:

Simply manually run the [Travis](https://travis-ci.com/github/clij/clij-deployment) job when ready to release.

- The script assumes that the master branch of each artifact is the release ready version of the code
meaning that it will take the version number in the pom.xml as the version of the artifact to be released.

- Deployment will only take place if the $TRAVIS_BRANCH environment variable is set to **master**. Otherwise it will only build and deploy locally. This is a good way to test that everything works fine.


## Maintenance required
None except for updating version of clij-parent-pom in pom.xml when a new version is released.


