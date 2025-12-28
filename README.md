# 🏦 Bank Fullstack System

Sistema **Full Stack** para la gestión bancaria, desarrollado bajo una arquitectura moderna basada en **React + TypeScript** para el Frontend y **NestJS + PostgreSQL** para el Backend.  
El proyecto implementa una **API REST robusta y documentada con Swagger**, junto a una interfaz web funcional, clara y escalable.

Este sistema fue diseñado con fines **académicos y formativos**, demostrando dominio en desarrollo Full Stack, buenas prácticas, validación de datos y separación de responsabilidades.

---

## 📌 Alcance Funcional

### Gestión de Clientes
- Registro, edición y eliminación de clientes
- Validación de documento de identidad único
- Manejo correcto del género mediante enumeraciones
- Vista de detalle individual por cliente

### Gestión de Cuentas Bancarias
- Creación y administración de cuentas por cliente
- Tipos de cuenta: Ahorro y Corriente
- Control de moneda y saldo
- Eliminación segura de cuentas

### Gestión de Movimientos
- Registro de depósitos y retiros
- Validación de saldo disponible
- Historial de movimientos por cuenta

---

## 🧱 Arquitectura del Sistema

Frontend (React + TypeScript)  
⬇  
REST API (Axios)  
⬇  
Backend (NestJS)  
⬇  
Base de Datos (PostgreSQL)

Arquitectura basada en separación clara de capas, escalable y mantenible.

---

## 🛠️ Tecnologías Utilizadas

### Frontend
- React
- TypeScript
- React Router DOM
- Axios
- Vite

### Backend
- NestJS
- TypeORM
- PostgreSQL
- Class Validator
- Swagger (OpenAPI)

---

## 📂 Estructura del Proyecto

bank-fullstack/  
├── backend/  
│   ├── src/  
│   │   ├── clientes/  
│   │   ├── cuentas/  
│   │   ├── movimientos/  
│   │   └── main.ts  
│   └── package.json  
├── frontend/  
│   ├── src/  
│   │   ├── pages/  
│   │   │   ├── ClientesPage.tsx  
│   │   │   ├── ClienteDetallePage.tsx  
│   │   │   ├── CuentasPage.tsx  
│   │   │   └── MovimientosPage.tsx  
│   │   ├── lib/api.ts  
│   │   └── App.tsx  
│   └── package.json  
└── README.md  

---

## ⚙️ Instalación y Ejecución

### Requisitos Previos
- Node.js v18 o superior
- PostgreSQL
- npm

### Backend
cd backend  
npm install  
npm run start:dev  

Servidor disponible en:  
http://localhost:3001  

Swagger (Documentación API):  
http://localhost:3001/api  

### Frontend
cd frontend  
npm install  
npm run dev  

Aplicación web disponible en:  
http://localhost:5173  

---

## 🔌 Endpoints Principales

### Clientes
- GET /clientes  
- POST /clientes  
- PUT /clientes/:id  
- DELETE /clientes/:id  
- GET /clientes/:id  

### Cuentas
- GET /clientes/:clienteId/cuentas  
- POST /clientes/:clienteId/cuentas  
- DELETE /clientes/cuentas/:cuentaId  

### Movimientos
- GET /cuentas/:cuentaId/movimientos  
- POST /cuentas/:cuentaId/movimientos  

---

## 📖 Documentación API

La API REST se encuentra completamente documentada mediante **Swagger (OpenAPI)**, incluyendo:
- Descripción de endpoints
- DTOs y validaciones
- Ejemplos de request y response
- Códigos de estado HTTP

Acceso:  
http://localhost:3001/api  

---

## 🎯 Objetivo del Proyecto

Desarrollar un sistema bancario académico que demuestre:
- Dominio en desarrollo Full Stack
- Correcta integración Frontend–Backend
- Uso de buenas prácticas de programación
- Manejo de validaciones y reglas de negocio
- Arquitectura limpia y mantenible

---

## 👨‍💻 Autores

**Joel Franklin Lazarte Cabezas**
**Rene Emilio Pari Alave**
**Jennifer Jhosselin Bernabe Choque**
**Cimar Vidal Lopez**
**Jimena Mamani Escalante**
**Michael Limbert Gutierrez Quispe**
Ingeniería de Sistemas  
2025

---

## 📌 Estado del Proyecto

✔ CRUD completo  
✔ Frontend funcional  
✔ Backend estable  
✔ API documentada con Swagger  