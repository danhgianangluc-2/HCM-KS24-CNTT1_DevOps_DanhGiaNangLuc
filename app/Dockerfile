FROM gradle:8.10.2-jdk17 AS builder

WORKDIR /workspace

COPY . .

RUN sed -i 's/\r$//' gradlew && chmod +x gradlew && ./gradlew --no-daemon bootJar


FROM eclipse-temurin:17-jdk-alpine AS runtime-builder

# Giữ Java SE và các module cần cho Spring/Hibernate/TLS, bỏ công cụ và debug.
RUN jlink \
    --add-modules java.se,jdk.crypto.ec,jdk.unsupported,jdk.zipfs \
    --strip-debug \
    --no-header-files \
    --no-man-pages \
    --compress=2 \
    --output /opt/java/runtime

FROM alpine:3.24 AS runtime

ENV JAVA_HOME=/opt/java/openjdk
ENV PATH="${JAVA_HOME}/bin:${PATH}"

WORKDIR /app

RUN apk add --no-cache libstdc++ zlib ca-certificates \
    && addgroup -S shop && adduser -S -G shop shop

COPY --from=runtime-builder /opt/java/runtime /opt/java/openjdk

ARG APP_VERSION=dev
ENV APP_VERSION=${APP_VERSION}

USER shop

EXPOSE 8080

ENTRYPOINT ["java", "-jar", "/app/shoplite.jar"]

# CI: đóng gói đúng JAR đã build/test trên runner, không tải lại dependency Gradle.
FROM runtime AS release
COPY --chown=shop:shop build/libs/shoplite.jar /app/shoplite.jar

# Mặc định: vẫn build độc lập từ source cho Docker Compose và docker build local.
FROM runtime AS final
COPY --from=builder --chown=shop:shop /workspace/build/libs/shoplite.jar /app/shoplite.jar
