# Build stage
FROM maven:3.9.6-eclipse-temurin-17 AS build
WORKDIR /app

# Copy the pom.xml and source code
COPY pom.xml .
COPY src ./src

# Build the application using maven
RUN mvn clean install -DskipTests

# Run stage
FROM eclipse-temurin:17-jdk
WORKDIR /app

# Copy the built JAR from the build stage
COPY --from=build /app/target/*.jar app.jar

# Expose the port (Render will override this via the PORT environment variable)
EXPOSE 8080

# Run the application
CMD ["java", "-jar", "app.jar"]
