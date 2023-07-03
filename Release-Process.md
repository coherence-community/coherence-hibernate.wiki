# Release Process

Official releases are made to Maven Central.

## Requirements:

- Java 8
- [GnuPG](https://gnupg.org/)
- Account with https://oss.sonatype.org/
- You need a GnuPG key for signing the artifacts
- Your GnuPG key meeds to be available via http://keyserver.ubuntu.com/

Make sure your `settings.xml` is setup for GitHub and Sonatype access, e.g.:

```xml
<settings xmlns="http://maven.apache.org/SETTINGS/1.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
          xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.0.0 https://maven.apache.org/xsd/settings-1.0.0.xsd">
    <servers>
        <server>
            <id>github</id>
            <password>your-access-key</password>
        </server>
        <server>
            <id>github-pages</id>
            <password>your-access-key</password>
        </server>
        <server>
            <id>sonatype</id>
            <username>username</username>
            <password>password</password>
        </server>
</settings>
```

## Release

```bash
mvn verify -Dskip-sign-artifacts=false
```

If you see an error such as:

```
gpg: signing failed: Inappropriate ioctl for device”
```

This may help:

```bash
export GPG_TTY=$(tty)
```

If you need to create or renew your signing keys, please see: https://central.sonatype.org/publish/requirements/gpg/

Dry-run:

```bash
./mvn release:prepare -DdryRun=true -Darguments="-Dskip-sign-artifacts=false -Psign"
```

Let's do this:

```bash
./mvnw clean release:prepare -Darguments="-Dskip-sign-artifacts=false -Psign"
```

```bash
./mvnw release:perform -Darguments="-Dskip-sign-artifacts=false -Psign"
```

## Rollback

In case something bad happens, you may need to rollback all changes:

```
mvn release:rollback
mvn clean
git rebase -i HEAD~2
git push upstream master -f
 git tag -d v2.0.0 
git push --delete upstream v2.0.0
```