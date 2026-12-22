# 📊 Widgets de gastos para iPhone

[Manual con capturas reales](./Guia.md#scriptable) · [Ver el vídeo](https://raw.githubusercontent.com/insideiosofficial/notion-finanzas/main/videos/insideIOS-David-Martin.mp4) · [Portada](./README.md)

Consulta tus gastos de Notion desde la pantalla de inicio. Un único script incluye cuatro diseños y muestra los importes en euros.

**Versión 1.8.3** · [Código para copiar](./widgets/Widget-Gastos.txt) · [Archivo JavaScript](./widgets/Widget-Gastos.js) · [Volver al proyecto](./README.md)

## 1. Prepara tu copia de Notion

- **Si ya registras gastos con el atajo**, pasa al paso 2. Puedes reutilizar su conexión si tiene permiso para leer tu tabla **Gastos**.
- **Si solo quieres el widget**, abre la [plantilla de Notion](https://dashing-acapella-b03.notion.site/Control-de-Gastos-e-Ingresos-43dfa6fa0ce580fdae6cdbfd8dc56fae), pulsa **Duplicar** y elige tu espacio de trabajo. En el paso 3 sigue la opción B.

> [!IMPORTANT]
> Usa tu propia copia. Duplicar una plantilla no concede acceso a una conexión de Notion. Puedes mantener tu copia privada.

## 2. Instala el script

1. Instala [Scriptable](https://scriptable.app/) en el iPhone.
2. Abre el [código en texto plano](./widgets/Widget-Gastos.txt). Si aparece **Raw**, púlsalo. Selecciona y copia todo el código.
3. En Scriptable, pulsa **+** y pega el código en el editor.
4. Ponle el nombre **Widget-Gastos** y guarda los cambios. Si ya lo configuraste con otro nombre, conserva el que usaste y selecciónalo en los siguientes pasos. El nombre importa porque el script lo usa para encontrar tu configuración.
5. Pulsa **▶** para ejecutarlo. Aparecerá el menú **Conectar Gastos**.

## 3. Conecta Notion

Elige **una** de estas opciones.

### Opción A · Importar la configuración del atajo

1. Pulsa **Importar desde Archivos**.
2. Entra en **iCloud Drive → Shortcuts**. La carpeta también puede llamarse **Atajos**.
3. Selecciona `GastosIngresos-Config.json`. Si ves una nube, descarga primero el archivo en la app Archivos.
4. Continúa en el paso 4.

Si solo encuentras `GastosIngresos-Categorias.json`, ese archivo contiene las categorías. Completa la configuración de Notion en el atajo o utiliza la opción B.

### Opción B · Conectar manualmente

Si ya tienes un token con acceso de lectura a **Gastos**, ve directamente al punto 4.

1. Abre el [portal de desarrolladores de Notion](https://app.notion.com/developers/connections) en el espacio donde duplicaste la plantilla. Para crear una conexión interna debes ser propietario del espacio.
2. En **Developer connections → New connection**, escribe **Widget-Gastos**, elige **API token** como método de autenticación y pulsa **Create connection**.
3. En **Configuration**, deja habilitada solo la lectura de contenido para esta conexión dedicada al widget. En **Content access → Edit access**, selecciona tu base de datos **Gastos** y guarda el acceso. Vuelve a **Configuration** para copiar el token.
4. En Scriptable, elige **Introducir datos a mano** y pega el token en **Token de Notion**.
5. En tu copia de Notion, abre la tabla **📉 Gastos** como página completa mediante la flecha diagonal de la tabla. Pulsa **••• → Copiar enlace**. Evita copiar el enlace de la página general o el de **Ingresos**.
6. Vuelve a Scriptable, pega el enlace en **Enlace de Gastos** y pulsa **Validar**.

[Consultar la guía oficial de conexiones de Notion](https://developers.notion.com/guides/connections-and-tokens/internal-connections)

## 4. Confirma la tabla y el presupuesto

Cuando aparezca **¿Guardar esta conexión?**, comprueba que la fuente sea **Gastos**. Si aparece **Ingresos**, cancela y revisa el enlace.

- **Guardar** te permite empezar con el resumen mensual.
- **Guardar y fijar presupuesto** te permite introducir un límite mensual, por ejemplo `300` o `450,50`. Escribe el importe sin el símbolo € ni separadores de miles.

Cierra la vista previa con **×**. Para elegir otro diseño, vuelve a ejecutar el script.

## 5. Añade el widget a la pantalla de inicio

1. Mantén pulsada una zona vacía de la pantalla de inicio del iPhone.
2. Pulsa **Editar → Añadir widget** y busca **Scriptable**.
3. Elige el tamaño **mediano** para ver los gráficos completos. Pulsa **Añadir widget**.
4. Mantén pulsado el widget y selecciona **Editar widget**.
5. En **Script**, elige **Widget-Gastos**. Deja **Parameter** vacío y toca fuera para guardar.

[Ver las instrucciones de Apple para añadir widgets](https://support.apple.com/es-es/118610)

## 6. Elige el diseño

Abre Scriptable y ejecuta **Widget-Gastos**. Toca **Resumen**, **Presupuesto**, **Categorías · barras** o **Categorías · círculo**. El script guarda tu elección y abre una vista previa. Los widgets con **Parameter** vacío usarán ese diseño cuando se actualicen.

**¿Quieres ver varios diseños a la vez?** Añade otro widget de Scriptable, elige el mismo script y escribe un valor en **Parameter** para fijar su diseño.

| Parameter | Qué muestra |
| --- | --- |
| Déjalo vacío | Último diseño elegido en Scriptable. Al principio se muestra el resumen. |
| `resumen` | Gasto del mes y comparación con los dos meses anteriores en tamaño mediano. |
| `presupuesto` | Gasto, porcentaje consumido y saldo disponible o exceso según el límite guardado. |
| `presupuesto:450` | Presupuesto de 450 € exclusivo de ese widget. |
| `categorias:barras` | Gasto por categoría del mes actual. |
| `categorias:circulo` | Distribución del gasto con importes y porcentajes. |

En tamaño pequeño, las categorías aparecen en una lista compacta. Si alguna categoría tiene un total negativo, el diseño circular pasa a la vista de barras en tamaño mediano.

## Comprueba que funciona

Por ejemplo, si tu único gasto de este mes es de **10 €** y has fijado un presupuesto de **300 €**, al actualizarse el widget de presupuesto verás **10 € gastados**, **290 € disponibles** y **3,3 % consumido**.

## Solución de problemas

| Qué ocurre | Qué revisar |
| --- | --- |
| Cambio el diseño y sigue igual | Comprueba que **Parameter** esté vacío y que hayas elegido el mismo script. Pulsa ↻ si aparece. iOS determina cuándo se actualiza el widget. |
| Aparece un error 401 | Revisa el token y ejecuta **Reconfigurar Notion**. |
| Aparece un error 403 o 404 | Revisa la lectura de contenido, el acceso a tu copia de **Gastos** y el enlace de la tabla. Si duplicaste de nuevo la plantilla, actualiza la conexión. |
| Veo 0 € | Comprueba la tabla seleccionada, la fecha del movimiento y el importe. El widget consulta los gastos del mes actual y los dos anteriores. |
| Faltan datos o categorías | Conserva los nombres y tipos de las propiedades **Fecha** (fecha), **Importe** (número) y **Categoría** (selección). |
| Aparece «Sin actualizar» | Ante un fallo temporal, el widget puede mostrar los últimos totales guardados del mismo mes. Revisa la conexión y vuelve a intentarlo. |

## Ajustes y privacidad

- **Cambiar presupuesto** modifica el límite guardado. Los widgets con un límite explícito como `presupuesto:450` conservan su propio importe.
- **Reconfigurar Notion** permite importar de nuevo el archivo o introducir otros datos. Úsalo si cambias la conexión del atajo. Después, revisa el presupuesto y el diseño.
- **Desconectar** borra la configuración y los totales guardados por este script. El archivo del atajo y tus registros de Notion se conservan.

> [!WARNING]
> El script guarda el token, la configuración y los totales en el llavero de Scriptable. El archivo `GastosIngresos-Config.json` también contiene el token. Nunca lo subas a GitHub ni muestres el token en vídeos, capturas o consultas de soporte.
