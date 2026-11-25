# globs-bom

Bill of materials for the globsframework modules: import it once, then declare any `org.globsframework` module
without a version.

```xml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>org.globsframework</groupId>
            <artifactId>globs-bom</artifactId>
            <version>5.0-SNAPSHOT</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>

<dependencies>
    <dependency>
        <groupId>org.globsframework</groupId>
        <artifactId>globs-gson</artifactId>
    </dependency>
</dependencies>
```

Each module's version is a property (`globs.version`, `globs-gson.version`, `globs-protobuf.version`, …) holding
its latest **released** version. When a module is released, bump its property here.

Not listed: `globs-nats` (no release tag yet), `globs-mcp` (unpublished prototype), and the samples.
