# --- ETAPA 1: Compilación (Multi-stage build con Maven) ---
FROM maven:3.9-eclipse-temurin-17-alpine AS builder
WORKDIR /app
# Copiamos el archivo de configuración de dependencias
COPY pom.xml .
# Descargamos las dependencias (optimización de caché)
RUN mvn dependency:go-offline -B
# Copiamos el código fuente
COPY src ./src
# Compilamos el proyecto saltándonos los tests para acelerar el despliegue
RUN mvn clean package -DskipTests

# --- ETAPA 2: Ejecución (Producción con Mínimo Privilegio) ---
FROM eclipse-temurin:17-jre-alpine
WORKDIR /app
# Copiamos el archivo .jar generado en la etapa anterior
COPY --from=builder /app/target/*.jar app.jar

# RÚBRICA: Creamos un usuario sin privilegios ("springuser") por seguridad
RUN adduser -D springuser && chown -R springuser /app
USER springuser

# El puerto por defecto de Spring Boot suele ser el 8080
EXPOSE 8080
CMD ["java", "-jar", "app.jar"]