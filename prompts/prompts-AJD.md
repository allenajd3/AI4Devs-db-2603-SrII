# Prompts - Ejercicio Base de Datos

---

## Prompt 1 — Análisis del schema actual y el ERD

### Prompt

Tengo una aplicación de gestión de candidatos y procesos de selección. El backend usa **Prisma con PostgreSQL**. Te paso el schema actual y un ERD con las entidades que necesito añadir. Analiza ambos y dime:

1. Qué entidades del ERD ya existen en el schema actual
2. Qué entidades son completamente nuevas
3. Qué modelos existentes necesitan modificarse para conectar con los nuevos
4. Qué relaciones hay que crear
5. Qué mejoras de buenas prácticas (índices, normalización) detectas que faltan en el ERD

**Schema actual:**
```prisma
model Candidate {
  id              Int              @id @default(autoincrement())
  firstName       String           @db.VarChar(100)
  lastName        String           @db.VarChar(100)
  email           String           @unique @db.VarChar(255)
  phone           String?          @db.VarChar(15)
  address         String?          @db.VarChar(100)
  educations      Education[]
  workExperiences WorkExperience[]
  resumes         Resume[]
}

model Education {
  id          Int       @id @default(autoincrement())
  institution String    @db.VarChar(100)
  title       String    @db.VarChar(250)
  startDate   DateTime
  endDate     DateTime?
  candidateId Int
  candidate   Candidate @relation(fields: [candidateId], references: [id])
}

model WorkExperience {
  id          Int       @id @default(autoincrement())
  company     String    @db.VarChar(100)
  position    String    @db.VarChar(100)
  description String?   @db.VarChar(200)
  startDate   DateTime
  endDate     DateTime?
  candidateId Int
  candidate   Candidate @relation(fields: [candidateId], references: [id])
}

model Resume {
  id          Int      @id @default(autoincrement())
  filePath    String   @db.VarChar(500)
  fileType    String   @db.VarChar(50)
  uploadDate  DateTime
  candidateId Int
  candidate   Candidate @relation(fields: [candidateId], references: [id])
}
```

**ERD (Mermaid):**
```
erDiagram
    COMPANY {
        int id PK
        string name
    }
    EMPLOYEE {
        int id PK
        int company_id FK
        string name
        string email
        string role
        boolean is_active
    }
    POSITION {
        int id PK
        int company_id FK
        int interview_flow_id FK
        string title
        text description
        string status
        boolean is_visible
        string location
        text job_description
        text requirements
        text responsibilities
        numeric salary_min
        numeric salary_max
        string employment_type
        text benefits
        text company_description
        date application_deadline
        string contact_info
    }
    INTERVIEW_FLOW {
        int id PK
        string description
    }
    INTERVIEW_STEP {
        int id PK
        int interview_flow_id FK
        int interview_type_id FK
        string name
        int order_index
    }
    INTERVIEW_TYPE {
        int id PK
        string name
        text description
    }
    CANDIDATE {
        int id PK
        string firstName
        string lastName
        string email
        string phone
        string address
    }
    APPLICATION {
        int id PK
        int position_id FK
        int candidate_id FK
        date application_date
        string status
        text notes
    }
    INTERVIEW {
        int id PK
        int application_id FK
        int interview_step_id FK
        int employee_id FK
        date interview_date
        string result
        int score
        text notes
    }

    COMPANY ||--o{ EMPLOYEE : employs
    COMPANY ||--o{ POSITION : offers
    POSITION ||--|| INTERVIEW_FLOW : assigns
    INTERVIEW_FLOW ||--o{ INTERVIEW_STEP : contains
    INTERVIEW_STEP ||--|| INTERVIEW_TYPE : uses
    POSITION ||--o{ APPLICATION : receives
    CANDIDATE ||--o{ APPLICATION : submits
    APPLICATION ||--o{ INTERVIEW : has
    INTERVIEW ||--|| INTERVIEW_STEP : consists_of
    EMPLOYEE ||--o{ INTERVIEW : conducts
```

### Respuesta

Tras analizar el schema actual y el ERD, este es el diagnóstico completo:

---

#### 1. Entidades del ERD que ya existen

| Entidad ERD | Modelo Prisma actual | Estado |
|---|---|---|
| `CANDIDATE` | `Candidate` | Existe, pero incompleta — falta la relación con `Application` |

