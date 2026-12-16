# Galgo

**Tableros interactivos en un solo archivo HTML.** Se carga un Excel o CSV, se arma el tablero con gráficos y filtros, y se exporta un HTML que cualquiera abre con doble clic: sin instalar nada, sin licencias y sin internet.

**[🌐 Sitio de Galgo](https://galgo.net.ar/)** · **[▶ Probar Galgo en el navegador](https://galgo.net.ar/galgo.html)** · **[⬇ Descargar galgo.html](https://github.com/lucasfg87/Galgo/releases/latest)** · **[🎬 Ver el video (1 min)](docs/galgo-demo.mp4)**

![Tablero filtrado por clic en una barra](docs/informe-filtrado.png)

## Para qué sirve

Muchos informes terminan en una planilla de Excel o en un PowerPoint con gráficos estáticos: no se pueden filtrar y cada pregunta nueva obliga a rehacerlos. Con Galgo, quien recibe el informe puede explorarlo:

- filtrar por período, entidad o cualquier columna;
- hacer clic en una barra, en una porción o en una etiqueta para filtrar todo el tablero;
- ampliar un gráfico, ver el detalle de registros o copiarlo como imagen.

## Cómo se usa

1. **Abrir `galgo.html`** con Chrome o Edge, con doble clic o desde el link de arriba.
2. **Cargar los datos:** arrastrar un Excel (.xlsx, .xls) o un CSV, o cargarlos a mano. Galgo arma un tablero sugerido al instante. Para probar, están [`ejemplos/cumplimiento_cuentas_bancos.xlsx`](ejemplos/cumplimiento_cuentas_bancos.xlsx) y, para relacionar tablas, [`prestamos.xlsx`](ejemplos/prestamos.xlsx) + [`socios.csv`](ejemplos/socios.csv) + [`libros.xlsx`](ejemplos/libros.xlsx): todos con datos sintéticos.
3. **Armar el tablero:** agregar indicadores, barras, líneas, donas, tablas y textos; moverlos y cambiarles el tamaño en el lienzo, con guías de alineación; elegir colores; sumar filtros y medidas calculadas (por ejemplo, % de cumplimiento).
4. **Exportar el informe:** «Exportar informe» genera un único HTML con los datos adentro, listo para enviar.

Con «Guardar proyecto» se guarda el trabajo para seguir editándolo más adelante, con autoguardado opcional.

![Editor de Galgo](docs/editor.png)

## Funcionalidades

- **Varias tablas relacionadas:** una tabla principal y sus tablas de referencia, unidas por una columna en común, con control de calidad de la relación (porcentaje que coincide, filas sin correspondencia, claves repetidas) y diagrama del modelo.
- **Actualizar datos** en un clic, en el editor y también en el informe ya enviado, con deshacer.
- **Tablero sugerido** a partir de las columnas detectadas: texto, número y fecha. Reconoce períodos como `202601`.
- **Filtrado cruzado** con un clic, como en las herramientas de BI.
- **Perfil de calidad de los datos:** celdas vacías, valores inválidos y filas duplicadas.
- **Medidas calculadas** con fórmulas del tipo `SUMA(cumplen) / SUMA(total)`.
- **Páginas de texto** para notas metodológicas o aclaraciones, con imágenes y botones de acceso desde los objetos.
- **Lienzo libre** con zoom, guías de alineación, deshacer y rehacer.
- **Modo oscuro**, y el informe se adapta al celular.

<img src="docs/celular.png" alt="Informe en el celular" width="260">

## Privacidad

Todo se procesa en la computadora de quien usa Galgo. No hay servidor ni nube: los datos no se envían a ningún lado, tampoco cuando se usa desde el link de GitHub Pages.

Importante: **el HTML exportado lleva los datos adentro.** Quien lo recibe puede ver todas las filas de las columnas incluidas, aunque no aparezcan en los gráficos. Al exportar, Galgo permite elegir qué columnas van.

Qué protege Galgo, qué no protege y cómo reportar un problema de seguridad: [SEGURIDAD.md](SEGURIDAD.md).

## Límites

- Pensado para volúmenes de una hoja de Excel. Con más datos, la velocidad depende de la computadora. No es una herramienta de big data.
- Un CSV se lee de a pedazos, así que no hay un tope de tamaño de archivo: el límite es la memoria que el navegador le deja a la pestaña. Cada millón de filas por diez columnas ocupa unos 250 MB, y Chrome suele dar entre 3.500 y 4.200 MB según la memoria de la máquina. Un CSV de 784 MB con 8.800.000 filas abre y se puede trabajar. Si no entra, Galgo lo dice.
- El informe exportado admite hasta 1.500.000 de filas y 15.000.000 de celdas, contando filas por columnas: con 10 columnas son 1.500.000 filas. Los datos viajan comprimidos, así que un informe de un millón de filas pesa unos 28 MB y se abre en unos segundos. El editor aguanta más que eso, así que Galgo avisa al cargar los datos cuando no van a entrar en un informe.
- Probado en Chrome y Edge, que son los recomendados. El guardado en una carpeta elegida y el autoguardado requieren esos navegadores; en otros, los archivos se descargan.
- En el celular, el informe tiene que abrirse en el navegador. Algunas vistas previas de WhatsApp o del correo no ejecutan el archivo y lo muestran en blanco: en ese caso, usar «Abrir con» → Chrome o Safari.

## Versiones

- **1.15:** trabaja con millones de filas. Los datos se guardan por columna en vez de por fila, así que ocupan alrededor de la mitad de memoria, y los filtros y agrupamientos recorren esas columnas en vez de preguntar celda por celda: con un millón de filas el tablero se redibuja en medio segundo en vez de cuatro. Los CSV se leen de a pedazos, así que ya no hay tope de tamaño de archivo: uno de 784 MB con 8.800.000 filas abre en menos de un minuto, cuando antes avisaba que no podía. El tablero automático ya no incluye la tabla con todos los registros, porque lo que muestra Galgo es información agrupada; los datos tal como se cargaron se ven con «Ver datos» en el panel. De paso el informe se lleva solo las columnas que el tablero usa, así que pesa bastante menos y abre más rápido.
- **1.14:** si un archivo es demasiado grande para el navegador, Galgo lo dice con el tamaño y el límite. Antes avisaba que no había encontrado filas, que hacía pensar que el archivo estaba mal.
- **1.13:** arregla un temblor de la pantalla en el editor. Pasaba en Windows, con la ventana en ciertos altos justos: el tablero se reescalaba, eso hacía aparecer la barra de scroll, la barra cambiaba el ancho disponible, y volvía a reescalarse, muchas veces por segundo.
- **1.12:** los informes abren más rápido. El resumen de cada columna ahora viaja hecho dentro del archivo, en vez de recalcularse al abrirlo: con un millón de filas son casi dos segundos menos.
- **1.11:** los informes con muchos datos pesan alrededor de la cuarta parte, porque los datos viajan comprimidos: uno de un millón de filas pasó de 108 MB a 28 MB. Mientras abre muestra en qué va, en vez de quedarse en blanco. Y el tope pasó de 500.000 a 1.500.000 filas.
- **1.10:** lee archivos CSV grandes, que hasta ahora fallaban arriba de unas 124.500 filas con un error sin explicación; avisa al cargar los datos si no van a entrar en un informe para compartir, así se entera quien lo arma y no quien lo recibe; y avisa si la exportación no se puede completar, en lugar de no hacer nada.
- **1.09:** filtro propio en los indicadores: una tarjeta puede contar solo un subconjunto (por ejemplo, solo los casos cerrados) sin afectar al resto del tablero ni tocar los datos de origen.
- **1.08:** actualiza la librería que lee Excel (SheetJS 0.20.3, corrige [CVE-2023-30533](https://nvd.nist.gov/vuln/detail/cve-2023-30533)); verifica los proyectos e informes antes de abrirlos y avisa con claridad si están dañados; registra la procedencia de las librerías; arranca siempre en modo claro y recuerda el tema que elijas. Ver [SEGURIDAD.md](SEGURIDAD.md).
- **1.07:** arregla el botón «Usar estos datos» al cargar datos a mano, que no respondía desde la 1.05.
- **1.06:** varias tablas relacionadas (una principal y sus tablas de referencia), con control de calidad de la relación y diagrama del modelo; los desplegables de columnas se agrupan por tabla y tienen buscador.
- **1.05:** «Actualizar datos» en el editor y en el informe exportado, con deshacer; la marca Galgo y el pie del informe llevan al sitio.
- **1.04:** clic en la leyenda para filtrar todo el tablero, nombres editables para los valores de la leyenda y opción de mostrar el total de cada barra apilada.
- **1.03:** paneles que se ocultan, lienzo con zoom igual al informe final, guías de alineación al mover objetos, y los informes ya no se dañan si el archivo cambia de codificación al enviarse.
- **1.02:** medidas calculadas, colores por objeto, lienzo libre, deshacer y rehacer, autoguardado, modo foco y copiar gráficos como imagen.
- **1.01:** páginas de texto con imágenes y botones de acceso desde los objetos.
- **1.0:** primera versión.

## Sobre el proyecto

Galgo es un proyecto personal de [Lucas Gómez](https://www.linkedin.com/in/lucas-gomez-data), analista de datos especializado en calidad y gobernanza de datos. Lo desarrollé con asistencia de IA (Claude, de Anthropic): yo definí la necesidad, el diseño funcional y las pruebas; la IA aceleró la programación.

El nombre esconde mis iniciales: Ga**lg**o.

Sugerencias y errores: se pueden dejar en [Issues](https://github.com/lucasfg87/Galgo/issues).

## Licencia

Uso gratuito; no se permite modificarlo ni venderlo. Ver [LICENCIA.md](LICENCIA.md). Incluye Chart.js (MIT) y SheetJS (Apache 2.0): ver [AVISOS-DE-TERCEROS.md](AVISOS-DE-TERCEROS.md).
