# Hjoz Ma3i (session reservations)

A university project for booking sessions: a JavaFX desktop app (`JavaTech-Frontend/`) talking to a Spring Boot + Hibernate + MySQL server (`SpringServer/`). Business owners create and manage sessions, and people book them.

> **Heads up:** this is a university project from back when I was learning to code. The code is very much beginner level, and I left it as it was on purpose. It's here as a record of where I started, not as an example of how I write software today.

It's especially naive on the security side: passwords are stored and checked in plain text, and there's no real session or token after login. Don't use it for anything real.

## Run it

1. Create a MySQL database and set `DB_PASSWORD` (see `SpringServer/FinalStart/demo/src/main/resources/application.properties`).
2. Start the server: `cd SpringServer/FinalStart/demo && ./mvnw spring-boot:run`
3. Open `JavaTech-Frontend` in an IDE and run `Main`.

## What I learned

Layered backends (controllers, services, repositories), JPA/Hibernate, and building a desktop UI with FXML.
