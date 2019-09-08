# Implementation
Atom Utils uses jitpack to allow developers to implement it into there project via a build tool.

## Maven
```
<repository>
    <id>jitpack.io</id>
    <url>https://jitpack.io</url>
</repository>

<dependency>
    <groupId>com.github.AtomIsHere</groupId>
    <artifactId>atomutils</artifactId>
    <version>1.0.1</version>
</dependency>
```

## Gradle
```
repositories {
    ...
    maven { url 'https://jitpack.io' }
}

dependencies {
    compileOnly 'com.github.AtomIsHere:atomutils:1.0.1'
}
```