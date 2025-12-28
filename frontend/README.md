# 💻 Frontend — Sistema Bancario Web

Aplicación frontend desarrollada en **React + TypeScript** que permite la gestión de **clientes**, **cuentas bancarias** y **movimientos financieros**, consumiendo una API REST desarrollada en NestJS.

---

## 🚀 Tecnologías utilizadas

- ⚛️ React 18
- ⚡ Vite
- 🟦 TypeScript
- 🌐 Axios
- 🔁 React Router DOM
- 🎨 Interfaz responsive (full width)

---

## 📂 Estructura del proyecto

frontend/
├── src/
│   ├── pages/
│   │   ├── ClientesPage.tsx
│   │   ├── ClienteDetallePage.tsx
│   │   ├── CuentasPage.tsx
│   │   └── MovimientosPage.tsx
│   ├── lib/
│   │   └── api.ts
│   ├── App.tsx
│   └── main.tsx
├── index.html
├── package.json
└── README.md

---

## ⚙️ Requisitos previos

Antes de ejecutar el frontend, asegúrese de contar con:

- Node.js v18 o superior
- npm o yarn
- Backend en ejecución en http://localhost:3001

---

## ▶️ Instalación y ejecución

### 1️⃣ Instalar dependencias
Desde la carpeta frontend:

npm install

### 2️⃣ Ejecutar la aplicación
npm run dev

La aplicación estará disponible en:

http://localhost:5174

---

## 🔗 Conexión con el backend

El frontend se comunica con la API REST del backend mediante Axios.

Archivo de configuración:
src/lib/api.ts

Ejemplo de configuración:

import axios from 'axios';

export const api = axios.create({
  baseURL: 'http://localhost:3001',
});

⚠️ Es necesario que el backend esté ejecutándose antes de usar el frontend.

---

## 🧩 Funcionalidades implementadas

### 👤 Clientes
- Listar clientes
- Crear cliente
- Editar cliente
- Eliminar cliente
- Ver detalle del cliente

### 🏦 Cuentas
- Listar cuentas por cliente
- Crear cuentas
- Eliminar cuentas

### 💸 Movimientos
- Listar movimientos por cuenta
- Registrar movimientos financieros

---

## 🧪 Validaciones
- Validaciones básicas en formularios
- Manejo de errores del backend
- Mensajes claros al usuario

---

## 🎯 Observaciones
- Arquitectura cliente-servidor
- Frontend desacoplado del backend
- Fácil adaptación a entorno de producción

---

## 👨‍💻 Autor

Joel Franklin Lazarte Cabezas  
Ingeniería de Sistemas

---

## ✅ Estado del proyecto

✔ Funcional  
✔ Probado  