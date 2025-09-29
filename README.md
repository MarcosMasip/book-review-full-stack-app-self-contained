# Book Review – Full-Stack App (Spring Boot + Angular)

A simple and clean full-stack app to create, list, update, and delete book reviews.

- Backend: Spring Boot 3, JPA/Hibernate, MySQL
- Frontend: Angular 18, Angular Material, Bootstrap 5

This README provides a step-by-step guide (with expected outcomes) for macOS, Windows, and Linux—using Docker or a native MySQL—so you can run the project without surprises.

## Project Structure

```
book-review-full-stack-app-self-contained/
├─ book-review-app-backend/        # Spring Boot REST API (port 8080)
└─ book-review-app-frontend/       # Angular app (port 4200)
```

Backend base URL: `http://localhost:8080`

Frontend base URL: `http://localhost:4200`

The frontend calls these REST endpoints:
- GET  `/api/v1/bookreviews/getallreviews`
- GET  `/api/v1/bookreviews/getreview/{id}`
- POST `/api/v1/bookreviews/savereview`
- PUT  `/api/v1/bookreviews/updatereview/{id}`
- DELETE `/api/v1/bookreviews/deletereview/{id}`

## Prerequisites

Pick the path that fits you. Docker is recommended to avoid local DB setup.

- Java: JDK 17 or JDK 21 (required for Spring Boot 3.x)
	- macOS: `usr/libexec/java_home -V` to inspect installed JDKs
	- Windows: install Temurin 17/21 (Adoptium) and set JAVA_HOME
	- Linux: install OpenJDK 17/21 via your package manager
- Node.js: v18.19+ or v20+ (required for Angular 18)
- npm: 9+ (bundled with Node) or pnpm/yarn if you prefer
- MySQL 8.x (either via Docker or installed locally)
- Git

Optional but useful:
- Docker Desktop (macOS/Windows) or Docker Engine (Linux)

## Quick Start (Recommended: Docker for MySQL)

You’ll run MySQL in Docker on host port 3307 so it won’t clash with any existing local instance.

### 1) Clone and enter the repo

```bash
git clone https://github.com/MarcosMasip/book-review-full-stack-app-self-contained.git
cd book-review-full-stack-app-self-contained
```
Expected:
- Repo is cloned and you are in the project root.

### 2) Start MySQL in Docker (port 3307)

macOS/Linux/PowerShell:
```bash
docker run -d --name mysql-bookreview -p 3307:3306 \
	-e MYSQL_ROOT_PASSWORD=1234 \
	-e MYSQL_DATABASE=bookreview \
	mysql:8.0
```
Windows CMD (no line continuations):
```cmd
docker run -d --name mysql-bookreview -p 3307:3306 -e MYSQL_ROOT_PASSWORD=1234 -e MYSQL_DATABASE=bookreview mysql:8.0
```
Expected:
- Prints a container ID; DB ready within ~15–30s.

Optional readiness check:
```bash
docker logs -f --tail=50 mysql-bookreview
```
Expected:
- Ends with "ready for connections". Press Ctrl+C to stop following.

### 3) Run the Spring Boot backend (port 8080)

macOS/Linux:
```bash
cd book-review-app-backend
# Ensure a compatible JDK is used (17 or 21). Example for JDK 21 on macOS:
export JAVA_HOME=$(/usr/libexec/java_home -v 21) 2>/dev/null || true
./mvnw -DskipTests clean compile
```
Windows PowerShell:
```powershell
cd book-review-app-backend
# Make sure JAVA_HOME points to JDK 17 or 21
.\n+mvnw.cmd -DskipTests clean compile
```
Expected:
- Ends with "BUILD SUCCESS".

Run the app, pointing it to the Docker MySQL on port 3307:

