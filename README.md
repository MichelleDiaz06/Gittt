# Nombre del Proyecto

API de Practica Git Flow

## Descripción

Este proyecto es una mini API construida con Express para practicar Git Flow en una actividad guiada.

La API tiene un endpoint de estado que permite comprobar que el servidor está funcionando correctamente.

---

## Instalación

### Requisitos

- Node.js 20 o superior
- npm

### Pasos de instalación

```bash
git clone https://github.com/MichelleDiaz06/Gittt.git
cd Gittt
npm install
```

---

## Uso
### Levantar el servidor local

Ejecuta el siguiente comando:

```bash
npm start
```

Si todo funciona correctamente, el servidor iniciará en:

```text
http://localhost:3000
```

### Probar el endpoint GET /api/estado

Puedes probar el endpoint desde el navegador o usando `curl`.

#### Opción 1: Navegador

Abre la siguiente URL:

```text
http://localhost:3000/api/estado
```

#### Opción 2: Terminal con curl

```bash
curl http://localhost:3000/api/estado
```

### Respuesta esperada del endpoint

El endpoint devuelve una respuesta JSON similar a esta:

```json
{
  "ok": true,
  "mensaje": "API de practica Git Flow funcionando",
  "version": "1.0.0"
}
```

Descripción:

- `ok`: indica si la API está funcionando correctamente.
- `mensaje`: mensaje descriptivo del estado de la API.
- `version`: versión actual del proyecto.

### Probar el endpoint GET /api/estado

Puedes probar el endpoint desde el navegador o usando `curl`.

#### Opción 1: Navegador

Abre la siguiente URL:

```text
http://localhost:3000/api/estado
```

#### Opción 2: Terminal con curl

```bash
curl http://localhost:3000/api/estado
```

---

## Respuesta esperada

El endpoint devuelve una respuesta JSON similar a esta:

```json
{
  "ok": true,
  "mensaje": "API de practica Git Flow funcionando",
  "version": "1.0.0"
}
```

Descripción de los campos:

- `ok`: indica si la API está funcionando correctamente.
- `mensaje`: mensaje descriptivo del estado del servidor.
- `version`: versión actual de la API.

---

## Autores

- Adriana Michelle Diaz Suarez — Estudiante
- Curso: Desarrollo de Software / Git Flow
- Rol: Desarrollo y documentación del proyecto

---

## Flujo de trabajo Git

Durante la práctica se usará Git Flow:

- `main`: rama principal y estable.
- `develop`: rama de integración.
- `feature/readme-base`: rama para crear la primera versión del README.
- `feature/documentacion-extra`: rama para mejorar la documentación.
- `release/v1.0.0`: rama para preparar la entrega final.
- `hotfix/readme-typo`: rama para corregir un error menor.

La versión final se marcará con el tag `v1.0.0`.