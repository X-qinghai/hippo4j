# AGENTS.md

## Cursor Cloud specific instructions

### Project Overview
Hippo4j is a Java-based dynamic thread pool management framework (Spring Boot 2.3.2). The codebase is a Maven multi-module project targeting Java 1.8 source level.

### JDK Requirement
**Must use JDK 11** (not JDK 17/21). The bundled Lombok version (1.18.12 from Spring Boot 2.3.2 BOM) is incompatible with JDK 16+ due to module access restrictions. JDK 11 is installed at `/usr/lib/jvm/java-11-openjdk-amd64`. Always set:
```
export JAVA_HOME=/usr/lib/jvm/java-11-openjdk-amd64
export PATH=$JAVA_HOME/bin:$PATH
```

### Maven
Maven 3.9.6 is installed at `/opt/maven/apache-maven-3.9.6` with a symlink at `/usr/local/bin/mvn`. There is no `mvnw` wrapper script in the repo.

### Build
```
mvn clean install -DskipTests -Dskip.maven.gpg.plugin=true -Dskip.spotless.apply=true -Dmaven.javadoc.skip=true -Dskip.checkstyle.check=true --batch-mode
```

### Tests
```
mvn test -Dskip.maven.gpg.plugin=true -Dskip.spotless.apply=true -Dmaven.javadoc.skip=true -Dskip.checkstyle.check=true --batch-mode
```

### Lint
- **Spotless**: `mvn spotless:check --batch-mode` (note: repo has pre-existing formatting violations)
- **Checkstyle**: `mvn checkstyle:checkstyle --batch-mode`

### Running the Hippo4j Server (development mode)
The server uses H2 embedded database (no external DB needed):
```
cd threadpool/server/bootstrap
java -jar target/hippo4j-server.jar \
  --spring.profiles.active=h2 \
  --spring.datasource.url="jdbc:h2:file:/tmp/hippo4j-h2-data/h2_hippo4j_test_file;DB_CLOSE_DELAY=-1;DATABASE_TO_UPPER=false;MODE=MYSQL;" \
  --server.tomcat.basedir=/tmp/hippo4j-tomcat
```
- Port: **6691**
- Web console: `http://localhost:6691/index.html`
- Default credentials: **admin / 123456**

### Key Gotchas
- `server.tomcat.basedir` is empty in `application.properties`; when running from a JAR you **must** override it (e.g. `--server.tomcat.basedir=/tmp/hippo4j-tomcat`) or the app fails at startup.
- The `application-h2.properties` has a placeholder `{your storage address}` in the JDBC URL; override via `--spring.datasource.url` when starting with the H2 profile.
- The server JAR is at `threadpool/server/bootstrap/target/hippo4j-server.jar` after a full build.
