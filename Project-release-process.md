Instructions for releasing a new version of `wildfly-transaction-client`:

### Prepare and perform the artifact deployment in local repo:
```shell
cd wildfly-transaction-client

# make sure local repo is up to date and clean

export VERSION=<NEW_VERSION, e.g., 1.0.0.Final>

mvn versions:set -DnewVersion=$VERSION -DgenerateBackupPoms=false

git add .
git commit -m 'Prep $VERSION release'
git tag -a -m $VERSION $VERSION
mvn clean install
git push upstream main $VERSION    # Note: the branch name may be different than main

mvn install deploy -Pjboss-release
```
### Login to [JBoss Nexus](https://repository.jboss.org/nexus/) to verify and publish the release
  - Navigate to `Staging Repositories`
  - Find the newly created `wildfly-transaction-client` staging repository
  - Verify the content
  - Close the staging repository
  - Refresh the list of staging repositories
  - Release the staging repository

### Record the release in github
  - Navigate to [wildfly-transaction-client github tags](https://github.com/wildfly/wildfly-transaction-client/tags)
  - Select the current release tag
  - Click `Create release from tag`
  - Create the release notes, with the option of announcing the release in [Discussions](https://github.com/wildfly/wildfly-transaction-client/discussions)

### Record the release in JIRA
  - Navigate to [wildfly-transaction-client JIRA](https://issues.redhat.com/issues/?jql=project%20%3D%20WFTC%20ORDER%20BY%20key%20DESC)
  - Go to `Releases` page
  - Edit the new release as released, and make sure all JIRA issues fixed in this release have the correct `Fixed in release` value
  - Add a new release for the next development iteration
 
### Prepare for the next development iteration
```shell
mvn versions:set -DnewVersion=<NEXT_VERSION, e.g., 1.0.1.Final-SNAPSHOT> -DgenerateBackupPoms=false
git add .
git commit -m 'Next is 1.0.1.Final'
git push upstream main    # Note: the branch name may be different than main
```