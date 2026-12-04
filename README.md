# 🔧 AutoStock — Gestión de Inventario de Recambios de Automóvil

Aplicación móvil nativa para Android desarrollada en **Kotlin** y **Jetpack Compose** como proyecto de curso para el módulo de **Programación Multimedia y Dispositivos Móviles** de 2º de DAM.

---

## 📋 Descripción del Proyecto

**AutoStock** está diseñada para agilizar el control de stock en tiendas y almacenes de repuestos automotrices. Permite a los empleados consultar existencias por referencia OEM, localizar rápidamente 
la ubicación física de cada pieza en el almacén y prevenir roturas de stock en recambios de alta rotación (filtros, frenos, iluminación, baterías).

---

## 🚀 Estado Actual (Entrega 1)

En esta primera fase se ha implementado la identidad visual de la aplicación y el flujo de acceso de usuarios mediante Activities independientes y componentes de Material Design 3:

* **Identidad Visual:** Logotipo propio integrado en las distintas vistas de la aplicación.
* **Login (`MainActivity`):**
  * Autenticación mediante usuario o correo electrónico y contraseña.
  * Control de visibilidad de contraseña (`PasswordVisualTransformation`).
  * Botón de limpieza rápida de campos y validación de entrada (`isNotBlank`).
* **Registro (`RegisterActivity`):**
  * Formulario de alta para nuevos empleados (nombre completo, usuario, correo y contraseña con confirmación).
  * Validación en tiempo real de campos obligatorios y coincidencia de contraseñas.

---

## 🗺️ Hoja de Ruta (Próximas Entregas)

* [ ] **Panel Principal (Dashboard):** Resumen del estado del almacén y alertas de stock bajo.
* [ ] **Catálogo e Inventario:** Listado dinámico con buscador por código OEM y filtros por categoría (motor, frenado, filtración, carrocería, electricidad).
* [ ] **Detalle de Recambio:** Ficha técnica con fotografía, pasillo/estantería, precio y vehículos compatibles.
* [ ] **Gestión de Stock:** Formularios de alta de piezas y registro de entradas/salidas de mercancía.
* [ ] **Persistencia de Datos:** Almacenamiento local y/o conexión con base de datos remota.

---

## 🛠️ Tecnologías Utilizadas

* **Lenguaje:** Kotlin
* **UI Toolkit:** Jetpack Compose (Material 3)
* **Entorno de desarrollo:** Android Studio
* **Control de versiones:** Git & GitHub

---

## ⚙️ Instalación y Ejecución

1. Clona el repositorio ejecutando `git clone https://github.com/Glichardo/AutoStock.git` en tu terminal.
2. Abre el proyecto en **Android Studio**.
3. Espera a que **Gradle** sincronice las dependencias.
4. Ejecuta la aplicación en un emulador (perfil recomendado: **Pixel 8**, API 24+) o en un dispositivo físico Android.

---

## 👤 Autor

**Rodrigo Delgado Badea** — [GitHub (@Glichardo)](https://github.com/Glichardo)
