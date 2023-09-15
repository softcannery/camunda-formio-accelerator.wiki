1. Create GitHub Private Access Token that has "read:packages"
2. Add to ~/.m2/settings.xml "server" block with created PAT and user name:
```
    <servers>
        <server>
            <id>softcannery-github</id>
            <username>GITHUB_USER</username>
            <password>GITHUB_personal_access_token</password>
        </server>
    </servers\>
```
3. Select necessary version that will be added to a project:

https://github.com/softcannery/camunda-formio-accelerator/packages/1946267/versions

4. Add dependency to pom.xml, for example with version 0.0.16
```
   <dependency>
        <groupId>com.softcannery</groupId>
        <artifactId>camunda-formio-plugin</artifactId>
        <version>0.0.16</version>
    </dependency>
```

5. Add new repository in "repositories" block in the pom.xml
```
   <repositories>
        <repository>
            <id>softcannery-github</id>
            <url>https://maven.pkg.github.com/softcannery/camunda-formio-accelerator</url>
        </repository>
    </repositories>
```