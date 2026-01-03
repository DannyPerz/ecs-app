# Plan de Acción - POC API con ECS Fargate + ALB

## Objetivo
Validar que ECS Fargate + ALB es más simple que Lambda + API Gateway mediante la construcción de una API REST de prueba (CRUD de usuarios) con:
- Desarrollo local con Docker
- Infraestructura como Código (Terraform)
- Deploy a AWS ECS Fargate
- Base de datos RDS PostgreSQL
- Load Balancer (ALB) con HTTPS

---

## Stack Tecnológico

### Backend
- **Node.js** con Express (simple y directo)
- **JavaScript ES6+** (vanilla JS - sin TypeScript para equipo junior)
- **Sequelize ORM** (migraciones robustas + conocido por el equipo)
- **PostgreSQL** (local y RDS)
- **ESLint + Prettier** (calidad de código sin complejidad de tipos)

### Infraestructura
- **Docker** (desarrollo local y producción)
- **Terraform** (IaC - más simple que CloudFormation)
- **AWS ECS Fargate** (sin servidores)
- **AWS ALB** (Application Load Balancer)
- **AWS RDS** (PostgreSQL)
- **AWS ECR** (Container Registry)
- **AWS Secrets Manager** (credenciales)

### DevOps
- **GitHub Actions** (CI/CD opcional para después)
- **Docker Compose** (desarrollo local)

---

## Arquitectura del Proyecto

```
ecs-app/
├── src/                          # Código fuente
│   ├── index.js                  # Entry point
│   ├── routes/                   # Rutas Express
│   │   └── users.js              # CRUD usuarios
│   ├── controllers/              # Lógica de negocio
│   │   └── userController.js
│   ├── models/                   # Modelos Sequelize
│   │   ├── index.js              # Sequelize init
│   │   └── user.js               # Modelo User
│   └── config/                   # Configuración
│       └── database.js           # Config DB
│
├── migrations/                   # Migraciones Sequelize
├── seeders/                      # Seeds de datos de prueba
│
├── terraform/                    # Infraestructura
│   ├── main.tf                   # Configuración principal
│   ├── variables.tf              # Variables
│   ├── outputs.tf                # Outputs (URL, etc)
│   ├── ecs.tf                    # ECS Cluster + Service
│   ├── alb.tf                    # Load Balancer
│   ├── rds.tf                    # Base de datos
│   └── ecr.tf                    # Container Registry
│
├── docker-compose.yml            # Desarrollo local
├── Dockerfile                    # Imagen de producción
├── .dockerignore
├── .eslintrc.js                  # Linter config
├── .prettierrc                   # Formatter config
├── package.json
├── pnpm-lock.yaml                # Lock file de pnpm
└── .env.example                  # Variables de entorno
```

---

## Fases del Proyecto

### **FASE 1: Setup Backend Local (Día 1-2)**

#### 1.1 Inicializar proyecto Node.js
```bash
pnpm init
pnpm add express cors helmet dotenv sequelize pg pg-hstore
pnpm add -D nodemon eslint prettier eslint-config-prettier eslint-plugin-prettier sequelize-cli
```

#### 1.2 Configurar ESLint + Prettier
- `.eslintrc.js` con reglas básicas (ES6+, Node.js)
- `.prettierrc` para formato consistente
- Scripts de desarrollo en `package.json`

#### 1.3 Estructura básica Express
- Server con Express
- Middleware (cors, helmet, json parser)
- Health check endpoint (`GET /health`)
- Logger básico

#### 1.4 Setup Sequelize + PostgreSQL local
```bash
pnpm exec sequelize-cli init
```
- Modelo `User` en `src/models/user.js`
- Configuración de DB en `src/config/database.js`
- Docker Compose con PostgreSQL
- Migraciones iniciales con `sequelize-cli`

#### 1.5 CRUD de Usuarios
- `GET /api/users` - Listar usuarios
- `GET /api/users/:id` - Obtener usuario
- `POST /api/users` - Crear usuario
- `PUT /api/users/:id` - Actualizar usuario
- `DELETE /api/users/:id` - Eliminar usuario

**Validación de Fase 1:**
- ✅ API corriendo en `http://localhost:3000`
- ✅ CRUD completo funcionando
- ✅ Base de datos local con Sequelize
- ✅ Postman/Thunder Client con requests de prueba
- ✅ ESLint pasando sin errores

---

### **FASE 2: Dockerización (Día 2-3)**

