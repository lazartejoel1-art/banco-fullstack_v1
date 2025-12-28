🏦✨ BANK API – BACKEND (NestJS + PostgreSQL)

Este proyecto corresponde al backend de una aplicación Full Stack desarrollada como prueba práctica profesional. La API permite la gestión de clientes y sus cuentas bancarias mediante servicios REST, con documentación automática a través de Swagger.

────────────────────────────────────────

🛠️ TECNOLOGÍAS UTILIZADAS
🚀 Node.js v22.x  
🧩 NestJS (TypeScript)  
🐘 PostgreSQL  
🗄️ TypeORM  
📚 Swagger (OpenAPI)  
🧹 ESLint y Prettier  

────────────────────────────────────────

📁 ESTRUCTURA DEL PROYECTO

backend/
- src/
  - clientes/
    - cliente.entity.ts
    - clientes.controller.ts
    - clientes.service.ts
    - dto/
  - cuentas/
    - cuenta.entity.ts
    - cuentas.controller.ts
    - cuentas.service.ts
    - dto/
  - app.module.ts
  - main.ts
- .env
- package.json
- README.md

────────────────────────────────────────

⚙️ REQUISITOS PREVIOS
✅ Node.js versión 22 o superior  
✅ PostgreSQL versión 15 o superior  
✅ npm  

────────────────────────────────────────

🗄️ CONFIGURACIÓN DE BASE DE DATOS

Se debe crear una base de datos en PostgreSQL con el siguiente nombre:

bankdb

En la raíz del backend se debe crear un archivo .env con la siguiente configuración:

PORT=3001  
DB_HOST=127.0.0.1  
DB_PORT=5432  
DB_USER=postgres  
DB_PASS=1234  
DB_NAME=bankdb  

⚠️ Nota: Ajustar el usuario, contraseña o puerto según la configuración local de PostgreSQL.

────────────────────────────────────────

📦 INSTALACIÓN DE DEPENDENCIAS

Desde la carpeta backend ejecutar:
npm install

────────────────────────────────────────

▶️ EJECUCIÓN DEL PROYECTO

Para ejecutar el proyecto en modo desarrollo:
npm run start:dev

La API quedará disponible en:
🌐 http://localhost:3001

────────────────────────────────────────

📚 DOCUMENTACIÓN API (SWAGGER)

La documentación automática de la API se encuentra disponible en:
📖 http://localhost:3001/api/docs

Desde Swagger se pueden probar todos los endpoints sin necesidad de un frontend.

────────────────────────────────────────

🔗 ENDPOINTS DISPONIBLES

👤 CLIENTES
➕ POST /clientes – Crear cliente  
📋 GET /clientes – Listar clientes  
🔍 GET /clientes/:id – Obtener cliente con sus cuentas  
✏️ PUT /clientes/:id – Actualizar cliente  
🗑️ DELETE /clientes/:id – Eliminar cliente (soft delete)

💳 CUENTAS BANCARIAS
➕ POST /clientes/:id/cuentas – Crear cuenta para un cliente  
📋 GET /clientes/:id/cuentas – Listar cuentas del cliente  
🔍 GET /cuentas/:id – Obtener cuenta  
✏️ PUT /cuentas/:id – Actualizar cuenta  
🗑️ DELETE /cuentas/:id – Eliminar cuenta  

────────────────────────────────────────

🧪 NOTAS TÉCNICAS
🧠 Se implementa soft delete para los clientes.  
🧬 Las entidades se sincronizan automáticamente con la base de datos.  
🔗 Existe una relación uno a muchos entre Cliente y Cuentas.  
🛡️ Las validaciones se realizan utilizando class-validator.  

────────────────────────────────────────

📬 INFORMACIÓN DE ENTREGA
📌 Repositorio público en GitHub  
⏰ Fecha límite: 28 de diciembre de 2025 – 23:59  
📧 Correo de contacto: cesarnvf.academia.bo@gmail.com  

────────────────────────────────────────

👤 AUTOR
🎨💻 Joel Franklin Lazarte Cabezas  
🎓 Ingeniería de Sistemas  
🧠 Proyecto Full Stack – Backend  

────────────────────────────────────────

✅ CHECKLIST BACKEND
✔️ NestJS y TypeScript implementados  
✔️ PostgreSQL configurado  
✔️ CRUD de clientes  
✔️ CRUD de cuentas bancarias  
✔️ Relaciones entre entidades  
✔️ Swagger operativo  