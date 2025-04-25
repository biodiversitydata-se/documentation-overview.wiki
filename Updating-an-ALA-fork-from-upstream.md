This is a general guideline for updating an ALA fork from upstream. It may vary slightly depending on the repository.
 
## Preparations
Make sure you have the upstream repository registered as a remote. To check:
```
git remote -v
```
Add:
```
git remote add upstream https://github.com/AtlasOfLivingAustralia/REPO.git
```

## Updating
- Add new configuration settings from ala-install to sbdi-install
- Merge from upstream
  ```
  git remote add upstream https://github.com/AtlasOfLivingAustralia/REPO.git
  git fetch upstream --no-tags
  git checkout master
  git merge upstream/master
  ```
  Resolve merge conflicts
- Copy new configuration settings from sbdi-install to dev configuration file in the sbdi-folder
- Run locally and ensure applications starts and is working properly
- Look through the *SBDI modifications* issue to see if anything has been resolved upstream
- Run locally in Docker
- Bump github actions and Dockerize if needed
- Make a new release
- Deploy new docker image and configuration

