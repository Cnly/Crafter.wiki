Maven 3. Clone. Compile. Install. Depend.

Crafter can be a standalone plugin or be packed into your plugin jar. When you pack it into your jar, a relocation for Crafter is strongly recommended.
```xml
			<dependency>
				<groupId>io.github.Cnly.Crafter</groupId>
				<artifactId>Crafter</artifactId>
				<version>${crafter.version}</version>
				<scope>compile</scope><!-- scope should be provided if it's standalone -->
			</dependency>
```

You can add the following to your pom.xml which can pack Crafter, do the relocation and remove unused classes.
```xml
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-shade-plugin</artifactId>
                <version>2.3</version>
                <executions>
                    <execution>
                        <phase>package</phase>
                        <goals>
                            <goal>shade</goal>
                        </goals>
                        <configuration>
                            <minimizeJar>true</minimizeJar>
                            <createDependencyReducedPom>false</createDependencyReducedPom>
                            <relocations>
                                <relocation>
                                    <pattern>io.github.Cnly.Crafter</pattern>
                                    <shadedPattern>${project.groupId}.Crafter</shadedPattern>
                                </relocation>
                            </relocations>
                        </configuration>
                    </execution>
                </executions>
            </plugin>
```