Because we do not want to perform a lot of releases from this fork, the support for release is not made in TravisCI. 

**Here is how to perform a release:**

Create a commit that change the version `-SNAPSHOT` to a fix version (example `2.0.2-SNAPSHOT` changed to `2.0.2-OpenAPITools.org-1`).

Push and tag this commit. The CI on Travis will fail.

Locally run maven to build, sign and deploy the artifacts:

```
export OPENAPITOOLS_SONATYPE_USERNAME=<insert>
export OPENAPITOOLS_SONATYPE_PASSWORD=<insert>
mvn deploy -P release --settings .travis/settings.xml -Dgpg.passphrase=<insert> -Dgpg.keyname=<insert>
```

Set the version back to the `-SNAPSHOT` version (no upgrade, we want to say in sync with the official project), commit and push.