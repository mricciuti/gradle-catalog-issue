## Gradle issue report - Version catalog & classpath issue

Small gradle project to reproduce issue #TODO_REF

Using Version Catalog, trying to apply two plugins from the same plugins library 
(e.g. same project/jar containing multiple plugins implementations) fails with following error, with example
using `nebula` rpm & debian plugins allied to two different subprojects:
```
Build file 'F:\tmp\gradle-catalog-issue\core\build.gradle' line: 1

Error resolving plugin [id: 'com.netflix.nebula.rpm', version: '12.3.0']
> The request for this plugin could not be satisfied because the plugin is already on the classpath with an unknown version, so compatibility cannot be checked.

* Try:
> Run with --stacktrace option to get the stack trace.
> Run with --info or --debug option to get more log output.
```


###### catalog definition

[gradle/libs.versions.toml](gradle/libs.versions.toml)
```
[versions]
nebulaPluginsVersion = "12.3.0"

[plugins]
nebula-rpm = { id = "com.netflix.nebula.deb", version.ref = "nebulaPluginsVersion" }
nebula-deb = { id = "com.netflix.nebula.rpm", version.ref = "nebulaPluginsVersion" }
```

###### root project build
[build.gradle](build.gradle)
````java
plugins {
    alias(libs.plugins.nebula.rpm)
}
````

##### sample subproject build
[core/build.gradle](core/build.gradle)
````java
plugins {
    alias(libs.plugins.nebula.deb)
}
````