---

#### 2. Entidades completamente nuevas

Hay que crear desde cero los siguientes 8 modelos:

- `Company`
- `Employee`
- `Position`
- `InterviewFlow`
- `InterviewStep`
- `InterviewType`
- `Application`
- `Interview`

---

#### 3. Modelos existentes que necesitan modificarse

**`Candidate`** — Hay que añadirle la relación inversa con `Application`:
```prisma
applications Application[]
```

El resto de modelos actuales (`Education`, `WorkExperience`, `Resume`) no se ven afectados por el nuevo ERD.

---

#### 4. Relaciones que hay que crear

| Origen | Destino | Tipo | Clave foránea |
|---|---|---|---|
| `Company` | `Employee` | 1:N | `Employee.companyId` |
| `Company` | `Position` | 1:N | `Position.companyId` |
| `Position` | `InterviewFlow` | 1:1 | `Position.interviewFlowId` |
| `InterviewFlow` | `InterviewStep` | 1:N | `InterviewStep.interviewFlowId` |
| `InterviewStep` | `InterviewType` | N:1 | `InterviewStep.interviewTypeId` |
| `Position` | `Application` | 1:N | `Application.positionId` |
| `Candidate` | `Application` | 1:N | `Application.candidateId` |
| `Application` | `Interview` | 1:N | `Interview.applicationId` |
| `Interview` | `InterviewStep` | N:1 | `Interview.interviewStepId` |
| `Interview` | `Employee` | N:1 | `Interview.employeeId` |

---

#### 5. Mejoras de buenas prácticas no contempladas en el ERD

El ERD define la estructura funcional pero carece de optimizaciones. Estas son las que aplicaremos:

**Índices recomendados:**
- `Employee.email` → único + índice (los empleados se buscarán por email)
- `Employee.companyId` → índice (filtros por empresa)
- `Position.companyId` → índice (listados de posiciones por empresa)
- `Position.status` → índice (filtros frecuentes por estado: abierta/cerrada)
- `Application.positionId` + `Application.candidateId` → índice compuesto (evita candidaturas duplicadas y acelera búsquedas)
- `Application.status` → índice (filtros por estado del proceso)
- `Interview.applicationId` → índice (recuperar entrevistas de una candidatura)
- `InterviewStep.interviewFlowId` + `InterviewStep.orderIndex` → índice compuesto (ordenación eficiente de pasos)

**Normalización:**
- `Position.employmentType` debería ser un `enum` (`FULL_TIME`, `PART_TIME`, `CONTRACT`, `INTERNSHIP`) en lugar de `String` libre
- `Position.status` también debería ser `enum` (`DRAFT`, `OPEN`, `CLOSED`, `CANCELLED`)
- `Application.status` igual: `enum` (`PENDING`, `REVIEWING`, `INTERVIEW`, `OFFER`, `HIRED`, `REJECTED`)
- `Interview.result` igual: `enum` (`PENDING`, `PASSED`, `FAILED`)
- `Employee.role` podría ser `enum` si los roles son acotados (`ADMIN`, `RECRUITER`, `INTERVIEWER`)

**Otras mejoras:**
- Añadir `createdAt` y `updatedAt` a `Application` e `Interview` para trazabilidad
- `Application` debería tener una restricción de unicidad sobre `(positionId, candidateId)` para evitar candidaturas duplicadas
- `InterviewStep.orderIndex` debería tener una restricción de unicidad sobre `(interviewFlowId, orderIndex)` para garantizar el orden correcto del flujo

---

## Prompt 2 — Conversión del ERD a SQL con buenas prácticas

### Prompt

Basándote en el análisis anterior, genera el script SQL completo para PostgreSQL que cree todas las tablas nuevas. Ten en cuenta:

- Aplica los índices recomendados en el análisis
- Usa `ENUM` para los campos que lo requieran (`status`, `employment_type`, `result`, `role`)
- Añade las restricciones de unicidad identificadas
- Añade `created_at` y `updated_at` donde corresponda
- Usa `NUMERIC(10,2)` para los campos de salario
- No toques las tablas existentes (`candidates`, `educations`, `work_experiences`, `resumes`), salvo añadir la FK necesaria
- Incluye comentarios que expliquen cada bloque

### Respuesta

