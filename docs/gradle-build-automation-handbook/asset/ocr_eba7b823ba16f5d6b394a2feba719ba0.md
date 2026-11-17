```
testCompile sourceSets.api.output
testCompile sourceSets.impl.output
runtime configurations.apiRuntime
runtime configurations.implRuntime
}

sourceSets.all { set ->
    def jarTask = task("${set.name}Jar", type: Jar) {
        baseName = baseName + "-${set.name}"
        from set.output
    }

    artifacts {
        archives jarTask
    }
}

sourceSets {
    api
    impl
}

jar {
    from sourceSets.api.output
    from sourceSets.impl.output
}

uploaArchives {
    repositories {
        mavenDeployer {
            repository(url: uri("${buildDir}/repo"))

            addFilter("main") { artifact, file -> artifact.name == project.name }
            ["api", "impl"].each { type ->
                addFilter(type) { artifact, file -> artifact.name.endsWith("-${type}") }
            }

            // We now have to map our configurations to the correct maven scope for <- each pom
            ["compile", "runtime"].each { scope ->
                configuration = configurations[type + scope.capitalize()]
                ["main", type].each { pomName ->
                    pom(pomName).scopeMappings.addMapping 1, configuration, scope
                }
            }
        }
    }
}
```

So, this script has some tasks configurations, take a look to each:

+   • First we apply java and maven plugins to use the tasks defined in them. See apply plugin reference.
+   • The maven repository is referenced to download the libraries with which there are dependencies to compile and run. See repositories and dependencies reference.
+   • Then, dynamically it's defined for each SourceSet a jar assembly task. In the 25 line, we define 2 tasks, called apiJar and implJar that both are Jar type and what they do is to assemble the jar with the classes contained for the SourceSets.
+   • In the line 35 we define the new SourceSets, api and impl, that are contained in the src folder, in next steps we see how to set a custom location.