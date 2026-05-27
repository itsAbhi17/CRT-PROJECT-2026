# CRT Training Projects

This workspace contains a collection of Java and JavaScript training projects, sample applications, and microservice demos. Each folder is a separate project or exercise.

## Folder Overview

- `Abhi_05/` - Java socket programming example with client/server code.
- `Abhi_05_socket/` - Another Java socket program example with client/server implementation.
- `Abhi_Que_3/` - Java exercise with client/server code for queue-style logic.
- `api-gateway/` - Spring Boot API gateway project.
- `demo/` - Spring Boot demo application.
- `demoCRUD/` - Spring Boot CRUD demo project.
- `Department/` - Spring Boot project for department management or service.
- `empbackend/` - Employee backend service application.
- `EmployeeService/` - Java service project for employee management.
- `frontend/` - React frontend application.
- `FullstackBackend/` - Fullstack backend Java project.
- `Micro-Service/` - Multi-module microservice workspace including:
  - `api-gateway/`
  - `Department-Service/`
  - `Employee-Service/`
  - `EurekaServer/`
- `proj/` - Java project.
- `Que_4/` - Java exercise for a calculator-like client/server application.
- `Spring/` - Spring Boot project.

## General Usage

### Java / Maven Projects

Most Java projects use Maven and include wrapper scripts.

On Windows:

```powershell
cd <project-folder>
.\mvnw clean package
.\mvnw spring-boot:run
```

On macOS/Linux:

```bash
cd <project-folder>
./mvnw clean package
./mvnw spring-boot:run
```

### Plain Java Source Folders

For folders like `Abhi_05`, `Abhi_05_socket`, `Abhi_Que_3`, and `Que_4`, use a Java compiler and runtime.

```bash
cd <project-folder>\src
javac *.java
java <MainClassName>
```

### React Frontend

For the `frontend` application:

```bash
cd frontend
npm install
npm start
```

## Notes

- Many project folders contain `src/main/java`, `src/main/resources`, and `target` directories.
- If a folder includes `mvnw` or `mvnw.cmd`, use the Maven wrapper to build and run.
- For Spring Boot applications, the main entry point is typically under `src/main/java`.

## Recommended Workflow

1. Choose the folder for the project you want to run.
2. Open that folder in your IDE.
3. Use the Maven wrapper or Java commands depending on the folder type.

---

If you want, I can also add specific run commands for each project folder in this README.