#### 2.1 Crear Dockerfile
- Multi-stage build (builder + runner)
- Optimizado para producción
- Node.js Alpine para imagen pequeña
- Health check incluido

#### 2.2 Docker Compose completo
```yaml
version: '3.8'
services:
  api:
    build: .
    ports:
      - "3000:3000"
    environment:
      - DATABASE_URL=postgresql://...
    depends_on:
      - db

  db:
    image: postgres:15-alpine
    environment:
      - POSTGRES_DB=usersdb
      - POSTGRES_USER=postgres
      - POSTGRES_PASSWORD=postgres
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data

volumes:
  postgres_data:
```

#### 2.3 Pruebas con Docker
- Build de imagen
- Levantar servicios con Docker Compose
- Validar endpoints

**Validación de Fase 2:**
- ✅ `docker-compose up` levanta todo
- ✅ API funciona dentro de containers
- ✅ Base de datos persiste datos
- ✅ Hot reload en desarrollo (con volumes)

---

### **FASE 3: Terraform - Setup Base AWS (Día 3-4)**

#### 3.1 Configuración inicial Terraform
```hcl
# terraform/main.tf
terraform {
  required_version = ">= 1.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }

  # Backend S3 para estado (crear después)
  # backend "s3" {
  #   bucket = "tu-bucket-terraform-state"
  #   key    = "ecs-app/terraform.tfstate"
  #   region = "us-east-1"
  # }
}

provider "aws" {
  region = var.aws_region
}
```

#### 3.2 Variables básicas
```hcl
# terraform/variables.tf
variable "aws_region" {
  default = "us-east-1"
}

variable "project_name" {
  default = "ecs-users-api"
}

variable "environment" {
  default = "dev"
}

variable "db_password" {
  description = "RDS master password"
  type        = string
  sensitive   = true
}
```

#### 3.3 VPC y Networking
- VPC con subnets públicas y privadas
- Internet Gateway
- NAT Gateway (o NAT Instance para ahorrar)
- Security Groups para ALB, ECS, RDS

#### 3.4 Outputs útiles
```hcl
# terraform/outputs.tf
output "alb_dns_name" {
  value = aws_lb.main.dns_name
}

output "ecr_repository_url" {
  value = aws_ecr_repository.app.repository_url
}

output "rds_endpoint" {
  value = aws_db_instance.main.endpoint
}
```

**Validación de Fase 3:**
- ✅ `terraform init` exitoso
- ✅ `terraform plan` muestra recursos
- ✅ VPC y networking creados
- ✅ Security Groups configurados

---

### **FASE 4: AWS ECR (Container Registry) (Día 4)**

#### 4.1 Crear repositorio ECR con Terraform
```hcl
# terraform/ecr.tf
resource "aws_ecr_repository" "app" {
  name                 = "${var.project_name}-${var.environment}"
  image_tag_mutability = "MUTABLE"

  image_scanning_configuration {
    scan_on_push = true
  }
}

resource "aws_ecr_lifecycle_policy" "app" {
  repository = aws_ecr_repository.app.name

  policy = jsonencode({
    rules = [{
      rulePriority = 1
      description  = "Keep last 5 images"
      selection = {
        tagStatus   = "any"
        countType   = "imageCountMoreThan"
        countNumber = 5
      }
      action = {
        type = "expire"
      }
    }]
  })
}
```

#### 4.2 Script para push de imagen
```bash
# scripts/push-to-ecr.sh
#!/bin/bash
AWS_REGION="us-east-1"
AWS_ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
ECR_REPO="${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com/ecs-users-api-dev"

# Login a ECR
aws ecr get-login-password --region $AWS_REGION | \
  docker login --username AWS --password-stdin $ECR_REPO

# Build
docker build -t ecs-users-api:latest .

# Tag
docker tag ecs-users-api:latest $ECR_REPO:latest
docker tag ecs-users-api:latest $ECR_REPO:$(git rev-parse --short HEAD)

# Push
docker push $ECR_REPO:latest
docker push $ECR_REPO:$(git rev-parse --short HEAD)
```

**Validación de Fase 4:**
- ✅ Repositorio ECR creado
- ✅ Imagen subida exitosamente
- ✅ ECR muestra la imagen en consola AWS

---

### **FASE 5: RDS PostgreSQL (Día 4-5)**

