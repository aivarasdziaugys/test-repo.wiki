# JMH Benchmarking test setup for spring boot application
## 1. Initialize (or create with) Gradle in project directory
 `gradle init`
## 2. Add jmh and shadow plugins to build.gradle
    plugins {  
        ...  
        id "me.champeau.gradle.jmh" version "0.4.5"  
        id 'com.github.johnrengelman.plugin-shadow' version '2.0.2'  
    }  
## 3. Add maven repository required for shadow plugin
    repositories {
        maven {  
            url "https://plugins.gradle.org/m2/"  
        }  
    }
## 4. Define source sets for Benchmark test directory
    sourceSets {
        jmh {
            java {
                srcDirs = ['jmh']
            }
            resources {
                srcDirs = ['jmh']
            }
        }
    }
## 5. Add JMH dependencies
    dependencies {
        ...
        compile group: 'org.openjdk.jmh', name: 'jmh-core', version: '1.20'
        compileOnly group: 'org.openjdk.jmh', name: 'jmh-generator-annprocess', version: '1.20'
        compile "me.champeau.gradle:jmh-gradle-plugin:0.4.5"
    }
## 6. Create gradle task for source files collection
    task perfJar(type: Jar, dependsOn: jmhClasses) {
        from sourceSets.test.output + sourceSets.jmh.output
    }