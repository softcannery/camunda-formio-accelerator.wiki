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
3. Select necessary version that will be added to a project from GitHub releases: https://github.com/softcannery/camunda-formio-accelerator/releases

The Maven packages are available in https://github.com/softcannery/camunda-formio-accelerator/packages/1946267/versions

Then, add the following property into Maven properties, for example with version 0.0.19:

```

<properties>
   <camunda-formio-plugin.version>0.0.19</camunda-formio-plugin.version>
</properties>

```

4. Add dependency to pom.xml
```
   <dependency>
        <groupId>com.softcannery</groupId>
        <artifactId>camunda-formio-plugin</artifactId>
        <version>${camunda-formio-plugin.version}</version>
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

6. Add the following plugin into Maven build to overlay Camunda Task List app customization with the FormioJS runtime support:

```
  <build>

      <plugin>
        <groupId>org.apache.maven.plugins</groupId>
        <artifactId>maven-remote-resources-plugin</artifactId>
        <version>3.1.0</version>
        <configuration>
          <resourceBundles>
            <resourceBundle>com.softcannery:camunda-formio-plugin:${camunda-formio-plugin.version}</resourceBundle>
          </resourceBundles>
        </configuration>
        <executions>
          <execution>
            <goals>
              <goal>process</goal>
            </goals>
          </execution>
        </executions>
      </plugin>
  </build>
```