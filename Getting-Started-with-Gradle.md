### Adding repository

The first step is add the repository in your **build.gradle** file.

```java
repositories {
    maven {
        url "http://jtracking-sonatype.rhcloud.com/content/repositories/snapshots"
    }
}
```

### Adding dependency 

After add the repository is necessary to add the jar dependecy.

```xml
compile 'com.jjm:chameleon:1.0-SNAPSHOT'
```
