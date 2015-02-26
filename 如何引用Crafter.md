使用方法： Maven 3 ，下载，编译，安装，依赖。

Crafter可以作为独立插件存在，亦可以打包进插件使用（打包使用时强烈建议对Crafter进行relocation）。
```xml
			<dependency>
				<groupId>io.github.Cnly.Crafter</groupId>
				<artifactId>Crafter</artifactId>
				<version>${crafter.version}</version>
				<scope>compile</scope><!-- 如作为独立插件，scope应为provided -->
			</dependency>
```

把下面的设定加入pom.xml中，可以打包依赖项、进行relocation并删除未使用的类。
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