#### 5.1 RDS con Terraform
```hcl
# terraform/rds.tf
resource "aws_db_subnet_group" "main" {
  name       = "${var.project_name}-${var.environment}"
  subnet_ids = aws_subnet.private[*].id
}

resource "aws_db_instance" "main" {
  identifier        = "${var.project_name}-${var.environment}"
  engine            = "postgres"
  engine_version    = "15.4"
  instance_class    = "db.t3.micro"  # Free tier eligible
  allocated_storage = 20

  db_name  = "usersdb"
  username = "postgres"
  password = var.db_password

  db_subnet_group_name   = aws_db_subnet_group.main.name
  vpc_security_group_ids = [aws_security_group.rds.id]

  skip_final_snapshot = true  # Solo para dev
  publicly_accessible = false

  backup_retention_period = 7
  backup_window          = "03:00-04:00"
  maintenance_window     = "mon:04:00-mon:05:00"
}

# Security Group para RDS
resource "aws_security_group" "rds" {
  name_prefix = "${var.project_name}-rds-"
  vpc_id      = aws_vpc.main.id

  ingress {
    from_port       = 5432
    to_port         = 5432
    protocol        = "tcp"
    security_groups = [aws_security_group.ecs_tasks.id]
  }
}
```

#### 5.2 Secrets Manager para credenciales
```hcl
resource "aws_secretsmanager_secret" "db_url" {
  name = "${var.project_name}-${var.environment}-db-url"
}

resource "aws_secretsmanager_secret_version" "db_url" {
  secret_id = aws_secretsmanager_secret.db_url.id
  secret_string = jsonencode({
    DATABASE_URL = "postgresql://${aws_db_instance.main.username}:${var.db_password}@${aws_db_instance.main.endpoint}/${aws_db_instance.main.db_name}"
  })
}
```

**Validación de Fase 5:**
- ✅ RDS creado y disponible
- ✅ Conexión desde bastion o local (túnel SSH)
- ✅ Migraciones Sequelize aplicadas

---

### **FASE 6: Application Load Balancer (Día 5)**

#### 6.1 ALB con Terraform
```hcl
# terraform/alb.tf
resource "aws_lb" "main" {
  name               = "${var.project_name}-${var.environment}"
  internal           = false
  load_balancer_type = "application"
  security_groups    = [aws_security_group.alb.id]
  subnets            = aws_subnet.public[*].id

  enable_deletion_protection = false  # true en producción
}

resource "aws_lb_target_group" "app" {
  name        = "${var.project_name}-${var.environment}"
  port        = 3000
  protocol    = "HTTP"
  vpc_id      = aws_vpc.main.id
  target_type = "ip"

  health_check {
    enabled             = true
    path                = "/health"
    port                = "traffic-port"
    healthy_threshold   = 2
    unhealthy_threshold = 3
    timeout             = 5
    interval            = 30
    matcher             = "200"
  }
}

resource "aws_lb_listener" "http" {
  load_balancer_arn = aws_lb.main.arn
  port              = "80"
  protocol          = "HTTP"

  default_action {
    type             = "forward"
    target_group_arn = aws_lb_target_group.app.arn
  }
}

# Security Group para ALB
resource "aws_security_group" "alb" {
  name_prefix = "${var.project_name}-alb-"
  vpc_id      = aws_vpc.main.id

  ingress {
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  ingress {
    from_port   = 443
    to_port     = 443
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}
```

**Validación de Fase 6:**
- ✅ ALB creado y activo
- ✅ Target Group configurado
- ✅ Health checks definidos

---

### **FASE 7: ECS Fargate (Día 5-6)**

#### 7.1 ECS Cluster
```hcl
# terraform/ecs.tf
resource "aws_ecs_cluster" "main" {
  name = "${var.project_name}-${var.environment}"

  setting {
    name  = "containerInsights"
    value = "enabled"
  }
}

resource "aws_ecs_cluster_capacity_providers" "main" {
  cluster_name = aws_ecs_cluster.main.name

  capacity_providers = ["FARGATE", "FARGATE_SPOT"]

  default_capacity_provider_strategy {
    capacity_provider = "FARGATE"
    weight            = 1
    base              = 1
  }
}
```

