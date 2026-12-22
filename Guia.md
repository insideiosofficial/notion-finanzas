# Control de gastos e ingresos · Manual de insideIOS

[Volver a la portada](./README.md) · [Ver el vídeo completo · 3:40](https://raw.githubusercontent.com/insideiosofficial/notion-finanzas/main/videos/insideIOS-David-Martin.mp4)

Al terminar podrás registrar una compra en el iPhone y verla en tu propia tabla de Notion. Si quieres, también podrás consultar el gasto mensual desde la pantalla de inicio.

## Índice

| Empieza aquí | Minuto del vídeo |
|---|---|
| 1. [Duplicar la plantilla](#plantilla) | 0:07 |
| 2. [Crear la conexión y dar acceso](#notion) | 0:27 |
| 3. [Instalar el atajo y pegar los dos enlaces](#atajo) | 1:09 |
| 4. [Comprobar el primer gasto](#prueba) | 1:39 |
| 5. [Instalar Scriptable e importar la configuración](#scriptable) | 2:04 |
| 6. [Añadir el widget al iPhone](#widget) | 2:54 |
| 7. [Elegir diseño y presupuesto](#personalizar) | 3:16 |

**¿Ya registras gastos con el atajo?** Empieza en [Scriptable](#scriptable). **¿Solo quieres el widget?** Sigue los pasos 1 y 2 con permiso de lectura y salta a [Scriptable](#scriptable). Si algo falla, consulta [Problemas frecuentes](#ayuda).

Necesitas un iPhone con Atajos, iCloud Drive activado, conexión a internet y una cuenta de Notion. Puedes hacer la parte de Notion en el ordenador. Para pegar los datos privados en Atajos, abre también tu cuenta de Notion en el iPhone.

Las capturas proceden de una instalación real. Los recuadros negros ocultan datos privados. Toca una imagen para verla por separado.

## Plantilla

### 1. Crea tu copia en Notion

1. Abre la [plantilla de Control de Gastos e Ingresos](https://dashing-acapella-b03.notion.site/Control-de-Gastos-e-Ingresos-43dfa6fa0ce580fdae6cdbfd8dc56fae) e inicia sesión.
2. En el iPhone, toca el menú de arriba a la derecha y elige **Duplicar**. Si Safari pregunta si quieres abrir Notion, pulsa **Abrir**. En el ordenador busca **Duplicar** en la parte superior de la página.
3. Elige el espacio de trabajo donde guardarás tus movimientos. Cuando termine la copia, entra en ese espacio y abre la página desde la barra lateral.

![Menú de la plantilla con Duplicar debajo de Buscar](./capturas/duplicar.png)
![Safari pregunta si quieres abrir Notion](./capturas/abrir.png)

**Comprueba tu copia.** Debes poder editar las dos tablas, **Gastos** e **Ingresos**. Conserva los nombres y los tipos de las columnas. La página puede seguir siendo privada.

![Página de Notion con las dos tablas vacías y sus cinco columnas](./capturas/tables.png)

## Notion

### 2.1 Crea una conexión interna

Una conexión permite que el atajo escriba en Notion. Duplicar la página no le concede acceso automáticamente.

1. Abre el [portal de conexiones de Notion](https://app.notion.com/developers/connections). Selecciona el mismo espacio de trabajo del paso 1. Para crear una conexión interna necesitas ser propietario del espacio.
2. En **Conexiones para desarrolladores** (*Developer connections*), pulsa **+ Nueva conexión**.

![Botón azul Nueva conexión del portal de Notion](./capturas/new.png)

3. Escribe un nombre fácil de reconocer, por ejemplo **insideIOS**. Comprueba el espacio de trabajo antes de continuar.
4. En **Método de autenticación** marca **Token de la API**. Elige el vencimiento y pulsa **Crear conexión**. Si eliges una fecha de caducidad, tendrás que renovar el token cuando venza.

![Formulario de nueva conexión con Token de la API seleccionado y datos privados ocultos](./capturas/conexion.png)

### 2.2 Elige qué podrá hacer

En **Configuración** (*Configuration*), busca **Capacidades de contenido**. Ajusta las casillas según lo que vayas a utilizar y guarda los cambios.

| Uso | Leer contenido | Insertar contenido | Actualizar contenido |
|---|---|---|---|
| Atajo, con o sin widgets | Sí | Sí | No |
| Solo widgets | Sí | No | No |

En la grabación también aparece marcada **Actualizar contenido**. Puedes desmarcarla para registrar movimientos nuevos y consultar los gastos.

![Ubicación de las tres casillas de contenido en Notion antes de ajustar los permisos](./capturas/permisos.png)

### 2.3 Indica en qué página podrá trabajar

1. Vuelve a **tu copia** de Control de Gastos e Ingresos. Si solo vas a utilizar el widget, abre únicamente la base **Gastos**.
2. Pulsa **•••** arriba a la derecha de la página y entra en **Conexiones**. Busca el nombre del paso 2.1.

![Opción Conexiones del menú de página](./capturas/more.png)
![Resultado de buscar la conexión insideIOS](./capturas/buscar.png)

3. Selecciona tu conexión. Revisa la página y los permisos del aviso y pulsa **Añadir a la página**. El acceso incluye sus páginas secundarias. Comprueba que **Gastos** e **Ingresos** estén dentro de tu copia si usas el atajo.

![Confirmación de acceso y botón Añadir a la página](./capturas/acceso.png)

**Si no ves Conexiones**, abre la conexión en el portal y entra en **Content access → Edit access**. Selecciona tu copia o las bases que necesites y guarda. Con uno de los dos métodos basta.

### 2.4 Localiza el token

En el portal, abre tu conexión y vuelve a **Configuración → Token de la API**. El icono de los dos cuadrados, a la derecha, copia el token sin tener que mostrarlo. Espera a que el atajo te lo pida para copiarlo.

> [!CAUTION]
> El token funciona como una contraseña. Pégalo únicamente cuando te lo pida el atajo o el script que hayas revisado. No lo envíes por chat ni compartas grabaciones, enlaces privados o archivos de configuración. Si lo has expuesto, regénéralo en Notion y vuelve a configurar las aplicaciones que lo utilizaban.

## Atajo

### 3.1 Añade el atajo al iPhone

1. Desde Safari en el iPhone, abre [Gastos/Ingresos Download](https://www.icloud.com/shortcuts/e81dbf568034476d9677ffcf2d7f9a9d). Si aparece **Obtener atajo**, púlsalo para abrir Atajos.
2. Comprueba el nombre y toca **Añadir atajo** al final de la ficha.

![Ficha de Gastos/Ingresos Download](./capturas/icon.png)
![Botón azul Añadir atajo](./capturas/add.png)

3. En **Atajos → Todos los atajos**, toca la tarjeta verde para ejecutarlo. Los tres puntos abren el editor. Lee la bienvenida y pulsa **OK**.

### 3.2 Introduce los tres datos en orden

Durante la configuración, acepta el acceso a la carpeta de Atajos de iCloud Drive y a la API de Notion si el iPhone lo solicita. Cambia de aplicación para copiar cada dato cuando aparezca su aviso.

**Primero · Token.** Copia el [token de la conexión](#notion), vuelve a Atajos y pégalo. Espera a que aparezca **Token verificado correctamente**. Esta comprobación valida la credencial. Aún falta indicar las tablas.

![Solicitud del token](./capturas/paso5.png)
![Confirmación del token verificado](./capturas/paso14.png)

<a name="enlace-gastos"></a>

**Segundo · Gastos.** Cuando veas este mensaje, vuelve a tu copia en Notion.

![Solicitud del enlace de Gastos](./capturas/paso16.png)

1. Busca **Gastos** y pulsa la flecha diagonal de la tabla para abrirla como página completa. En el ordenador puede aparecer al pasar el cursor sobre la tabla.
2. Comprueba que el título sea **Gastos** y que solo veas una tabla, como en la captura.
3. Pulsa **Compartir → Copiar enlace** o **••• → Copiar enlace** según tu dispositivo. Vuelve a Atajos y pega el enlace completo. No necesitas publicar la tabla ni extraer su identificador.

![Base Gastos abierta como página completa](./capturas/gastos.png)

**Tercero · Ingresos.** Regresa a la página principal de tu copia. Abre ahora **Ingresos** como página completa, comprueba el título, copia su enlace y pégalo en el último aviso.

![Solicitud del enlace de Ingresos](./capturas/paso22.png)

![Base Ingresos abierta como página completa](./capturas/ingresos.png)

**Los enlaces deben ser distintos.** Si sigues viendo las dos tablas juntas, estás en la página general. Abre cada tabla por separado antes de copiar su enlace.

## Prueba

### 4. Registra un movimiento y comprueba el resultado

1. Si se ha cerrado el atajo, vuelve a ejecutarlo. Pulsa **Registrar Gasto**.

![Menú principal con Registrar Gasto, Registrar Ingreso y Ajustes](./capturas/choice.png)

2. Para repetir el ejemplo del vídeo, elige **Comida** y después **Efectivo**.

![Selección del método Efectivo](./capturas/pago.png)

3. Escribe **Hamburguesa** como concepto, introduce **12,50** como importe sin el símbolo € y selecciona la fecha de hoy. Comprueba el resumen y pulsa **OK**.

![Confirmación de la hamburguesa de 12,50 euros pagada en efectivo](./capturas/done.png)

4. Vuelve a Notion y abre **Gastos**. Busca la fila de la hamburguesa. La fecha de tu prueba será la de hoy. Si ya tenías otros gastos, el total de la tabla será diferente.

![Registro real de la prueba en Notion con las cinco columnas y la suma](./capturas/fila.png)

Para probar **Registrar Ingreso**, usa por ejemplo **Nómina** y un importe de **1.500 €** introducido como `1500`. Completa los campos que te pida y busca la fila en **Ingresos**. En **Ajustes → Gestionar categorías** puedes adaptar las opciones. **Restablecer categorías** recupera las originales.

**Si solo querías el atajo, ya has terminado.** Puedes borrar las filas de prueba de Notion. Si quieres comprobar el widget con los mismos valores, conserva la hamburguesa hasta el final.

[Volver al índice](#índice)

## Scriptable

### 5.1 Instala el script en el iPhone

Los widgets consultan **Gastos**. Un ingreso no reduce la cifra que muestran.

1. Instala [Scriptable](https://scriptable.app/) en el iPhone y ábrelo una vez.
2. En Safari, abre el [código completo en texto plano](https://raw.githubusercontent.com/insideiosofficial/notion-finanzas/main/widgets/Widget-Gastos.txt). Mantén pulsada una palabra, elige **Seleccionar todo → Copiar**. Si estás en la [página del archivo en GitHub](./widgets/Widget-Gastos.txt), pulsa **Raw** primero.
3. En Scriptable toca **+**, pega el contenido completo en el editor vacío y toca el título para llamarlo **Widget-Gastos**. No escribas el token dentro del código. Conserva el nombre una vez configurado.

![Editor de Scriptable con el nombre Widget-Gastos y las primeras líneas del script 1.8.3](./capturas/editor.png)

4. Pulsa **▶** en la esquina inferior derecha. Si ya saliste del editor, toca la tarjeta azul del script.

![Botón triangular para ejecutar en el extremo derecho de la barra](./capturas/ejecutar.png)
![Tarjeta Widget-Gastos de la biblioteca de Scriptable](./capturas/run.png)

### 5.2 Conecta la tabla de gastos

![Menú Conectar Gastos con las dos formas de conectar Notion](./capturas/imp.png)

**Si ya utilizas el atajo**, toca **Importar desde Archivos**.

1. En el selector de archivos entra en **Explorar → iCloud Drive → Shortcuts**. La carpeta puede aparecer como **Atajos**.
2. Selecciona **GastosIngresos-Config.json**, el archivo de la derecha en la captura. Si ves una nube, descarga el archivo primero. El otro archivo, **GastosIngresos-Categorias.json**, contiene las categorías.
3. Selecciona el archivo en tu propio iPhone. No tienes que enviarlo ni subirlo a GitHub.

![Carpeta Shortcuts con Categorias a la izquierda y Config a la derecha](./capturas/file.png)

**Si solo quieres el widget**, pulsa **Introducir datos a mano**. Pega el token de lectura en **Token de Notion**. Abre [Gastos como página completa](#enlace-gastos), copia su enlace, pégalo en **Enlace de Gastos** y pulsa **Validar**. Puedes omitir la instalación del atajo.

### 5.3 Confirma la fuente y el límite mensual

1. En **¿Guardar esta conexión?** comprueba que la fuente sea **Gastos**. Si pone **Ingresos**, cancela y revisa el enlace.
2. Toca **Guardar** si solo quieres el resumen. Para añadir un límite, elige **Guardar y fijar presupuesto**, escribe `300` y pulsa **Guardar**. También puedes usar decimales, como `450,50`, sin símbolo € ni puntos de millares.

![Confirmación de la fuente Gastos con las dos opciones para guardar](./capturas/save.png)

Es normal que se abra primero el **resumen mensual**, aunque hayas fijado un límite. Si la hamburguesa es tu único gasto del mes, verás **12,50 €**. Cierra la vista previa con **×**.

![Resumen del mes con 12,50 euros y comparación de tres meses](./capturas/summary.png)

## Widget

### 6. Añádelo a la pantalla de inicio

1. Mantén pulsado un espacio vacío de la pantalla de inicio. Toca **Editar → Añadir widget** y busca **Scriptable**.

![Resultado de la búsqueda de Scriptable en la galería de widgets](./capturas/search.png)

2. Desliza entre los tamaños de **Run Script** hasta ver el rectángulo mediano de la captura. Pulsa **Añadir widget**.

![Widget mediano de Scriptable con el botón Añadir widget](./capturas/mediano.png)

3. Si aparece **Choose a script**, el widget está esperando a que le asignes el script. Mantén pulsado el widget y elige **Editar widget**.
4. Toca **Script**, selecciona **Widget-Gastos** y deja **Parameter** vacío. Toca fuera del panel para guardar y termina la edición de la pantalla.

![Ajustes del widget con Widget-Gastos elegido y Parameter vacío](./capturas/edit.png)

## Personalizar

### 7. Cambia de diseño o de presupuesto

1. Abre **Scriptable** y toca **Widget-Gastos**. Elige un diseño en el menú.
2. Comprueba la vista previa y ciérrala con **×**. Al actualizarse, los widgets que tengan **Parameter** vacío mostrarán tu elección.
3. Para modificar el límite, toca **Cambiar presupuesto**, introduce el nuevo importe y guarda. Para ver la barra de consumo, vuelve a ejecutar el script y elige **Presupuesto**.

![Menú de los cuatro diseños y opción Cambiar presupuesto](./capturas/menu.png)

**Comprueba el ejemplo.** Con un límite de 300 € y un único gasto de 12,50 € este mes, quedan **287,50 €** y has consumido **4,2 %**. En **Categorías · círculo**, Comida representa el 100 % del gasto.

![Widget circular en la pantalla de inicio con el 100 % de los gastos en Comida](./capturas/final.png)

### Cómo mostrar dos diseños a la vez

Añade otro widget mediano y asigna el mismo script a ambos. En **Editar widget → Parameter**, escribe por ejemplo `resumen` en el primero y `categorias:circulo` en el segundo. Cada uno conservará su diseño.

| Valor de Parameter | Resultado |
|---|---|
| Vacío | Sigue la selección de Scriptable. |
| `resumen` | Compara el mes actual con los dos anteriores. |
| `presupuesto` | Usa el límite mensual guardado. |
| `presupuesto:450` | Usa 450 € solo en ese widget. |
| `categorias:barras` | Compara importes por categoría. |
| `categorias:circulo` | Muestra importes y porcentajes. |

## Ayuda

| Qué ocurre | Qué revisar |
|---|---|
| No encuentro la conexión al añadirla. | Comprueba que la conexión y la copia estén en el mismo espacio. Busca el nombre del paso 2.1 en el menú de la página. |
| Token no válido (401). | Copia el token vigente de la conexión. En Atajos abre **Ajustes → Reconfigurar Notion**. Si también usas Scriptable, ejecuta el script y pulsa **Reconfigurar Notion** para importar de nuevo. |
| Faltan permisos (403) o no se encuentra la tabla (404). | Revisa tanto las capacidades como el acceso a la página del [paso 2](#notion). Si duplicaste de nuevo la plantilla o borraste una base, copia los enlaces actuales y reconfigura la conexión. |
| No aparece el gasto. | Revisa la fecha, los filtros y la tabla elegida antes de repetir el registro. La vista de la plantilla puede estar filtrada por año. El widget solo suma los gastos del mes correspondiente. |
| Faltan datos o categorías. | En Notion, verifica que **Fecha** sea de tipo fecha, **Importe** de tipo número y **Categoría** de tipo selección única. |
| Solo aparece el archivo de categorías. | Termina la configuración del atajo y revisa iCloud Drive. También puedes conectar Scriptable manualmente. |
| La vista previa cambia pero el widget sigue igual. | Comprueba que **Script** apunta al mismo script y borra el valor de **Parameter**. Pulsa **↻** si aparece o espera a que iOS actualice el widget. |
| Aparece una lista o barras en lugar del círculo. | Usa el tamaño mediano. El pequeño muestra una lista y una categoría con saldo negativo cambia el círculo a barras. |

**Dónde quedan los datos.** Los movimientos se guardan en Notion. El atajo conserva la configuración y las categorías en iCloud Drive. Scriptable guarda el token en el llavero y puede mostrar el último resumen guardado ante un fallo temporal. **Desconectar** en Scriptable no revoca la conexión de Notion ni borra la configuración del atajo.

[Volver al índice](#índice) · [Portada](./README.md) · [Guía de widgets](./Widgets.md) · [Ayuda oficial de Notion](https://developers.notion.com/guides/connections-and-tokens/internal-connections)