macOS/Linux:
```bash
./mvnw -DskipTests spring-boot:run \
	-Dspring-boot.run.jvmArguments="-Dspring.datasource.url=jdbc:mysql://localhost:3307/bookreview?createDatabaseIfNotExist=true -Dspring.datasource.username=root -Dspring.datasource.password=1234"
```
Windows PowerShell:
```powershell
.\n+mvnw.cmd -DskipTests spring-boot:run ^
	-Dspring-boot.run.jvmArguments="-Dspring.datasource.url=jdbc:mysql://localhost:3307/bookreview?createDatabaseIfNotExist=true -Dspring.datasource.username=root -Dspring.datasource.password=1234"
```
Expected:
- Hibernate auto-creates/updates tables.
- Logs show: "Tomcat started on port(s): 8080" and "Started BookreviewApplication".

Smoke test (any shell):
```bash
curl -i http://localhost:8080/api/v1/bookreviews/getallreviews
```
Expected (fresh DB):
- HTTP/1.1 404 with `{"code":"404","message":"No Reviews Found","content":null}`

### 4) Run the Angular frontend (port 4200)

macOS/Linux/Windows:
```bash
cd ../book-review-app-frontend
npm install
npm start
```
Expected:
- "✔ Compiled successfully." and "Local: http://localhost:4200/".

Open the app:
```bash
# macOS
open http://localhost:4200/
# Windows
start http://localhost:4200/
# Linux (GNOME)
xdg-open http://localhost:4200/
```
Expected:
- App loads in your browser; you can add, update, delete, and filter reviews.

## Alternative: Use Your Local MySQL (No Docker)

If you have MySQL 8.x running locally, configure credentials to match the app, or override them at runtime.

1) Ensure MySQL is running and reachable on port 3306.
2) Create the database and user (replace password if you prefer):

```sql
CREATE DATABASE IF NOT EXISTS bookreview;
ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY '1234';
FLUSH PRIVILEGES;
```

3) Start the backend using your local DB:

macOS/Linux:
```bash
cd book-review-app-backend
export JAVA_HOME=$(/usr/libexec/java_home -v 21) 2>/dev/null || true
./mvnw -DskipTests spring-boot:run \
	-Dspring-boot.run.jvmArguments="-Dspring.datasource.url=jdbc:mysql://localhost:3306/bookreview?createDatabaseIfNotExist=true -Dspring.datasource.username=root -Dspring.datasource.password=1234"
```
Windows PowerShell:
```powershell
cd book-review-app-backend
.
mvnw.cmd -DskipTests spring-boot:run ^
	-Dspring-boot.run.jvmArguments="-Dspring.datasource.url=jdbc:mysql://localhost:3306/bookreview?createDatabaseIfNotExist=true -Dspring.datasource.username=root -Dspring.datasource.password=1234"
```

Then run the Angular frontend as in the quick start.

## Cleanup and Teardown (Remove Containers, Data, and Local Artifacts)

When you’re done, here are safe ways to stop and remove everything—both Docker-based and local installs.

### A) Docker MySQL cleanup

- Stop and remove the container (this also removes its data because we didn’t mount a volume):

macOS/Linux/Windows:
```bash
docker stop mysql-bookreview
docker rm mysql-bookreview
```
Expected:
- It stops and removes the container. If it’s already gone, Docker will say it can’t find it—safe to ignore.

- Optional: remove the image if you don’t need it anymore (may fail if used by other containers):
```bash
docker rmi mysql:8.0
```

- Optional: prune unused Docker resources (dangling images/containers/networks). Warning: this removes unused items globally.
```bash
docker system prune -f
# Add -a to also remove all unused images (not just dangling):
# docker system prune -af
```

- Reset DB but keep the container running:
```bash
docker exec -i mysql-bookreview \
	mysql -uroot -p1234 -e "DROP DATABASE IF EXISTS bookreview; CREATE DATABASE bookreview;"
```
Expected:
- The `bookreview` database is dropped and recreated empty.

Note: If you used a different host port (e.g., `-p 3308:3306`) or a different container name, adjust commands accordingly.

### B) Local MySQL cleanup (no Docker)

- Drop the database (data removal only):

macOS/Linux:
```bash
mysql -u root -p -e "DROP DATABASE IF EXISTS bookreview;"
```