```sql
-- =============================================
-- ENUMS
-- =============================================

CREATE TYPE employee_role AS ENUM ('ADMIN', 'RECRUITER', 'INTERVIEWER');

CREATE TYPE position_status AS ENUM ('DRAFT', 'OPEN', 'CLOSED', 'CANCELLED');

CREATE TYPE employment_type AS ENUM ('FULL_TIME', 'PART_TIME', 'CONTRACT', 'INTERNSHIP');

CREATE TYPE application_status AS ENUM ('PENDING', 'REVIEWING', 'INTERVIEW', 'OFFER', 'HIRED', 'REJECTED');

CREATE TYPE interview_result AS ENUM ('PENDING', 'PASSED', 'FAILED');

-- =============================================
-- COMPANY
-- =============================================

CREATE TABLE "Company" (
    id      SERIAL PRIMARY KEY,
    name    VARCHAR(255) NOT NULL
);

-- =============================================
-- EMPLOYEE
-- =============================================

CREATE TABLE "Employee" (
    id          SERIAL PRIMARY KEY,
    company_id  INTEGER NOT NULL REFERENCES "Company"(id) ON DELETE CASCADE,
    name        VARCHAR(100) NOT NULL,
    email       VARCHAR(255) NOT NULL UNIQUE,
    role        employee_role NOT NULL DEFAULT 'INTERVIEWER',
    is_active   BOOLEAN NOT NULL DEFAULT TRUE
);

CREATE INDEX idx_employee_company_id ON "Employee"(company_id);

-- =============================================
-- INTERVIEW_FLOW
-- =============================================

CREATE TABLE "InterviewFlow" (
    id          SERIAL PRIMARY KEY,
    description VARCHAR(500) NOT NULL
);

-- =============================================
-- INTERVIEW_TYPE
-- =============================================

CREATE TABLE "InterviewType" (
    id          SERIAL PRIMARY KEY,
    name        VARCHAR(100) NOT NULL,
    description TEXT
);

-- =============================================
-- INTERVIEW_STEP
-- Orden garantizado por unicidad (flow, order_index)
-- =============================================

CREATE TABLE "InterviewStep" (
    id                  SERIAL PRIMARY KEY,
    interview_flow_id   INTEGER NOT NULL REFERENCES "InterviewFlow"(id) ON DELETE CASCADE,
    interview_type_id   INTEGER NOT NULL REFERENCES "InterviewType"(id),
    name                VARCHAR(100) NOT NULL,
    order_index         INTEGER NOT NULL,
    UNIQUE (interview_flow_id, order_index)
);

CREATE INDEX idx_interview_step_flow_order ON "InterviewStep"(interview_flow_id, order_index);

-- =============================================
-- POSITION
-- =============================================

CREATE TABLE "Position" (
    id                   SERIAL PRIMARY KEY,
    company_id           INTEGER NOT NULL REFERENCES "Company"(id) ON DELETE CASCADE,
    interview_flow_id    INTEGER NOT NULL REFERENCES "InterviewFlow"(id),
    title                VARCHAR(255) NOT NULL,
    description          TEXT,
    status               position_status NOT NULL DEFAULT 'DRAFT',
    is_visible           BOOLEAN NOT NULL DEFAULT FALSE,
    location             VARCHAR(255),
    job_description      TEXT,
    requirements         TEXT,
    responsibilities     TEXT,
    salary_min           NUMERIC(10,2),
    salary_max           NUMERIC(10,2),
    employment_type      employment_type,
    benefits             TEXT,
    company_description  TEXT,
    application_deadline DATE,
    contact_info         VARCHAR(255)
);

CREATE INDEX idx_position_company_id ON "Position"(company_id);
CREATE INDEX idx_position_status     ON "Position"(status);

-- =============================================
-- APPLICATION
-- Unicidad (position_id, candidate_id) evita candidaturas duplicadas
-- =============================================

CREATE TABLE "Application" (
    id               SERIAL PRIMARY KEY,
    position_id      INTEGER NOT NULL REFERENCES "Position"(id) ON DELETE CASCADE,
    candidate_id     INTEGER NOT NULL REFERENCES "Candidate"(id) ON DELETE CASCADE,
    application_date DATE NOT NULL DEFAULT CURRENT_DATE,
    status           application_status NOT NULL DEFAULT 'PENDING',
    notes            TEXT,
    created_at       TIMESTAMP NOT NULL DEFAULT NOW(),
    updated_at       TIMESTAMP NOT NULL DEFAULT NOW(),
    UNIQUE (position_id, candidate_id)
);

CREATE INDEX idx_application_position_id  ON "Application"(position_id);
CREATE INDEX idx_application_candidate_id ON "Application"(candidate_id);
CREATE INDEX idx_application_status       ON "Application"(status);

-- =============================================
-- INTERVIEW
-- =============================================

CREATE TABLE "Interview" (
    id                  SERIAL PRIMARY KEY,
    application_id      INTEGER NOT NULL REFERENCES "Application"(id) ON DELETE CASCADE,
    interview_step_id   INTEGER NOT NULL REFERENCES "InterviewStep"(id),
    employee_id         INTEGER NOT NULL REFERENCES "Employee"(id),
    interview_date      TIMESTAMP NOT NULL,
    result              interview_result NOT NULL DEFAULT 'PENDING',
    score               INTEGER CHECK (score BETWEEN 0 AND 10),
    notes               TEXT,
    created_at          TIMESTAMP NOT NULL DEFAULT NOW(),
    updated_at          TIMESTAMP NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_interview_application_id ON "Interview"(application_id);
```

