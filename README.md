# Cloud-Native AWS Ecosystem: Microservices, Serverless & IaC 🚀

Este proyecto representa una arquitectura completa desplegada en **AWS**, integrando microservicios en contenedores, funciones serverless políglotas y una sólida base de **Infraestructura como Código (IaC)**. El objetivo principal fue construir un sistema escalable, seguro y altamente disponible. Este proyecto forma parte del reto 2 de Pragma

## 🔗 Repositorios del Proyecto
* **Backend Java (Spring Boot 3):** [https://github.com/AlessandroDani/person-deploy]
* **Backend JavaScript (Node.js):** [https://github.com/AlessandroDani/person-serverless]

## 🏗️ Arquitectura General
El ecosistema se divide en dos grandes bloques gestionados por un único punto de entrada: **Amazon API Gateway**.

1.  **Cómputo en Contenedores:** API de gestión de personas desplegada en **Amazon ECS (Fargate)** con persistencia en **RDS**.
2.  **Ecosistema Serverless:** CRUD de usuarios utilizando **AWS Lambda (Node.js & Java)** con persistencia en **DynamoDB** y arquitectura dirigida por eventos (SQS/SNS).

## 📦 1. Microservicios y Contenedores (ECS & Docker)

Se implementó un flujo de empaquetado y despliegue continuo utilizando **Amazon ECR** como registro de imágenes.

> El código de la API con **RDS** (HU 1-6) está en el tag [`v1.0`](https://github.com/AlessandroDani/person-deploy/tree/v1.0) de `person-deploy`. Desde la HU 8, `main` contiene la versión con **DynamoDB** que también corre en Lambda.

### Dockerización
```dockerfile
FROM public.ecr.aws/docker/library/eclipse-temurin:17-jre
WORKDIR /app
RUN useradd --system --uid 1001 app
# Jar generado por bootJar (./gradlew bootJar)
COPY build/libs/person-api.jar app.jar
USER app
EXPOSE 8080
ENTRYPOINT ["java", "-XX:MaxRAMPercentage=75", "-jar", "app.jar"]
```
### 🚀 Procedimiento de Despliegue (ECS)
Estos son los comandos manuales para actualizar el microservicio en ECR:

1. **Login en ECR:** Autentica Docker con tu registro de AWS.
```bash
aws ecr get-login-password --region us-east-2 | docker login --username AWS --password-stdin [ACCOUNT_ID].dkr.ecr.us-east-2.amazonaws.com
```

2. **Build de la imagen:** Construye la imagen localmente.
```bash
docker build -t pragma-api-alessandro .
```

3. **Tagging:** Etiqueta la imagen para vincularla al repositorio remoto.
```bash
docker tag pragma-api-alessandro:latest [ACCOUNT_ID].dkr.ecr.us-east-2.amazonaws.com/pragma-api-alessandro:latest
```

4. **Push:** Sube la imagen a Amazon ECR.
```bash
docker push [ACCOUNT_ID].dkr.ecr.us-east-2.amazonaws.com/pragma-api-alessandro:latest
```

## ⚡ 2. Ecosistema Serverless (Poliglotismo)

Implementación de una arquitectura **Serverless Políglota** utilizando el **Serverless Framework** (IaC) para la orquestación.

- **4 lambdas, una por endpoint, detrás de un solo API Gateway:**
  - **Node.js 22:** `getUsers` (GET) y `postUsers` (POST).
  - **Java 17 (Spring Boot 3):** `updateUser` (PUT) y `deleteUser` (DELETE), con el adaptador `aws-serverless-java-container`. Comparten el mismo jar.
- **Persistencia NoSQL:** Aprovisionamiento de **DynamoDB** con escalado automático (**Pay-Per-Request**). El PUT usa `UpdateItem` con la condición `attribute_exists(id)` (404 si no existe) y el DELETE responde 404 si no había nada que borrar.
- **Mínimo privilegio:** cada lambda tiene su propio rol IAM con solo las acciones que necesita sobre el ARN exacto de la tabla, la cola o el tema. La tabla solo es accesible desde las 4 lambdas del CRUD; solo `postUsers` puede escribir en la cola y solo `emailWorker` puede publicar en el tema.

## 🔐 3. Seguridad y Gestión de Configuración

### Autenticación con AWS Cognito

Rutas protegidas mediante **JWT Authorizers** en API Gateway.

- **User Pools:** Configurados con flujo `USER_PASSWORD_AUTH`.
- **Seguridad:** Los endpoints no son accesibles sin un token Bearer válido.

### Gestión de Secretos (Zero Hardcoding)

Se eliminaron todas las credenciales del código fuente:

- **AWS Secrets Manager:** Almacena la contraseña de la base de datos RDS.
- **SSM Parameter Store:** Almacena la URL de conexión (`db_url`).
- **Inyección en Runtime:** ECS inyecta estos valores como variables de entorno al iniciar el contenedor.
## 📡 4. Mensajería y Observabilidad

### Arquitectura Dirigida por Eventos (EDA)

- **Amazon SQS:** Cola para desacoplar el registro de usuarios. Garantiza que el sistema responda rápido aunque el proceso de notificación sea lento.
- **Amazon SNS:** Sistema Pub/Sub que dispara el envío de correos electrónicos al procesar mensajes de la cola SQS.
- **Fallos:** el worker reporta solo los mensajes que fallaron (`ReportBatchItemFailures`), así no se reenvían correos ya enviados. Tras 5 intentos el mensaje pasa a una **DLQ**. Si no se puede encolar el correo, `postUsers` revierte el registro del usuario.

### Monitoreo (CloudWatch)

- **Metric Filters:** Se configuraron filtros para contar ocurrencias de errores `5XX` (Server Error) y `4XX` (Auth Error).
- **Alarmas:** Si los errores superan el umbral definido, CloudWatch dispara una alerta a SNS para notificar al equipo de ingeniería.

## 📜 6. CloudFormation (IaC Nativo)

Desarrollo de templates en **YAML** puro para demostrar el dominio de funciones intrínsecas sin frameworks externos:

- **`!Ref`**: Referencia dinámica a recursos (ej. ID de Tabla DynamoDB).
- **`!GetAtt`**: Extracción de atributos complejos (ej. ARN de un IAM Role).
- **`!Sub`**: Construcción de cadenas dinámicas para garantizar portabilidad entre regiones (`arn:aws:apigateway:${AWS::Region}:...`).
### 🚀 Comandos Adicionales

- **Compilar Java (Fat JAR para Lambda):** `./gradlew clean test shadowJar` (en `person-deploy`)
- **Tests de las lambdas de Node:** `npm test` (en `person-serverless`)
- **Desplegar Stack Serverless:** `npx serverless deploy`
- **Eliminar Stack Serverless:** `npx serverless remove`
- **Desplegar con CloudFormation puro:** subir `bucket.zip` (Node) y `final-build-v1.jar` (Java) a un bucket S3 y luego:
  ```bash
  aws cloudformation deploy --template-file template.yaml --stack-name users-cf \
    --capabilities CAPABILITY_IAM \
    --parameter-overrides NotificationEmail=<correo> ArtifactsBucket=<bucket>
  ```
