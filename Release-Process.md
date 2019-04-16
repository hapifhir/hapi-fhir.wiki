# Creating a snapshot

This section outlines the process for pushing a new snapshot build of HAPI FHIR.

* Build HAPI FHIR

```
mvn clean install
```

* Assuming that passes, run a deploy. We skip the unit tests for this because the previous step passed and this avoids the possibility of intermittent failures causing mismatched versions.

```
mvn -Dmaven.test.skip clean deploy
```


# Creating a Release

This section outlines the process for creating a new release of HAPI FHIR.

* Make sure you have the latest version checked out

```
mvn pull
```

* Create a release announcement and add it to [/src/site/xdoc/index.xml](https://github.com/jamesagnew/hapi-fhir/blob/master/src/site/xdoc/index.xml)
   * Note: There is no hard rule about what to include in the list of changes, since technically it's just duplication for what's in the changelog. Any major feature enhancements, breaking changes, interesting outside contributions, etc. are all good candidates. I always do a scan of the changlog and pick out the highlights.
   * Note: Make sure any links in these notes are absolute links. These notes get copied a few places, and relative links cause subtle problems.
* Update the Maven project version in the pom.xml files (the command below updates all pom.xml files in the project)

```
# Put the real version number instead of 3.4.0 below!
mvn versions:set -DnewVersion=3.4.0
```

* Check `pom.xml` to make sure that the version got correctly set
* Build the release once more to make sure it builds

```
nice -n 20 mvn -P ALLMODULES,DIST -Dgpg.passphrase=PASS clean install
```

* Update the date in [src/changes/changes.xml](https://github.com/jamesagnew/hapi-fhir/blob/master/src/changes/changes.xml) under the new release number to be today's date in the format `YYYY-MM-DD`
* Commit and push

```
git add .
git commit
git push
```

* Push a build to the Maven repos

```
nice -n 20 mvn -P ALLMODULES,DIST -Dgpg.passphrase=PASS -Dmaven.test.skip clean deploy
```

* Deploy the release to the OSS repo
   * Navigate to: https://oss.sonatype.org/#welcome
   * Log in
   * Click "Staging Repositories" on the left hand side
   * Select the HAPI release and click "close" (e.g. `cauhn-####`)
   * Wait a few minutes for the release to actually close. This takes up to 5 mins (you can do further steps below while you wait)
   * Click "refresh". If it shows as closed you are ready to move to the "release" step.
   * Click "release".
   * You can test whether the release is live by visiting https://repo1.maven.org/maven2/ca/uhn/hapi/fhir/hapi-fhir-base/ , but note that releases typically take up to 24 hours to propagate.

* Create a new release by navigating to [New Release](https://github.com/jamesagnew/hapi-fhir/releases/new)
   * Give a tag similar to `v3.4.0`
   * Give a title similar to `HAPI FHIR 3.4.0`
   * Copy the release announcement from the index.html file, but make sure to remove any leading whitespace (the HTML will be treated as normal HTML if you trim the leading whitespace. Check the preview view to make sure you got it correctly.)
   * Attach binaries by selecting them from `.../hapi-fhir/hapi-fhir-dist/target/`. To ensure they are uploaded in the correct order, do them two at a time as follows:
      1. Standard Distribution archives
      1. CLI archives
      1. Android Distribution archives
      1. JPA Server Example archives
   * Save the release as a draft.

* Deploy the site.

```bash
mvn -P SITE site-deploy
```

The command above may fail with the following output:

```bash
[ERROR] Failed to execute goal org.apache.maven.plugins:maven-scm-publish-plugin:1.1:publish-scm (scm-publish) on project hapi-fhir: Failed to delete removed files to SCM: Exception while executing SCM command. Error while executing command. Error while executing process. Cannot run program "/bin/sh" (in directory "/home/user/sites/scm/hapi-fhir"): error=7, Argument list too long -> [Help 1]
```

* If the `mvn -P SITE site-deploy` command succeeded, the site is pushed and you can skip the next step. If it failed:
   * Navigate to `.../sites/scm/hapi-fhir`.
   * Commit and push

```
git add .
git commit
git push
```

* Wait ~24 hours for the new release to appear in Maven Central. Once it's there, you can publish the release in GitHub.

* Announcement to the Google Group.
* Announcement to Zulip.

* Update the Maven project version in the pom.xml files (the command below updates all pom.xml files in the project)

# Update the Reference Projects

Update the HAPI FHIR version in the following projects:

* https://github.com/hapifhir/hapi-fhir-android-integration-test
* https://github.com/hapifhir/hapi-fhir-jpaserver-starter

# Bump Git to the Next Version

```
# Put the real version number instead of 3.5.0 below!
mvn versions:set -DnewVersion=3.5.0-SNAPSHOT
```

* Commit and push

```
git add .
git commit
git push
```

Hurrah!