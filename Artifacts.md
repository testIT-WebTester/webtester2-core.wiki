You can find all of the following artifacts in the [Maven Central Repository](http://search.maven.org/#search|ga|1|g%3A%22info.novatec.testit%22). 

`webtester.version = 2.1.0.RC1`

## Maven

```xml
<dependencies>
    <dependency>
        <groupId>info.novatec.testit</groupId>
        <artifactId>webtester-core</artifactId>
        <version>${webtester.version}</version>
        <scope>test</scope>
    </dependency>
    <dependency>
        <groupId>info.novatec.testit</groupId>
        <artifactId>webtester-support-assertj3</artifactId>
        <version>${webtester.version}</version>
        <scope>test</scope>
    </dependency>
    <dependency>
        <groupId>info.novatec.testit</groupId>
        <artifactId>webtester-support-hamcrest</artifactId>
        <version>${webtester.version}</version>
        <scope>test</scope>
    </dependency>
    <dependency>
        <groupId>info.novatec.testit</groupId>
        <artifactId>webtester-support-junit4</artifactId>
        <version>${webtester.version}</version>
        <scope>test</scope>
    </dependency>
    <dependency>
        <groupId>info.novatec.testit</groupId>
        <artifactId>webtester-support-junit5</artifactId>
        <version>${webtester.version}</version>
        <scope>test</scope>
    </dependency>
    <dependency>
        <groupId>info.novatec.testit</groupId>
        <artifactId>webtester-support-spring4</artifactId>
        <version>${webtester.version}</version>
        <scope>test</scope>
    </dependency>
</dependencies>
```

## Gradle

```groovy
dependencies {
    testCompile 'info.novatec.testit:webtester-core:${webtester.version}'
    testCompile 'info.novatec.testit:webtester-support-assertj3:${webtester.version}' 
    testCompile 'info.novatec.testit:webtester-support-hamcrest:${webtester.version}'
    testCompile 'info.novatec.testit:webtester-support-junit4:${webtester.version}'
    testCompile 'info.novatec.testit:webtester-support-junit5:${webtester.version}'
    testCompile 'info.novatec.testit:webtester-support-spring4:${webtester.version}'
}
```