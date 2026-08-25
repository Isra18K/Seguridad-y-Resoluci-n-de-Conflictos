# Laboratorio: Seguridad y Resolución de Conflictos en Git

Este repositorio documenta la configuración de un entorno de pruebas para la resolución de conflictos y auditoría de seguridad en Git, desarrollado como práctica universitaria.

## Descripción del Escenario

Se configuró un repositorio de laboratorio simulando dos eventos críticos simultáneos en el flujo de trabajo de desarrollo:

1. **Conflicto de Código (Merge Conflict):** Se forzó una colisión al modificar exactamente la misma línea de un archivo de configuración (`config.txt`) en dos ramas de características distintas (`feature/db-postgres` y `feature/db-mysql`).
2. **Vulnerabilidad de Seguridad (Credenciales Expuestas):** Se simuló el error de agregar un archivo `.env` con contraseñas de base de datos al área de preparación (*staging*), destacando la importancia de auditar el estado antes de un commit y el uso correcto de `.gitignore`.

## Pasos de Configuración Realizados

Para construir este entorno, se ejecutaron los siguientes pasos técnicos:

1. **Inicialización:** Creación del repositorio local y un primer commit en la rama `master` con un archivo base `config.txt`.
2. **Rama PostgreSQL:** Creación de la rama `feature/db-postgres` donde se añadió el puerto de base de datos (5432) al archivo de configuración.
3. **Rama MySQL:** Retorno a la rama `master` y creación de la rama paralela `feature/db-mysql`. Se añadió un puerto distinto (3306) exactamente en la misma línea del archivo, asegurando un conflicto de integración futuro.
4. **Exposición de Secretos:** Creación de un archivo `.env` con la variable `DB_PASSWORD=SuperSecretAdmin123!` y su inserción en el índice de Git mediante `git add`, dejándolo intencionalmente en el *staging area*.

## Objetivo de la Práctica
Demostrar el dominio técnico en la creación de escenarios complejos de Git que requieren auditar el estado del repositorio, aplicar buenas prácticas de exclusión de archivos sensibles y resolver colisiones durante la integración de código.