#### 7.2 Task Definition
```hcl
resource "aws_ecs_task_definition" "app" {
  family                   = "${var.project_name}-${var.environment}"
  network_mode             = "awsvpc"
  requires_compatibilities = ["FARGATE"]
  cpu                      = "256"  # 0.25 vCPU
  memory                   = "512"  # 0.5 GB
  execution_role_arn       = aws_iam_role.ecs_execution.arn
  task_role_arn            = aws_iam_role.ecs_task.arn

  container_definitions = jsonencode([{
    name  = "app"
    image = "${aws_ecr_repository.app.repository_url}:latest"

    portMappings = [{
      containerPort = 3000
      protocol      = "tcp"
    }]

    environment = [
      { name = "NODE_ENV", value = "production" },
      { name = "PORT", value = "3000" }
    ]

    secrets = [{
      name      = "DATABASE_URL"
      valueFrom = aws_secretsmanager_secret.db_url.arn
    }]

    logConfiguration = {
      logDriver = "awslogs"
      options = {
        "awslogs-group"         = aws_cloudwatch_log_group.app.name
        "awslogs-region"        = var.aws_region
        "awslogs-stream-prefix" = "ecs"
      }
    }

    healthCheck = {
      command     = ["CMD-SHELL", "curl -f http://localhost:3000/health || exit 1"]
      interval    = 30
      timeout     = 5
      retries     = 3
      startPeriod = 60
    }
  }])
}
```

#### 7.3 ECS Service
```hcl
resource "aws_ecs_service" "app" {
  name            = "${var.project_name}-${var.environment}"
  cluster         = aws_ecs_cluster.main.id
  task_definition = aws_ecs_task_definition.app.arn
  desired_count   = 1
  launch_type     = "FARGATE"

  network_configuration {
    subnets          = aws_subnet.private[*].id
    security_groups  = [aws_security_group.ecs_tasks.id]
    assign_public_ip = false
  }

  load_balancer {
    target_group_arn = aws_lb_target_group.app.arn
    container_name   = "app"
    container_port   = 3000
  }

  depends_on = [aws_lb_listener.http]
}

# Security Group para ECS Tasks
resource "aws_security_group" "ecs_tasks" {
  name_prefix = "${var.project_name}-ecs-tasks-"
  vpc_id      = aws_vpc.main.id

  ingress {
    from_port       = 3000
    to_port         = 3000
    protocol        = "tcp"
    security_groups = [aws_security_group.alb.id]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}
```

#### 7.4 CloudWatch Logs
```hcl
resource "aws_cloudwatch_log_group" "app" {
  name              = "/ecs/${var.project_name}-${var.environment}"
  retention_in_days = 7
}
```

#### 7.5 IAM Roles
```hcl
# Execution Role (para pull de ECR, logs, secrets)
resource "aws_iam_role" "ecs_execution" {
  name = "${var.project_name}-${var.environment}-ecs-execution"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Action = "sts:AssumeRole"
      Effect = "Allow"
      Principal = {
        Service = "ecs-tasks.amazonaws.com"
      }
    }]
  })
}

resource "aws_iam_role_policy_attachment" "ecs_execution" {
  role       = aws_iam_role.ecs_execution.name
  policy_arn = "arn:aws:iam::aws:policy/service-role/AmazonECSTaskExecutionRolePolicy"
}

# Task Role (para tu aplicación)
resource "aws_iam_role" "ecs_task" {
  name = "${var.project_name}-${var.environment}-ecs-task"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Action = "sts:AssumeRole"
      Effect = "Allow"
      Principal = {
        Service = "ecs-tasks.amazonaws.com"
      }
    }]
  })
}
```

**Validación de Fase 7:**
- ✅ ECS Cluster creado
- ✅ Task ejecutándose
- ✅ Logs en CloudWatch
- ✅ Health checks pasando

---

### **FASE 8: Validación End-to-End (Día 6-7)**

#### 8.1 Pruebas desde ALB
```bash
# Obtener URL del ALB
terraform output alb_dns_name

# Probar health check
curl http://<ALB-DNS>/health

# Probar CRUD
curl http://<ALB-DNS>/api/users
curl -X POST http://<ALB-DNS>/api/users \
  -H "Content-Type: application/json" \
  -d '{"name":"Juan","email":"juan@test.com"}'
```

#### 8.2 Monitoreo
- Revisar logs en CloudWatch
- Validar métricas de ECS (CPU, memoria)
- Verificar target health en ALB

