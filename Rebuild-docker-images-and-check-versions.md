* Rebuild and deploy new docker images for apps that haven't been updated for a long time (this usually includes dashboard, logger, sds, etc).
  - Bump github actions
  - Bump [Dockerize](https://github.com/jwilder/dockerize)
* Go through currently used versions of databases, search engines, frameworks and other applications running in the stack. Add upgrade tasks for outdated software. Version information for most applications can be found at https://endoflife.date/.