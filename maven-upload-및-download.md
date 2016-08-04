## maven upload 명령어
```java
mvn clean deploy
```

## maven download source
```java
	<repositories>
		<repository>
			<id>ClientHttpRequester-mvn-repo</id>
			<url>https://github.com/xargus/ClientHttpRequester/mvn-repo/</url>
			<snapshots>
				<enabled>true</enabled>
				<updatePolicy>always</updatePolicy>
			</snapshots>
		</repository>
	</repositories>
```

```java
<dependency>
      <groupId>center.xargus</groupId>
      <artifactId>ClientHttpRequester</artifactId>
      <version>0.0.1-SNAPSHOT</version>
</dependency>
```