#### 8.3 Auto-scaling (opcional)
```hcl
resource "aws_appautoscaling_target" "ecs" {
  max_capacity       = 4
  min_capacity       = 1
  resource_id        = "service/${aws_ecs_cluster.main.name}/${aws_ecs_service.app.name}"
  scalable_dimension = "ecs:service:DesiredCount"
  service_namespace  = "ecs"
}

resource "aws_appautoscaling_policy" "cpu" {
  name               = "${var.project_name}-cpu-scaling"
  policy_type        = "TargetTrackingScaling"
  resource_id        = aws_appautoscaling_target.ecs.resource_id
  scalable_dimension = aws_appautoscaling_target.ecs.scalable_dimension
  service_namespace  = aws_appautoscaling_target.ecs.service_namespace

  target_tracking_scaling_policy_configuration {
    target_value       = 70.0
    predefined_metric_specification {
      predefined_metric_type = "ECSServiceAverageCPUUtilization"
    }
  }
}
```

**Validación de Fase 8:**
- ✅ API accesible públicamente
- ✅ CRUD completo funcionando
- ✅ Base de datos RDS conectada
- ✅ Logs y métricas disponibles

---

### **FASE 9: Mejoras Opcionales (Día 7+)**

#### 9.1 HTTPS con ACM
- Certificado SSL en ACM
- Listener HTTPS en ALB
- Redirección HTTP → HTTPS

#### 9.2 Custom Domain
- Route 53 Hosted Zone
- A Record apuntando a ALB

#### 9.3 CI/CD con GitHub Actions
```yaml
# .github/workflows/deploy.yml
name: Deploy to ECS

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3

      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v2
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: us-east-1

      - name: Login to ECR
        run: |
          aws ecr get-login-password | docker login --username AWS --password-stdin $ECR_REPO

      - name: Build and push
        run: |
          docker build -t $ECR_REPO:latest .
          docker push $ECR_REPO:latest

      - name: Deploy to ECS
        run: |
          aws ecs update-service --cluster ecs-users-api-dev \
            --service ecs-users-api-dev --force-new-deployment
```

#### 9.4 Bastion Host
- EC2 en subnet pública
- Para acceder a RDS con túnel SSH

#### 9.5 Monitoreo avanzado
- AWS X-Ray para tracing
- CloudWatch Dashboards
- Alarmas SNS

---

## Estimación de Tiempo

| Fase | Descripción | Tiempo Estimado |
|------|-------------|-----------------|
| 1 | Backend local + CRUD | 4-6 horas |
| 2 | Dockerización | 2-3 horas |
| 3 | Terraform base | 3-4 horas |
| 4 | ECR | 1-2 horas |
| 5 | RDS | 2-3 horas |
| 6 | ALB | 2-3 horas |
| 7 | ECS Fargate | 4-5 horas |
| 8 | Validación E2E | 2-3 horas |
| **TOTAL** | **POC funcional** | **20-29 horas (~3-4 días)** |

---

## Costos Estimados AWS

### Recursos principales (24/7):
- **ECS Fargate** (0.25 vCPU, 0.5 GB): ~$10-12/mes
- **ALB**: ~$16-20/mes
- **RDS db.t3.micro**: ~$15-20/mes (Free tier: 12 meses gratis)
- **NAT Gateway**: ~$32/mes (o ~$3/mes con NAT Instance)
- **CloudWatch Logs**: ~$1-2/mes
- **ECR**: ~$1/mes

**Total mensual**: ~$50-70/mes (sin Free Tier) o ~$20-30/mes (con Free Tier)

### Para reducir costos en DEV:
- Usar NAT Instance en lugar de NAT Gateway (-$30/mes)
- Apagar RDS fuera de horario laboral (-50% RDS)
- Usar FARGATE_SPOT (-70% Fargate)
- **Total optimizado**: ~$15-25/mes

---

## Comparación con Lambda + API Gateway

| Aspecto | Lambda + API Gateway | ECS Fargate + ALB |
|---------|---------------------|-------------------|
| **Cold Starts** | Sí (1-3 seg) | No (siempre caliente) |
| **Deploy** | 1 función = 1 deploy | 1 imagen = todo el API |
| **Logs** | Por función en CW | Centralizados stdout |
| **Testing local** | SAM/Serverless offline | Docker Compose nativo |
| **Debugging** | Complejo | Standard Node.js |
| **Múltiples devs** | Conflictos en API GW | Simple (código Express) |
| **Latencia** | Variable (cold start) | Consistente (<50ms) |
| **Complejidad** | Alta (19 Lambdas) | Baja (1 servidor) |
| **Costo base** | $0 (pago por uso) | ~$16/mes (ALB) |
| **Costo con tráfico** | Escala por request | Fijo hasta saturar |

---

## Ventajas de ECS Fargate para Startups

