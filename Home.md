# JMH Benchmarking test setup for spring boot application (Gradle 4+)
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
        main {
            java {
                srcDirs = ['src/main/java']
            }
            resources {
                srcDirs = ['src/main/resources']
            }
        }
        jmh {
            java {
                srcDirs = ['src/jmh/java']
            }
            resources {
                srcDirs = ['src/jmh/resources']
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
        from sourceSets.main.output
    }
## 7. Add gradle task dependent on perfJar
    task benchmarks(dependsOn: perfJar) {
        shadowJar {
            classifier = ''
            from sourceSets.jmh.output
            baseName 'shadow'
            configurations = [project.configurations.testRuntime]
            manifest {
                attributes 'Main-Class': 'org.openjdk.jmh.Main'
            }
            mergeServiceFiles()
            transform(AppendingTransformer) { resource = 'reference.conf'  }
            transform(AppendingTransformer) {
                resource = 'META-INF/spring.handlers'
            }
            transform(AppendingTransformer) {
                resource = "META-INF/spring.schemas"
            }
            transform(AppendingTransformer) { resource = 'META-INF/spring.tooling'  }
            transform(PropertiesFileTransformer) { paths = ['META-INF/spring.factories' ] }
        }
        doLast {
            shadowJar.execute()
        }
    }
## 8. Add benchmark tests to src->jmh->java directory
## 9. To get context add a setup task to your benchmark test class
    @Setup (Level.Trial)
    public synchronized void  initialize() {
            try {
                String args = "";
                if(context == null) {
                    context = SpringApplication.run(Main.class, args );
                }
                service = context.getBean(TestService.class);
            } catch(Exception e) {
                e.printStackTrace();
            }
        }
## 10. Write your tests with [JMH](http://tutorials.jenkov.com/java-performance/jmh.html "JMH Jenkov tutorial")
## 11. Run your gradle task to generate benchmark test jar
    gradle benchmarks
## 12. Execute generated jar
    java -jar build/libs/shadow.jar
### 12.1. Export results to file
    java -jar build/libs/shadow.jar -rf [json|csv|text|scsv|latex]