---

## Prompt 3 — Actualización del schema.prisma

### Prompt

Usando el SQL generado y el análisis previo, actualiza el fichero `schema.prisma` completo. Requisitos:

- Mantén los modelos existentes (`Candidate`, `Education`, `WorkExperience`, `Resume`) tal como están, solo añade la relación `applications` a `Candidate`
- Añade todos los `enum` de Prisma correspondientes
- Crea los 8 nuevos modelos respetando los tipos de datos, índices (`@@index`) y restricciones de unicidad (`@@unique`)
- Usa `@db.Decimal(10,2)` para los salarios
- Añade `createdAt` y `updatedAt` con `@default(now())` y `@updatedAt` donde corresponda
- Sigue las convenciones de nomenclatura de Prisma (camelCase en campos, PascalCase en modelos)

### Respuesta

```prisma
generator client {
  provider      = "prisma-client-js"
  binaryTargets = ["native", "debian-openssl-3.0.x"]
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

enum EmployeeRole {
  ADMIN
  RECRUITER
  INTERVIEWER
}

enum PositionStatus {
  DRAFT
  OPEN
  CLOSED
  CANCELLED
}

enum EmploymentType {
  FULL_TIME
  PART_TIME
  CONTRACT
  INTERNSHIP
}

enum ApplicationStatus {
  PENDING
  REVIEWING
  INTERVIEW
  OFFER
  HIRED
  REJECTED
}

enum InterviewResult {
  PENDING
  PASSED
  FAILED
}

model Candidate {
  id              Int              @id @default(autoincrement())
  firstName       String           @db.VarChar(100)
  lastName        String           @db.VarChar(100)
  email           String           @unique @db.VarChar(255)
  phone           String?          @db.VarChar(15)
  address         String?          @db.VarChar(100)
  educations      Education[]
  workExperiences WorkExperience[]
  resumes         Resume[]
  applications    Application[]
}

model Education {
  id          Int       @id @default(autoincrement())
  institution String    @db.VarChar(100)
  title       String    @db.VarChar(250)
  startDate   DateTime
  endDate     DateTime?
  candidateId Int
  candidate   Candidate @relation(fields: [candidateId], references: [id])
}

model WorkExperience {
  id          Int       @id @default(autoincrement())
  company     String    @db.VarChar(100)
  position    String    @db.VarChar(100)
  description String?   @db.VarChar(200)
  startDate   DateTime
  endDate     DateTime?
  candidateId Int
  candidate   Candidate @relation(fields: [candidateId], references: [id])
}

model Resume {
  id          Int       @id @default(autoincrement())
  filePath    String    @db.VarChar(500)
  fileType    String    @db.VarChar(50)
  uploadDate  DateTime
  candidateId Int
  candidate   Candidate @relation(fields: [candidateId], references: [id])
}

model Company {
  id        Int        @id @default(autoincrement())
  name      String     @db.VarChar(255)
  employees Employee[]
  positions Position[]
}

model Employee {
  id        Int          @id @default(autoincrement())
  companyId Int
  name      String       @db.VarChar(100)
  email     String       @unique @db.VarChar(255)
  role      EmployeeRole @default(INTERVIEWER)
  isActive  Boolean      @default(true)
  company   Company      @relation(fields: [companyId], references: [id])
  interviews Interview[]

  @@index([companyId])
}

model InterviewFlow {
  id          Int             @id @default(autoincrement())
  description String          @db.VarChar(500)
  steps       InterviewStep[]
  positions   Position[]
}

model InterviewType {
  id          Int             @id @default(autoincrement())
  name        String          @db.VarChar(100)
  description String?
  steps       InterviewStep[]
}

model InterviewStep {
  id              Int           @id @default(autoincrement())
  interviewFlowId Int
  interviewTypeId Int
  name            String        @db.VarChar(100)
  orderIndex      Int
  interviewFlow   InterviewFlow @relation(fields: [interviewFlowId], references: [id])
  interviewType   InterviewType @relation(fields: [interviewTypeId], references: [id])
  interviews      Interview[]

  @@unique([interviewFlowId, orderIndex])
  @@index([interviewFlowId, orderIndex])
}

model Position {
  id                  Int             @id @default(autoincrement())
  companyId           Int
  interviewFlowId     Int
  title               String          @db.VarChar(255)
  description         String?
  status              PositionStatus  @default(DRAFT)
  isVisible           Boolean         @default(false)
  location            String?         @db.VarChar(255)
  jobDescription      String?
  requirements        String?
  responsibilities    String?
  salaryMin           Decimal?        @db.Decimal(10, 2)
  salaryMax           Decimal?        @db.Decimal(10, 2)
  employmentType      EmploymentType?
  benefits            String?
  companyDescription  String?
  applicationDeadline DateTime?       @db.Date
  contactInfo         String?         @db.VarChar(255)
  company             Company         @relation(fields: [companyId], references: [id])
  interviewFlow       InterviewFlow   @relation(fields: [interviewFlowId], references: [id])
  applications        Application[]

  @@index([companyId])
  @@index([status])
}

model Application {
  id              Int               @id @default(autoincrement())
  positionId      Int
  candidateId     Int
  applicationDate DateTime          @default(now()) @db.Date
  status          ApplicationStatus @default(PENDING)
  notes           String?
  createdAt       DateTime          @default(now())
  updatedAt       DateTime          @updatedAt
  position        Position          @relation(fields: [positionId], references: [id])
  candidate       Candidate         @relation(fields: [candidateId], references: [id])
  interviews      Interview[]

  @@unique([positionId, candidateId])
  @@index([positionId])
  @@index([candidateId])
  @@index([status])
}

model Interview {
  id              Int             @id @default(autoincrement())
  applicationId   Int
  interviewStepId Int
  employeeId      Int
  interviewDate   DateTime
  result          InterviewResult @default(PENDING)
  score           Int?
  notes           String?
  createdAt       DateTime        @default(now())
  updatedAt       DateTime        @updatedAt
  application     Application     @relation(fields: [applicationId], references: [id])
  interviewStep   InterviewStep   @relation(fields: [interviewStepId], references: [id])
  employee        Employee        @relation(fields: [employeeId], references: [id])

  @@index([applicationId])
}
```