Windows PowerShell/CMD:
```cmd
mysql -u root -p -e "DROP DATABASE IF EXISTS bookreview;"
```

- Stop the MySQL service (if you started it just for this project):
	- macOS (Homebrew):
		```bash
		brew services stop mysql
		```
	- Linux (systemd):
		```bash
		sudo systemctl stop mysql || sudo systemctl stop mysqld
		```
	- Windows (Services):
		- Open “Services”, find “MySQL80”, right-click → Stop
		- Or command-line:
			```cmd
			net stop MySQL80
			```

- Optional: reset the root password back or remove test users if you created any.

### C) Stop dev servers and remove local build artifacts

- Backend (Spring Boot):
	- Stop with Ctrl+C where it’s running.
	- Remove build artifacts:
		```bash
		cd book-review-app-backend
		./mvnw clean
		```
		Windows:
		```powershell
		cd book-review-app-backend
		.\mvnw.cmd clean
		```

- Frontend (Angular):
	- Stop with Ctrl+C where it’s running.
	- Remove node_modules and lockfile (optional):
		```bash
		cd book-review-app-frontend
		rm -rf node_modules package-lock.json
		npm cache verify
		```
		Windows PowerShell:
		```powershell
		cd book-review-app-frontend
		rmdir /s /q node_modules
		del /f /q package-lock.json
		npm cache verify
		```

- Free busy ports (if processes got stuck):
	- macOS/Linux (find and kill 8080 or 4200):
		```bash
		lsof -i :8080
		kill -9 <PID>
		lsof -i :4200
		kill -9 <PID>
		```
	- Windows:
		```cmd
		netstat -ano | findstr :8080
		taskkill /PID <PID> /F
		netstat -ano | findstr :4200
		taskkill /PID <PID> /F
		```

## Common Issues & Fixes

- Permission denied: `./mvnw`
	- Fix: `chmod +x mvnw` (macOS/Linux). On Windows, use `mvnw.cmd`.

- Lombok compile error on JDK 25 (TypeTag UNKNOWN)
	- Use JDK 17 or 21 (`JAVA_HOME`), then `./mvnw clean compile`.

- Port conflicts
	- MySQL already on 3306: Docker path maps container 3306 to host 3307. If 3307 is taken, pick `-p 3308:3306` and update the JDBC URL.
	- Backend port 8080 taken: change `server.port=8081` in `book-review-app-backend/src/main/resources/application.properties` (or pass `-Dserver.port=8081`).

- Access denied for MySQL root
	- Ensure the password matches (`1234` in these examples) or update the `-Dspring.datasource.password` passed to the backend.

- Angular install/build issues
	- Ensure Node v18.19+ or v20+: `node -v`
	- Clear cache: `npm cache verify`
	- Reinstall: `rm -rf node_modules package-lock.json && npm install`

## Tech Stack

- Spring Boot 3.4, Spring Data JPA, Hibernate
- MySQL 8
- Angular 18, Angular Material, Bootstrap 5
- ModelMapper, Lombok

## Screenshots

Add new Review
![image](https://github.com/user-attachments/assets/30cb213c-3f73-4f2c-8ee0-0934bc290a4f)

Update Review
![image](https://github.com/user-attachments/assets/77d073f1-dc83-4d75-95d3-5e71318bc4bd)

Search by Rating
![image](https://github.com/user-attachments/assets/7e02d24b-4572-4240-92c4-9aedaa50dd5d)

![image](https://github.com/user-attachments/assets/0660dd2e-93bf-46dd-a23c-55260ee4f17c)

## License and Attribution

MIT License. If you use the design largely unmodified, please credit the original designer.

Author (original design): **Hiron Kanishka**
- GitHub: [@hironkanishka](https://linkedin.com/in/hiron-kanishka)
- LinkedIn: [Hiron Kanishka](https://www.linkedin.com/in/hiron-kanishka/)

## Contributing

Contributions are welcome! Please open an issue or PR for improvements, bug fixes, or new features.

## Support

Give a ⭐️ if you find this project helpful.