### ✅ Pros
1. **Velocidad de desarrollo**: Express tradicional, sin adaptar a serverless
2. **Debugging familiar**: `console.log`, debugger, profilers estándar
3. **Zero cold starts**: APIs siempre rápidas
4. **Menos vendor lock-in**: Docker funciona en cualquier lado
5. **Múltiples devs**: Workflow Git estándar, no conflictos de infra
6. **Migraciones DB**: Sequelize/TypeORM funcionan normal
7. **WebSockets**: Posible sin complicaciones (en Lambda requiere API GW v2)

### ⚠️ Contras
1. **Costo base**: ~$16/mes de ALB aunque no haya tráfico
2. **Más configuración inicial**: VPC, subnets, security groups
3. **Escalado más lento**: 30-60 seg vs Lambda instantáneo
4. **No pay-per-request**: Pagas por tiempo encendido, no por uso

---

## Cuándo usar cada uno

### Usa **ECS Fargate** si:
- ✅ API REST tradicional con múltiples endpoints
- ✅ Tráfico constante (>100 req/día)
- ✅ Necesitas WebSockets o long-polling
- ✅ Múltiples desarrolladores trabajando en paralelo
- ✅ Quieres iterar rápido sin pensar en infraestructura
- ✅ Presupuesto permite ~$50/mes en infra

### Usa **Lambda + API Gateway** si:
- ✅ Tráfico muy esporádico (<50 req/día)
- ✅ Funciones independientes sin estado compartido
- ✅ Event-driven (procesar S3, SQS, etc)
- ✅ Presupuesto muy ajustado ($0 en idle)
- ✅ Picos masivos impredecibles (>1000 req/seg)

---

## Próximos Pasos

### Ahora mismo:
1. ✅ Leer este plan completo
2. ✅ Decidir si ECS Fargate aplica para tu startup
3. ✅ Configurar AWS CLI local
4. ✅ Instalar Terraform

### Iniciar POC:
```bash
# 1. Inicializar proyecto
mkdir ecs-app && cd ecs-app
pnpm init

# 2. Instalar dependencias de producción
pnpm add express cors helmet dotenv sequelize pg pg-hstore

# 3. Instalar dependencias de desarrollo
pnpm add -D nodemon eslint prettier eslint-config-prettier eslint-plugin-prettier sequelize-cli

# 4. Inicializar Sequelize
pnpm exec sequelize-cli init

# 5. Crear estructura
mkdir -p src/{routes,controllers,models,config} terraform scripts migrations seeders
```

---

## Recursos de Aprendizaje

### Documentación oficial:
- [AWS ECS Fargate - Getting Started](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/getting-started-fargate.html)
- [Terraform AWS Provider](https://registry.terraform.io/providers/hashicorp/aws/latest/docs)
- [Sequelize Docs](https://sequelize.org/docs/v6/)
- [Express.js Guide](https://expressjs.com/en/guide/routing.html)

### Tutoriales recomendados:
- [Deploy Node.js to Fargate (AWS Blog)](https://aws.amazon.com/blogs/containers/deploy-applications-on-amazon-ecs-using-docker-compose/)
- [Terraform ECS Module](https://github.com/terraform-aws-modules/terraform-aws-ecs)

### Videos:
- "AWS ECS Fargate Tutorial" - TechWorld with Nana (YouTube)
- "Terraform + AWS" - freeCodeCamp (YouTube)

---

## Conclusión

Este POC te permitirá validar en **3-4 días** si ECS Fargate es más simple que tu setup actual de Lambda + API Gateway.

**Lo que vas a aprender:**
1. Si el desarrollo local con Docker es más rápido
2. Si Terraform es más manejable que CloudFormation
3. Si 1 deploy (imagen) es mejor que 19 deploys (Lambdas)
4. Si la latencia sin cold starts importa para tu caso de uso

**Después del POC podrás decidir:**
- ✅ Migrar tu proyecto actual si vale la pena
- ✅ Usar este stack para tu nuevo startup
- ✅ Conocer ambas arquitecturas y elegir según proyecto

---

## ¿Dudas o Ajustes?

Este plan es agnóstico a:
- ✨ Frameworks (puedes usar Fastify, Nest.js, etc)
- ✨ ORM (puedes usar TypeORM, Sequelize, etc)
- ✨ IaC (puedes usar CDK, Pulumi, etc)

La arquitectura core (Fargate + ALB + RDS) es la misma.

**¿Listo para empezar?** 🚀
