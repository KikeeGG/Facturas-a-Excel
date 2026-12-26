# Facturas a Excel

APLICACION COMPLETAMENTE PERSONALIZADA PARA UN CLIENTE

Aplicación de escritorio que lee las facturas en PDF de una tienda y crea el Excel de ventas del mes, sin copiar los datos a mano.

Está hecha en Java para las facturas simplificadas que genera Hitboutik.

> Proyecto de portfolio: todas las facturas y datos usados en las pruebas son inventados.

![Ventana de la aplicación con el resumen de 12 facturas y dos avisos para revisar](docs/ventana.png)

## Qué hace

- **Lee muchas facturas a la vez**, desde una carpeta o eligiendo los PDF.
- **Saca los datos de cada una:** fecha, número, importe, IVA (21 %, 10 % y 0 %), canal de venta y si es formación.
- **Crea un Excel (`.xls`) con el formato ya puesto**, una fila por factura y los totales del mes.
- **Avisa si algo no cuadra:** facturas repetidas, números que faltan, importes que no suman o meses mezclados.

## Cómo usarla

1. Abre la aplicación. Si aún no la tienes, mira [Instalación](#instalación).
2. Escribe el **Nº FS del primer PDF del mes** (por ejemplo, `1041`). Sirve para comprobar que no faltan facturas al principio. Es opcional.
3. Pulsa **1. Elegir carpeta o PDFs…** y selecciona las facturas.
4. Lee el resumen y los avisos.
5. Pulsa **2. Generar Excel…** y elige dónde guardarlo.

Al terminar, la aplicación te dice en qué número debería empezar el mes siguiente.

### Qué significan los avisos

| Aviso | Qué significa | Qué hacer |
|---|---|---|
| **NO INCLUIDAS** | La factura no está en el Excel: no se ha podido leer, está repetida o no cuadra. | Revisa el PDF y añádela a mano si hace falta. |
| **REVISAR** | La factura sí está en el Excel, pero tiene algo raro. También avisa de números que faltan. | Comprueba que el dato es correcto. |

## Instalación

Necesitas Windows y un JDK 17 o superior para crear la aplicación. Quien la use después no necesita tener Java.

1. Descarga el proyecto (**Code → Download ZIP**) y ábrelo en IntelliJ.
2. En la pestaña **Maven → Lifecycle**, ejecuta `clean` y luego `package`.
3. Haz doble clic en `packaging\crear-exe.bat`.

La aplicación queda en `dist\FacturasExcel\FacturasExcel.exe`. Para llevarla a otro ordenador, copia la carpeta `FacturasExcel` entera.

<details>
<summary>Crear un instalador</summary>

Instala [WiX Toolset 3.14](https://github.com/wixtoolset/wix3/releases) (`wix314.exe`), vuelve a abrir la terminal y ejecuta `packaging\crear-instalador.bat`.

Se crea `dist\FacturasExcel-1.0.0.exe`, que añade accesos directos en el Escritorio y en el menú Inicio. No necesita permisos de administrador.

</details>

<details>
<summary>Usarla desde la consola</summary>

Funciona en cualquier sistema con Java 17 o superior, después del paso 2:

```
java -jar target/facturas-excel-1.0.0.jar carpeta_con_pdfs --salida ventas.xls
```

Sin argumentos se abre la ventana.

</details>

## Cómo clasifica las ventas

**Canal de venta**, según lo que aparece en la factura:

| En la factura | Canal |
|---|---|
| `Bizum` y una fecha | Bizum |
| `Pedido` y un número | Stripe - Woocommerce |
| Solo un email | Stripe |
| Nada de lo anterior | Mostrador |

**Formación:** reconoce "Suscripción" y "Curso presencial". El resto se marca con `/`.

**IVA:** solo admite 21 %, 10 % y 0 %. Si la suma no coincide con el importe, la factura no se incluye y sale un aviso.

## Tecnologías

Java 17, Swing, Maven, [Apache PDFBox](https://pdfbox.apache.org) para leer los PDF y [Apache POI](https://poi.apache.org) para crear el Excel.
