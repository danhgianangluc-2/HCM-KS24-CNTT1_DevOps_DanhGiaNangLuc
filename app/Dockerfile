FROM gradle:8.10.2-jdk17 AS builder

WORKDIR /workspace

COPY . .

RUN sed -i 's/\r$//' gradlew && chmod +x gradlew && ./gradlew --no-daemon bootJar


FROM eclipse-temurin:17-jre-alpine

WORKDIR /app

RUN addgroup -S shop && adduser -S -G shop shop

COPY --from=builder /workspace/build/libs/shoplite.jar /app/shoplite.jar

ARG APP_VERSION=dev
ENV APP_VERSION=${APP_VERSION}

USER shop

EXPOSE 8080

ENTRYPOINT ["java", "-jar", "/app/shoplite.jar"]