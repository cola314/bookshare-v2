# Stage 1: Build
FROM gradle:8.12-jdk21 AS builder

WORKDIR /app

# Copy gradle files first for better caching
COPY build.gradle.kts settings.gradle.kts ./
COPY gradle ./gradle

# Download dependencies (cached layer)
RUN gradle dependencies --no-daemon || true

# Copy source code
COPY src ./src

# Build application
RUN gradle bootJar --no-daemon -x test

# Stage 2: Extract the jar into layers (Spring Boot 3.3+ tools jarmode)
FROM eclipse-temurin:21-jre-alpine AS extractor
WORKDIR /builder
COPY --from=builder /app/build/libs/*.jar app.jar
RUN java -Djarmode=tools -jar app.jar extract --layers --destination extracted

# Stage 3: Runtime
FROM eclipse-temurin:21-jre-alpine

WORKDIR /app

# Create non-root user for security
RUN addgroup -g 1001 -S appgroup && \
    adduser -u 1001 -S appuser -G appgroup

# Copy layers (dependencies change less often than application code)
COPY --from=extractor --chown=appuser:appgroup /builder/extracted/dependencies/ ./
COPY --from=extractor --chown=appuser:appgroup /builder/extracted/spring-boot-loader/ ./
COPY --from=extractor --chown=appuser:appgroup /builder/extracted/snapshot-dependencies/ ./
COPY --from=extractor --chown=appuser:appgroup /builder/extracted/application/ ./

# Run the training as the runtime user (no chown -R afterwards, which would duplicate the layer)
RUN chown appuser:appgroup /app
USER appuser

# CDS training run: start the context and exit right after refresh.
# No DB is available at build time, so skip schema validation and JDBC metadata lookup.
RUN java -XX:ArchiveClassesAtExit=app.jsa \
    -Dspring.context.exit=onRefresh \
    -Dspring.profiles.active=prod \
    -Dspring.jpa.hibernate.ddl-auto=none \
    -Dspring.jpa.properties.hibernate.boot.allow_jdbc_metadata_access=false \
    -jar app.jar

# Expose port
EXPOSE 8080

# Health check
HEALTHCHECK --interval=30s --timeout=3s --start-period=60s --retries=3 \
    CMD wget --no-verbose --tries=1 --spider http://localhost:8080/api/health || exit 1

# Faster startup for a scale-to-zero friendly app (override with env if needed):
# - lazy bean initialization
# - C1 only JIT (less compile CPU during startup, smaller code cache)
ENV SPRING_MAIN_LAZY_INITIALIZATION=true \
    JAVA_TOOL_OPTIONS="-XX:TieredStopAtLevel=1"

# Run application with the CDS archive
ENTRYPOINT ["java", "-XX:SharedArchiveFile=app.jsa", "-jar", "app.jar"]
