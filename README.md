<p align="center">
  <img src="./banner.png" alt="Control de Gastos e Ingresos" width="100%">
</p>

<div align="center">

![iOS](https://img.shields.io/badge/iOS-Atajos-000000?style=for-the-badge&logo=apple&logoColor=white)
![Notion](https://img.shields.io/badge/Notion-Compatible-000000?style=for-the-badge&logo=notion&logoColor=white)
![Version](https://img.shields.io/badge/Versión-1.0.0-007AFF?style=for-the-badge)
![Gratis](https://img.shields.io/badge/Precio-Gratis-34C759?style=for-the-badge)

<br>

[![Descargar atajo](https://img.shields.io/badge/Descargar_atajo-007AFF?style=for-the-badge&logo=apple&logoColor=white)](https://www.icloud.com/shortcuts/e81dbf568034476d9677ffcf2d7f9a9d)
[![Duplicar plantilla](https://img.shields.io/badge/Duplicar_plantilla-FFFFFF?style=for-the-badge&logo=notion&logoColor=black)](https://dashing-acapella-b03.notion.site/Control-de-Gastos-e-Ingresos-43dfa6fa0ce580fdae6cdbfd8dc56fae)
[![Instalar widgets](https://img.shields.io/badge/Instalar_widgets-8957E5?style=for-the-badge&logo=javascript&logoColor=white)](./Widgets.md)

[![Ver tutorial en vídeo de insideIOS](https://img.shields.io/badge/Ver_tutorial-3%3A40-007AFF?style=for-the-badge&logo=quicktime&logoColor=white)](https://raw.githubusercontent.com/insideiosofficial/notion-finanzas/main/videos/insideIOS-David-Martin.mp4)

</div>

---

## 📱 ¿Qué es?

Un atajo para iPhone que permite registrar tus movimientos
financieros en Notion en cuestión de segundos, sin necesidad
de abrir la aplicación ni introducir los datos manualmente
en una tabla.

Toda la información se registra en tu propio espacio de Notion.

## ✨ Características

- 📉 Registro de gastos.
- 📈 Registro de ingresos.
- 🗂️ Categorías personalizables.
- 💳 Diferentes métodos de pago.
- 📅 Selección de fecha.
- 💰 Cálculo de totales en Notion.
- ⚙️ Menú de ajustes integrado.
- 🔄 Restablecimiento de categorías.
- 🔗 Reconfiguración de la conexión con Notion.
- 🆓 Gratuito.
- 📱 Widgets para la pantalla de inicio.
- 📊 Comparativa de gastos mensuales.
- 🎯 Presupuesto mensual personalizable.
- 📈 Gráficos de gastos por categorías.
- 🔄 Actualización de datos desde Notion.

---

## 📱 Widgets para iPhone

Consulta tus gastos directamente desde la pantalla de inicio de tu iPhone gracias a la integración con Scriptable y Notion.

<p align="center">
  <img src="./widgets.png" alt="Widgets de gastos para iPhone" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Scriptable-Compatible-007AFF?style=for-the-badge&logo=javascript&logoColor=white">
  <img src="https://img.shields.io/badge/Versión-1.8.3-007AFF?style=for-the-badge">
  <img src="https://img.shields.io/badge/Diseños-4-8957E5?style=for-the-badge">
  <img src="https://img.shields.io/badge/Precio-Gratis-34C759?style=for-the-badge">
</p>

### 🎨 Cuatro diseños, un solo script

| Widget | Descripción |
|:---|:---|
| 📊 **Resumen mensual** | Consulta tus gastos actuales y compáralos con los dos meses anteriores. |
| 🎯 **Presupuesto** | Establece un límite mensual y controla cuánto dinero te queda disponible. |
| 📈 **Categorías · Barras** | Identifica en qué categorías estás gastando más dinero. |
| 🍩 **Categorías · Círculo** | Visualiza la distribución porcentual de tus gastos mensuales. |

### ⚙️ Funcionalidades

- Cuatro diseños incluidos en un único script.
- Presupuesto mensual personalizable.
- Cambio de diseño desde Scriptable.
- Posibilidad de utilizar varios widgets simultáneamente.
- Importación de la configuración del atajo.
- Almacenamiento del token en el llavero de Scriptable.
- Consulta de los últimos datos guardados ante fallos temporales de conexión.

<p align="center">
  <a href="./Widgets.md">
    <img src="https://img.shields.io/badge/Guía_de_instalación-007AFF?style=for-the-badge&logo=readme&logoColor=white">
  </a>
  <a href="./widgets/Widget-Gastos.js">
    <img src="https://img.shields.io/badge/Ver_Script-181717?style=for-the-badge&logo=github&logoColor=white">
  </a>
  <a href="./widgets/Widget-Gastos.txt">
    <img src="https://img.shields.io/badge/Copiar_Código-34C759?style=for-the-badge&logo=javascript&logoColor=white">
  </a>
</p>

> [!NOTE]
> Los widgets son completamente opcionales. Puedes utilizar el atajo de gastos e ingresos sin instalar Scriptable.

---

---

## 📋 Requisitos

- Un iPhone con la aplicación Atajos.
- Una cuenta de Notion.
- iCloud Drive activado para guardar la configuración.
- Conexión a Internet.

---

## 🚀 Guía de instalación

La configuración inicial solo es necesaria la primera vez.

### 1. Duplicar la plantilla de Notion

Abre la siguiente plantilla.

👉 [Duplicar plantilla de Notion](https://dashing-acapella-b03.notion.site/Control-de-Gastos-e-Ingresos-43dfa6fa0ce580fdae6cdbfd8dc56fae)

1. Inicia sesión en tu cuenta de Notion.
2. Pulsa el botón Duplicar.
3. Selecciona tu espacio de trabajo.
4. Comprueba que tienes las dos tablas.

| 📉 Gastos | 📈 Ingresos |
|---|---|
| Concepto | Concepto |
| Fecha | Fecha |
| Categoría | Categoría |
| Importe | Importe |
| Método | Método |

> [!IMPORTANT]
> Mantén los nombres y tipos de las propiedades originales
> para garantizar la compatibilidad con el atajo.

### 2. Crear una conexión en Notion

Accede al portal de desarrolladores de Notion.

👉 [Abrir portal de desarrolladores](https://app.notion.com/developers/connections)

1. Selecciona el espacio donde has duplicado la plantilla.
2. Entra en Developer connections.
3. Pulsa New connection.
4. Escribe como nombre `Finanzas iPhone`.
5. Selecciona API token como método de autenticación.
6. Pulsa Create connection.

En la configuración de permisos, activa las capacidades
necesarias para leer e insertar contenido.

### 3. Dar acceso a la plantilla

Desde la conexión que acabas de crear:

1. Entra en Content access.
2. Pulsa Edit access.
3. Busca tu página Control de Gastos e Ingresos.
4. Concede acceso a la página y comprueba que ambas
   bases de datos estén incluidas.
5. Guarda los cambios.

### 4. Obtener el token

1. Abre la pestaña Configuration de tu conexión.
2. Localiza el token de la API.
3. Copia el token.

> [!CAUTION]
> Tu token es privado. No lo compartas con nadie ni lo
> publiques en capturas de pantalla, GitHub o redes sociales.

### 5. Descargar el atajo

Desde tu iPhone, abre el siguiente enlace.

👉 [Descargar atajo para iPhone](https://www.icloud.com/shortcuts/e81dbf568034476d9677ffcf2d7f9a9d)

Pulsa Añadir atajo y abre la aplicación Atajos.

### 6. Configurar el atajo

Ejecuta el atajo por primera vez.

Te solicitará tres datos en este orden.

| Orden | Información |
|---|---|
| 1 | 🔑 Token de Notion |
| 2 | 📉 Enlace de la tabla de Gastos |
| 3 | 📈 Enlace de la tabla de Ingresos |

#### ¿Cómo obtener los enlaces de las tablas?

1. Abre tu copia de la plantilla en Notion.
2. Abre la base de datos Gastos como página completa.
3. Pulsa Compartir y después Copiar enlace.
4. Pega el enlace cuando el atajo lo solicite.
5. Repite el proceso con la base de datos Ingresos.

> [!IMPORTANT]
> Cada tabla debe tener un enlace diferente.
> Utiliza siempre los enlaces de tu propia copia de la
> plantilla. No necesitas publicar tus bases de datos.

Durante la primera ejecución, el iPhone puede solicitar
permisos para acceder a archivos y conectarse a Notion.

Una vez completada la configuración, podrás comenzar
a registrar tus movimientos.

---

## 💡 Ejemplo de uso

### Registrar un gasto

| Campo | Ejemplo |
|---|---|
| Tipo | 📉 Gasto |
| Categoría | Comida |
| Método | Tarjeta |
| Concepto | Cena con amigos |
| Importe | 24,50 € |
| Fecha | 15/12/2026 |

### Registrar un ingreso

| Campo | Ejemplo |
|---|---|
| Tipo | 📈 Ingreso |
| Categoría | Nómina |
| Concepto | Nómina de diciembre |
| Importe | 1.500,00 € |
| Fecha | 01/12/2026 |

---

## ⚙️ Ajustes

Desde el menú principal del atajo puedes acceder
a las siguientes opciones.

| Opción | Función |
|---|---|
| 📂 Gestionar categorías | Añadir o eliminar categorías |
| 🔗 Reconfigurar Notion | Cambiar el token o las bases de datos |
| 🔄 Restablecer categorías | Recuperar las categorías originales |
| ❌ Cancelar | Salir del menú |

---

## 🔒 Privacidad

- Cada usuario utiliza su propia cuenta de Notion.
- Cada usuario genera su propio token.
- Los registros se envían a la API de Notion.
- La configuración y las categorías se guardan en archivos
  de la carpeta Shortcuts de iCloud Drive.

Mantén privados tus archivos de configuración, ya que
pueden contener credenciales de acceso a Notion.

---

## ❓ Preguntas frecuentes

<details>
<summary><b>¿Es necesario pagar por Notion?</b></summary>

Puedes utilizar este proyecto con una cuenta gratuita
de Notion.

</details>

<details>
<summary><b>¿Puedo personalizar las categorías?</b></summary>

Sí. Entra en Ajustes → Gestionar categorías y selecciona
las categorías de gastos o ingresos.

</details>

<details>
<summary><b>¿Tengo que configurar el atajo cada vez?</b></summary>

No. La configuración se guarda después de completar
la instalación inicial.

</details>

<details>
<summary><b>¿Por qué no se conecta con Notion?</b></summary>

Comprueba que el token sea correcto, que la conexión
tenga acceso a las dos bases de datos y que hayas
copiado los enlaces de tu propia plantilla.

</details>

<details>
<summary><b>¿Dónde están los movimientos de años anteriores?</b></summary>

La plantilla incluye un filtro para mostrar únicamente
el año actual. Puedes modificarlo o eliminarlo para
consultar otros periodos.

</details>

---

## 📝 Historial de versiones

### v1.0.0

- Lanzamiento inicial.
- Registro de gastos e ingresos.
- Integración con Notion.
- Configuración inicial guiada.
- Gestión de categorías.
- Menú de ajustes.

---

<div align="center">

### ¿Te ha resultado útil?

⭐ Apoya el proyecto dejando una estrella en GitHub.

[![TikTok](https://img.shields.io/badge/TikTok-000000?style=for-the-badge&logo=tiktok&logoColor=white)](https://www.tiktok.com/@insideIOS)

Creado por **insideIOS**

</div>
