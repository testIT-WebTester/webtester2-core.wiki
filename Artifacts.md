You can find all of the following artifacts in the [Maven Central Repository](http://search.maven.org/#search|ga|1|g%3A%22info.novatec.testit%22). 

Current Release Version:

[![Current Version](https://badge.fury.io/gh/testIT-WebTester%2Fwebtester2-core.svg)](https://badge.fury.io/gh/testIT-WebTester%2Fwebtester2-core)

If you want to use the latest SNAPSHOT version of WebTester, you can use the following repository. But be warned, this might at times contain an unstable version with experimental features!

```xml
<repository>
	<id>oss-sonatype</id>
	<url>https://oss.sonatype.org/content/repositories/snapshots</url>
	<snapshots>
		<enabled>true</enabled>
	</snapshots>
</repository>
```

## Dependencies for Maven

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
        <artifactId>webtester-kotlin</artifactId>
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
    <dependency>
        <groupId>info.novatec.testit</groupId>
        <artifactId>webtester-support-spring5</artifactId>
        <version>${webtester.version}</version>
        <scope>test</scope>
    </dependency>
</dependencies>
```

## Dependencies for Gradle

```groovy
dependencies {
    testCompile 'info.novatec.testit:webtester-core:${webtester.version}'
    testCompile 'info.novatec.testit:webtester-kotlin:${webtester.version}'
    testCompile 'info.novatec.testit:webtester-support-assertj3:${webtester.version}' 
    testCompile 'info.novatec.testit:webtester-support-hamcrest:${webtester.version}'
    testCompile 'info.novatec.testit:webtester-support-junit4:${webtester.version}'
    testCompile 'info.novatec.testit:webtester-support-junit5:${webtester.version}'
    testCompile 'info.novatec.testit:webtester-support-spring4:${webtester.version}'
    testCompile 'info.novatec.testit:webtester-support-spring5:${webtester.version}'
}
```