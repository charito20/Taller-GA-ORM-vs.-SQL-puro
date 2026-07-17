# Taller GA: ORM vs. SQL Puro (JDBC Puro)

## Descripción

Taller práctico de la asignatura **Aplicaciones Web** (5.° semestre) de la Universidad Técnica Estatal de Quevedo. Compara dos enfoques de acceso a datos sobre PostgreSQL 16: **JDBC puro con PreparedStatement** y **Spring Data JPA + Hibernate**, midiendo líneas de código, tiempo de ejecución y prevención de inyección SQL.

## Objetivo

Implementar el mismo CRUD dos veces para construir una tabla comparativa cuantitativa entre acceso directo a BD y ORM.

## Entorno de desarrollo

- **Java:** 21 LTS
- **Base de datos:** PostgreSQL 16
- **Construcción:** Maven
- **IDE:** IntelliJ IDEA Ultimate

## Estructura del proyecto

```
taller-jdbc-puro/
├── pom.xml
└── src/main/java/ec/edu/uteq/taller/
    ├── Producto.java                    (record - modelo)
    ├── Conexion.java                    (utilidad JDBC)
    ├── ProductoRepositorioJdbc.java     (CRUD seguro con PreparedStatement)
    ├── ProductoRepositorioInseguro.java (demo SQL Injection)
    └── Main.java                        (benchmark + demo)
```

## Prerrequisitos

1. PostgreSQL 16 instalado y corriendo
2. Crear la base de datos y tabla con los scripts SQL incluidos
3. Java 21 JDK instalado

## Configuración de la base de datos

```sql
CREATE TABLE productos (
    id BIGSERIAL PRIMARY KEY,
    nombre VARCHAR(80) NOT NULL,
    precio NUMERIC(10,2) NOT NULL,
    stock INTEGER NOT NULL
);

INSERT INTO productos (nombre, precio, stock)
SELECT
    'Producto ' || i,
    ROUND((RANDOM() * 500 + 10)::NUMERIC, 2),
    (RANDOM() * 100)::INTEGER
FROM generate_series(1, 100) AS s(i);
```

## Funcionalidad

El programa `Main.java` ejecuta:

1. **Demo SQL Injection:** demuestra la vulnerabilidad del método inseguro (concatenación de cadenas)
2. **Demo versión segura:** el mismo ataque sobre PreparedStatement devuelve 0 filas
3. **Benchmark nanoTime:** mide el tiempo del listado de 100 registros
4. **Benchmark StopWatch:** mide lo mismo con la utilidad de Spring
5. **CRUD completo:** crear y eliminar un producto de prueba

## Tabla comparativa

| Criterio | JDBC puro | Spring Data JPA |
|---|---|---|
| Líneas de código | ~45 (repositorio + conexión) | ~20 (entidad + repositorio) |
| Tiempo listado (100 filas) | Medir con nanoTime/StopWatch | Medir con nanoTime/StopWatch |
| Mantenimiento | SQL en cadenas Java, mapeo manual | Hibernate genera SQL, mapeo por anotaciones |
| SQL Injection | Prevenido con PreparedStatement si se usa correctamente | Prevenido siempre por defecto (Hibernate) |

## Compilación y ejecución

```bash
mvn compile exec:java -Dexec.mainClass="ec.edu.uteq.taller.Main"
```

O desde IntelliJ IDEA: abrir `Main.java` → clic en el triángulo verde junto al método `main`.

## Referencias

- [Oracle - PreparedStatement](https://docs.oracle.com/en/java/javase/21/docs/api/java.sql/java/sql/PreparedStatement.html)
- [OWASP - SQL Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html)
- [PostgreSQL JDBC Driver](https://jdbc.postgresql.org/documentation/)
- [Spring Framework - StopWatch](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/util/StopWatch.html)

## Autora

**María Escudero** — Ing. Software, UTEQ
