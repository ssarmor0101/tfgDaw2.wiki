# Modelo entidad relacion de la base de datos

> Este documento describe la estructura de la base de datos utilizada por la plataforma de juegos. \
  El objetivo del modelo es soportar la gestión de usuarios, juegos, puntuaciones, logros, sesiones de juego y relaciones sociales.

![DiagramaTFG](https://github.com/user-attachments/assets/ccaf5af0-6e4d-43ca-aaa5-dffe05cf0ea5)

---

## 📁 Tablas

---

## 🧑‍💼 `rol`

### Descripción
Almacena los distintos roles que pueden ser asignados a los usuarios del sistema (por ejemplo: administrador, jugador).

| Campo | Tipo MySQL | Clave | Descripción |
|-------|------------|-------|-------------|
| id | INT UNSIGNED | PK | Identificador único del rol |
| nombre | VARCHAR(50) | UNIQUE | Nombre del rol |

---

## 👤 `usuario`

### Descripción
Contiene la información principal de los usuarios registrados en la plataforma.

| Campo | Tipo MySQL | Clave | Descripción |
|-------|------------|-------|-------------|
| id | INT UNSIGNED | PK | Identificador único del usuario |
| rol_id | INT UNSIGNED | FK | Rol asignado al usuario |
| email | VARCHAR(255) | UNIQUE | Correo electrónico del usuario |
| nombre_publico | VARCHAR(50) | UNIQUE | Nombre visible para otros usuarios |
| nombre_completo | VARCHAR(100) |  | Nombre real del usuario |

---

## 🎮 `juego`

### Descripción
Almacena los juegos disponibles dentro de la plataforma.

| Campo | Tipo MySQL | Clave | Descripción |
|-------|------------|-------|-------------|
| id | INT UNSIGNED | PK | Identificador único del juego |
| nombre | VARCHAR(100) | UNIQUE | Nombre del juego |
| descripcion | TEXT |  | Descripción general del juego |

---

## 🕹️ `sesion`

### Descripción
Registra las sesiones de juego iniciadas por los usuarios.

| Campo | Tipo MySQL | Clave | Descripción |
|-------|------------|-------|-------------|
| id | INT UNSIGNED | PK | Identificador único de la sesión |
| juego_id | INT UNSIGNED | FK | Juego asociado a la sesión |
| usuario_id | INT UNSIGNED | FK | Usuario que inició la sesión |

---

## ⭐ `puntuacion`

### Descripción
Almacena las puntuaciones obtenidas por los usuarios en los juegos.

| Campo | Tipo MySQL | Clave | Descripción |
|-------|------------|-------|-------------|
| id | INT UNSIGNED | PK | Identificador único |
| usuario_id | INT UNSIGNED | FK | Usuario que obtuvo la puntuación |
| juego_id | INT UNSIGNED | FK | Juego asociado |
| puntuacion | INT |  | Valor numérico de la puntuación |
| created_at | DATETIME |  | Fecha y hora de registro |

---

## 🏆 `logros`

### Descripción
Define los logros que pueden ser desbloqueados dentro de cada juego.

| Campo | Tipo MySQL | Clave | Descripción |
|-------|------------|-------|-------------|
| id | INT UNSIGNED | PK | Identificador único del logro |
| juego_id | INT UNSIGNED | FK | Juego asociado |
| nombre | VARCHAR(100) |  | Nombre del logro |
| descripcion | TEXT |  | Descripción del logro |

---

## 🎯 `usuarios_logros`

### Descripción
Registra los logros obtenidos por los usuarios.

| Campo | Tipo MySQL | Clave | Descripción |
|-------|------------|-------|-------------|
| usuario_id | INT UNSIGNED | PK / FK | Usuario que obtuvo el logro |
| logro_id | INT UNSIGNED | PK / FK | Logro obtenido |
| created_at | DATETIME |  | Fecha y hora de obtención |

---

## 🤝 `amigo`

### Descripción
Representa las relaciones de amistad entre usuarios dentro de la plataforma.

| Campo | Tipo MySQL | Clave | Descripción |
|-------|------------|-------|-------------|
| usuario_id1 | INT UNSIGNED | PK / FK | Usuario origen |
| usuario_id2 | INT UNSIGNED | PK / FK | Usuario agregado como amigo |

---

## 📌 Convenciones Generales

- Todas las claves primarias son de tipo `INT UNSIGNED`
- Los campos de fecha utilizan `DATETIME`
- Se utilizan restricciones `UNIQUE` para evitar duplicados en campos críticos
- Las tablas están diseñadas para mantener consistencia y escalabilidad
