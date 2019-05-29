We use Sonatype for releasing the artifacts. Follow the guide at https://central.sonatype.org/pages/ossrh-guide.html for the overview.

## Steps

1. Create a settings.xml file of the following format:

```
<settings xmlns="http://maven.apache.org/SETTINGS/1.0.0">
  <servers>
    <server>
        <id>ossrh</id>
        <username>{username}</username>
        <password>{password}</password>
    </server>
  </servers>
</settings>
```

2. Create a GPG key and distribute it to public key servers. Read more here - https://central.sonatype.org/pages/working-with-pgp-signatures.html.

2. Perform the release with the following command:

`mvn release:perform -Darguments=-Dgpg.passphrase=${gpg_passphrase} -s /path/to/settings.xml`