---

## Prompt 4 — Generación del fichero de migración SQL

### Prompt

Tengo el `schema.prisma` actualizado pero no puedo ejecutar `prisma migrate dev` en este momento porque no tengo la base de datos levantada. Necesito que me generes manualmente el fichero `.sql` de migración que Prisma habría generado, para incluirlo en el repositorio como entregable. El fichero debe:

- Estar listo para ejecutarse directamente en PostgreSQL
- Reflejar exactamente lo que está en el `schema.prisma` actualizado
- Seguir la convención de nombres de Prisma para la migración: carpeta `YYYYMMDDHHMMSS_add_recruitment_tables` dentro de `backend/prisma/migrations`
- No incluir las tablas que ya existían (`Candidate`, `Education`, `WorkExperience`, `Resume`)

### Respuesta

La carpeta de migración sería `20240101120000_add_recruitment_tables` y el fichero `migration.sql` tendría este contenido:

```sql
-- CreateEnum
CREATE TYPE "EmployeeRole" AS ENUM ('ADMIN', 'RECRUITER', 'INTERVIEWER');

-- CreateEnum
CREATE TYPE "PositionStatus" AS ENUM ('DRAFT', 'OPEN', 'CLOSED', 'CANCELLED');

-- CreateEnum
CREATE TYPE "EmploymentType" AS ENUM ('FULL_TIME', 'PART_TIME', 'CONTRACT', 'INTERNSHIP');

-- CreateEnum
CREATE TYPE "ApplicationStatus" AS ENUM ('PENDING', 'REVIEWING', 'INTERVIEW', 'OFFER', 'HIRED', 'REJECTED');

-- CreateEnum
CREATE TYPE "InterviewResult" AS ENUM ('PENDING', 'PASSED', 'FAILED');

-- CreateTable
CREATE TABLE "Company" (
    "id"   SERIAL NOT NULL,
    "name" VARCHAR(255) NOT NULL,
    CONSTRAINT "Company_pkey" PRIMARY KEY ("id")
);

-- CreateTable
CREATE TABLE "Employee" (
    "id"        SERIAL NOT NULL,
    "companyId" INTEGER NOT NULL,
    "name"      VARCHAR(100) NOT NULL,
    "email"     VARCHAR(255) NOT NULL,
    "role"      "EmployeeRole" NOT NULL DEFAULT 'INTERVIEWER',
    "isActive"  BOOLEAN NOT NULL DEFAULT true,
    CONSTRAINT "Employee_pkey" PRIMARY KEY ("id")
);

-- CreateTable
CREATE TABLE "InterviewFlow" (
    "id"          SERIAL NOT NULL,
    "description" VARCHAR(500) NOT NULL,
    CONSTRAINT "InterviewFlow_pkey" PRIMARY KEY ("id")
);

-- CreateTable
CREATE TABLE "InterviewType" (
    "id"          SERIAL NOT NULL,
    "name"        VARCHAR(100) NOT NULL,
    "description" TEXT,
    CONSTRAINT "InterviewType_pkey" PRIMARY KEY ("id")
);

-- CreateTable
CREATE TABLE "InterviewStep" (
    "id"              SERIAL NOT NULL,
    "interviewFlowId" INTEGER NOT NULL,
    "interviewTypeId" INTEGER NOT NULL,
    "name"            VARCHAR(100) NOT NULL,
    "orderIndex"      INTEGER NOT NULL,
    CONSTRAINT "InterviewStep_pkey" PRIMARY KEY ("id")
);

-- CreateTable
CREATE TABLE "Position" (
    "id"                  SERIAL NOT NULL,
    "companyId"           INTEGER NOT NULL,
    "interviewFlowId"     INTEGER NOT NULL,
    "title"               VARCHAR(255) NOT NULL,
    "description"         TEXT,
    "status"              "PositionStatus" NOT NULL DEFAULT 'DRAFT',
    "isVisible"           BOOLEAN NOT NULL DEFAULT false,
    "location"            VARCHAR(255),
    "jobDescription"      TEXT,
    "requirements"        TEXT,
    "responsibilities"    TEXT,
    "salaryMin"           DECIMAL(10,2),
    "salaryMax"           DECIMAL(10,2),
    "employmentType"      "EmploymentType",
    "benefits"            TEXT,
    "companyDescription"  TEXT,
    "applicationDeadline" DATE,
    "contactInfo"         VARCHAR(255),
    CONSTRAINT "Position_pkey" PRIMARY KEY ("id")
);

-- CreateTable
CREATE TABLE "Application" (
    "id"              SERIAL NOT NULL,
    "positionId"      INTEGER NOT NULL,
    "candidateId"     INTEGER NOT NULL,
    "applicationDate" DATE NOT NULL DEFAULT CURRENT_DATE,
    "status"          "ApplicationStatus" NOT NULL DEFAULT 'PENDING',
    "notes"           TEXT,
    "createdAt"       TIMESTAMP(3) NOT NULL DEFAULT CURRENT_TIMESTAMP,
    "updatedAt"       TIMESTAMP(3) NOT NULL,
    CONSTRAINT "Application_pkey" PRIMARY KEY ("id")
);

-- CreateTable
CREATE TABLE "Interview" (
    "id"              SERIAL NOT NULL,
    "applicationId"   INTEGER NOT NULL,
    "interviewStepId" INTEGER NOT NULL,
    "employeeId"      INTEGER NOT NULL,
    "interviewDate"   TIMESTAMP(3) NOT NULL,
    "result"          "InterviewResult" NOT NULL DEFAULT 'PENDING',
    "score"           INTEGER,
    "notes"           TEXT,
    "createdAt"       TIMESTAMP(3) NOT NULL DEFAULT CURRENT_TIMESTAMP,
    "updatedAt"       TIMESTAMP(3) NOT NULL,
    CONSTRAINT "Interview_pkey" PRIMARY KEY ("id")
);

-- CreateIndex
CREATE UNIQUE INDEX "Employee_email_key" ON "Employee"("email");
CREATE INDEX "Employee_companyId_idx" ON "Employee"("companyId");

-- CreateIndex
CREATE UNIQUE INDEX "InterviewStep_interviewFlowId_orderIndex_key" ON "InterviewStep"("interviewFlowId", "orderIndex");
CREATE INDEX "InterviewStep_interviewFlowId_orderIndex_idx" ON "InterviewStep"("interviewFlowId", "orderIndex");

-- CreateIndex
CREATE INDEX "Position_companyId_idx" ON "Position"("companyId");
CREATE INDEX "Position_status_idx" ON "Position"("status");

-- CreateIndex
CREATE UNIQUE INDEX "Application_positionId_candidateId_key" ON "Application"("positionId", "candidateId");
CREATE INDEX "Application_positionId_idx" ON "Application"("positionId");
CREATE INDEX "Application_candidateId_idx" ON "Application"("candidateId");
CREATE INDEX "Application_status_idx" ON "Application"("status");

-- CreateIndex
CREATE INDEX "Interview_applicationId_idx" ON "Interview"("applicationId");

-- AddForeignKey
ALTER TABLE "Employee" ADD CONSTRAINT "Employee_companyId_fkey"
    FOREIGN KEY ("companyId") REFERENCES "Company"("id") ON DELETE CASCADE ON UPDATE CASCADE;

-- AddForeignKey
ALTER TABLE "InterviewStep" ADD CONSTRAINT "InterviewStep_interviewFlowId_fkey"
    FOREIGN KEY ("interviewFlowId") REFERENCES "InterviewFlow"("id") ON DELETE CASCADE ON UPDATE CASCADE;

-- AddForeignKey
ALTER TABLE "InterviewStep" ADD CONSTRAINT "InterviewStep_interviewTypeId_fkey"
    FOREIGN KEY ("interviewTypeId") REFERENCES "InterviewType"("id") ON DELETE RESTRICT ON UPDATE CASCADE;

-- AddForeignKey
ALTER TABLE "Position" ADD CONSTRAINT "Position_companyId_fkey"
    FOREIGN KEY ("companyId") REFERENCES "Company"("id") ON DELETE CASCADE ON UPDATE CASCADE;

-- AddForeignKey
ALTER TABLE "Position" ADD CONSTRAINT "Position_interviewFlowId_fkey"
    FOREIGN KEY ("interviewFlowId") REFERENCES "InterviewFlow"("id") ON DELETE RESTRICT ON UPDATE CASCADE;

-- AddForeignKey
ALTER TABLE "Application" ADD CONSTRAINT "Application_positionId_fkey"
    FOREIGN KEY ("positionId") REFERENCES "Position"("id") ON DELETE CASCADE ON UPDATE CASCADE;

-- AddForeignKey
ALTER TABLE "Application" ADD CONSTRAINT "Application_candidateId_fkey"
    FOREIGN KEY ("candidateId") REFERENCES "Candidate"("id") ON DELETE CASCADE ON UPDATE CASCADE;

-- AddForeignKey
ALTER TABLE "Interview" ADD CONSTRAINT "Interview_applicationId_fkey"
    FOREIGN KEY ("applicationId") REFERENCES "Application"("id") ON DELETE CASCADE ON UPDATE CASCADE;

-- AddForeignKey
ALTER TABLE "Interview" ADD CONSTRAINT "Interview_interviewStepId_fkey"
    FOREIGN KEY ("interviewStepId") REFERENCES "InterviewStep"("id") ON DELETE RESTRICT ON UPDATE CASCADE;

-- AddForeignKey
ALTER TABLE "Interview" ADD CONSTRAINT "Interview_employeeId_fkey"
    FOREIGN KEY ("employeeId") REFERENCES "Employee"("id") ON DELETE RESTRICT ON UPDATE CASCADE;
```
