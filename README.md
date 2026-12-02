# Tienda-Zapatillas

Sistema web para una tienda de zapatillas que permite **registrar ventas**, **administrar productos y stock**, **generar reportes** y **predecir las ventas del próximo mes** con un modelo de Machine Learning (regresión lineal con TensorFlow.js).

- **Backend:** Node.js + Express
- **Base de datos:** MySQL 8
- **Predicción:** TensorFlow.js (regresión lineal simple)
- **Frontend:** HTML + CSS + JavaScript + Chart.js (sin CDN, funciona sin internet)

---

## 1. Requisitos previos

| Programa                                  | Versión                                      | Para qué sirve      |
| ----------------------------------------- | -------------------------------------------- | ------------------- |
| [Node.js](https://nodejs.org)             | 20 o superior                                | Ejecuta el servidor |
| [MySQL](https://dev.mysql.com/downloads/) | 8.x (o MariaDB 10.4+, por ejemplo con XAMPP) | Base de datos       |

Comprueba que están instalados:

```
node -v
npm -v
```

> **Importante:** MySQL debe estar **encendido** antes de continuar (en XAMPP, el módulo MySQL en verde; en MySQL Installer, el servicio activo).

---

## 2. Instalación paso a paso

### Paso 1. Abrir la carpeta del proyecto

Abre una terminal dentro de la carpeta `Tienda-Zapatillas`.

### Paso 2. Instalar las dependencias

```
npm install
```

### Paso 3. Crear el archivo `.env`

El archivo `.env` guarda la configuración (conexión a MySQL, administrador inicial, etc.).

**Windows (cmd):**

```
copy .env.example .env
```

**Windows (PowerShell), Linux o macOS:**

```
cp .env.example .env
```

**Alternativa: crearlo directamente con el contenido completo**

Cambia `TU_CLAVE_MYSQL` por la contraseña de tu MySQL (déjala vacía si `root` no tiene contraseña, por ejemplo en XAMPP: `DB_ADMIN_PASSWORD=`).

Windows (PowerShell):

```powershell
@"
PORT=3000
DB_HOST=localhost
DB_PORT=3306
DB_USER=tienda_app
DB_PASSWORD=cambia_esta_clave
DB_NAME=tienda_zapatillas
DB_ADMIN_USER=root
DB_ADMIN_PASSWORD=TU_CLAVE_MYSQL
DB_NAME_TEST=tienda_zapatillas_test
ADMIN_EMAIL=admin@footwear.local
ADMIN_PASSWORD=Admin1234!
"@ | Set-Content -Encoding ascii .env
```

Linux o macOS:

```bash
cat > .env <<'EOF'
PORT=3000
DB_HOST=localhost
DB_PORT=3306
DB_USER=tienda_app
DB_PASSWORD=cambia_esta_clave
DB_NAME=tienda_zapatillas
DB_ADMIN_USER=root
DB_ADMIN_PASSWORD=TU_CLAVE_MYSQL
DB_NAME_TEST=tienda_zapatillas_test
ADMIN_EMAIL=admin@footwear.local
ADMIN_PASSWORD=Admin1234!
EOF
```

Después de crearlo, revisa estos valores:

| Variable                         | Qué poner                                                                           |
| -------------------------------- | ----------------------------------------------------------------------------------- |
| `DB_ADMIN_USER`                  | Usuario administrador de MySQL (normalmente `root`)                                 |
| `DB_ADMIN_PASSWORD`              | Contraseña de ese usuario. En XAMPP suele estar **vacía**                           |
| `DB_HOST` / `DB_PORT`            | `localhost` y `3306` (cambia el puerto solo si tu MySQL usa otro)                   |
| `DB_NAME`                        | `tienda_zapatillas` (nombre de la base que se crea)                                 |
| `DB_USER` / `DB_PASSWORD`        | Usuario y clave que usará la aplicación. El paso siguiente los crea automáticamente |
| `ADMIN_EMAIL` / `ADMIN_PASSWORD` | Cuenta de administrador con la que entrarás al sistema                              |

### Paso 4. Crear la base de datos y cargar datos de ejemplo

```
npm run db:setup -- --seed
```

Este comando crea la base de datos, las tablas, el usuario de la aplicación y carga datos ficticios (productos y ventas). Es seguro repetirlo: no borra datos existentes.

Si quieres **borrar todo y empezar de cero** con los datos de ejemplo:

```
npm run db:setup -- --reset
```

### Paso 5. Iniciar el servidor

```
npm start
```

Debes ver en la consola:

```
[db] Conexión a MySQL correcta.
[http] Servidor listo en http://localhost:3000
```

### Paso 6. Entrar al sistema

Abre en el navegador **http://localhost:3000** e inicia sesión:

| Campo      | Valor                  |
| ---------- | ---------------------- |
| Correo     | `admin@footwear.local` |
| Contraseña | `Admin1234!`           |

(o los valores de `ADMIN_EMAIL` y `ADMIN_PASSWORD` que hayas puesto en `.env`)

---

## 3. Cómo usar la predicción de ventas

1. Entra a la sección de **Predicción**.
2. Si no hay suficiente historial, importa el archivo `Datos/ventas_historicas.csv` con la opción de importar CSV. Se necesitan **al menos 8 meses** de ventas.
3. Pulsa **Entrenar modelo**. Se muestran las métricas de error (MSE, MAE, RMSE, MAPE).
4. Elige un mes futuro y pulsa **Predecir** para obtener la estimación de ventas en soles.

Formato del CSV de historial:

```
anio,numero_mes,total_venta_mes
2023,1,19760.59
2023,2,21034.10
```

> El modelo es una regresión lineal simple: sigue la tendencia general pero **no captura estacionalidad** (por ejemplo, picos de diciembre). La cifra es una estimación, no una garantía.

---

## 4. Roles de usuario

| Rol               | Permisos                                                   |
| ----------------- | ---------------------------------------------------------- |
| **Administrador** | Todo: productos, ventas, predicciones, reportes y usuarios |
| **Vendedor**      | Registrar y anular ventas; consultar productos             |
| **Analista**      | Predicciones y reportes; consultar ventas                  |

---

## 5. Ejecutar las pruebas automáticas (opcional)

Las pruebas usan una base **separada** (`tienda_zapatillas_test`), que se crea y se borra sola. Nunca tocan los datos reales.

```
npm test
```

---

## 6. Ejecutar con Docker (opcional)

Con Docker Desktop abierto:

```
docker compose up --build
```

Levanta MySQL y la aplicación juntos en **http://localhost:3000**.

> Dentro de Docker (Linux) los nombres de carpeta distinguen mayúsculas de minúsculas. Si el contenedor falla con `Cannot find module`, renombra a minúscula las carpetas `servidor/Controladores`, `servidor/Rutas`, `servidor/Servicios` y `Datos`.

---

## 7. Solución de problemas

| Problema                                     | Solución                                                                                                                                |
| -------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| `ECONNREFUSED`                               | MySQL no está encendido. Inícialo y vuelve a intentar                                                                                   |
| `Access denied for user`                     | La contraseña de `DB_ADMIN_PASSWORD` (o `DB_PASSWORD`) en `.env` no coincide. Corrígela y ejecuta de nuevo `npm run db:setup -- --seed` |
| `EADDRINUSE` / puerto 3000 ocupado           | Cambia `PORT=3001` en `.env` y abre `http://localhost:3001`                                                                             |
| `Se necesitan al menos 8 meses…` al entrenar | Importa `Datos/ventas_historicas.csv` o carga los datos de ejemplo                                                                      |
| `npm` no se reconoce                         | Instala Node.js y abre una terminal nueva                                                                                               |

---

## 8. Estructura del proyecto

```
Tienda-Zapatillas/
├── servidor/            Backend Express
│   ├── Rutas/           Definición de endpoints
│   ├── Controladores/   Reciben la petición y responden
│   ├── Servicios/       Lógica de negocio (ventas, modelo, reportes, autenticación)
│   ├── intermedios/     Middlewares (sesión, permisos, errores)
│   └── utilidades/      Validadores, fechas, CSV
├── publico/             Frontend (HTML, CSS, JS)
├── base_de_datos/       esquema.sql y datos-ejemplo.sql
├── Datos/               CSV de ventas históricas de ejemplo
├── herramientas/        Scripts de configuración de la base de datos
├── modelos/             Aquí se guarda el modelo entrenado
├── pruebas/             Pruebas automáticas
├── .env.example         Plantilla de configuración
└── docker-compose.yml   Despliegue con Docker
```

## 9. Seguridad implementada

- Contraseñas con hash **scrypt** y sal aleatoria.
- Sesiones con cookie `HttpOnly` y `SameSite=Strict`; en la base solo se guarda el hash del token.
- Control de acceso por roles y límite de intentos de inicio de sesión.
- Cabeceras de seguridad con Helmet y consultas SQL parametrizadas.
- Ventas en transacciones con bloqueo de filas (evita vender más stock del disponible).
- IGV (18 %) calculado en el servidor, en céntimos enteros.
