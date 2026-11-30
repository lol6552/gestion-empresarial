# Entrega de la descarga directa de PDF de facturas

## Solicitud y aceptación

- Chrome para iPhone mostraba la factura, pero al guardarla desde el visor se observó un archivo de 0 bytes. La causa exacta sigue sin confirmarse.
- «Ver PDF» conserva la URL habitual y abre el visor en otra pestaña. «Descargar PDF» envía un GET a la misma ruta con `?descargar=1`. Flask entrega el PDF como adjunto con el número de factura como nombre.
- La regresión comprobó HTTP 200, `application/pdf`, disposición `inline` o `attachment`, nombre habitual, cabecera `%PDF-`, final `%%EOF` y coincidencia con el PDF temporal completo. También comprobó `?descargar=0` y HTTP 404 para una factura inexistente en ambos modos.

## Candidato

- Desarrollo y pruebas por Agente 1. Revisión independiente pendiente.
- Worktree `APP_V2_facturas_pdf`, en revisión detached sobre `mesa-de-pruebas`, con base `1e40d4f675603d3714b43d6edd96640ee91ebbba`.
- Los cambios previos en README, informes, protocolos y notas quedaron en el worktree original. El candidato usa las plantillas de impresión, el generador y la configuración existentes. Sin eliminaciones previstas ni commit del candidato.

## Archivos

| Archivo | Finalidad | SHA-256 del archivo de trabajo |
| --- | --- | --- |
| `routes/facturas.py` | Selecciona la disposición del PDF a partir de la consulta. | `99c697a456363e113716b45bc0170ac895f896baba7172ce1db89528ea7c22df` |
| `templates/facturas/lista.html` | Añade los enlaces 📄 y ⬇️ con nombres accesibles y alinea las cinco acciones en una fila con áreas táctiles de 44 px y desplazamiento horizontal. | `86384b7692acb6b320006c60387f9fd194539f24f426fa1df2723644569fe581` |
| `tests/test_facturas_integracion.py` | Comprueba la alineación de las cinco acciones, el listado, las respuestas HTTP y la generación real en el entorno aislado. | `96cb4710b7741d0ed1609fd17fdc595d1cea46481ce5fea4f962f4d2f06e5c05` |
| `docs/ENTREGA_DESCARGA_PDF_FACTURAS.md` | Registra el candidato y la validación. | Huella externa en la entrega al revisor. |

## Validación

| Responsable | Entorno | Comando | Resultado | Omisiones |
| --- | --- | --- | --- | --- |
| Agente 1 | Windows 11 AMD64, Python 3.12.16, Node 24.11.0 | `python -B -m pytest -q -rs -p no:cacheprovider` | Código 0, 17 pruebas y 39 subpruebas pasaron. | 2 casos propios de Linux, `dir_fd` y enlaces simbólicos. |
| Agente 1 | Docker Linux AMD64 | `python -B -m pytest -q -rs -p no:cacheprovider` | NO EJECUTADO para la alineación horizontal. Docker se detuvo al exportar la imagen derivada de pruebas. | Suite completa de Linux pendiente. |

- Chromium 159.0.8154.6 con Playwright 1.65.2. La regresión verifica la alineación de las cinco acciones y la posibilidad de pulsar los enlaces PDF con un ancho de 1.280 px y de tocarlos con un ancho de 320 px. Las solicitudes a Google Fonts se bloquearon durante esta prueba del listado.
- SQLite, datos del emisor y PDF de prueba quedaron aislados en temporales. Se comprobó la ausencia de redirecciones en los árboles de origen seleccionados. Las integraciones conservaron el protector existente.
- La compilación preliminar de Docker incluyó dos firmas versionadas del árbol. Se retiró esa imagen local sin usarla para ejecutar pruebas. El contexto definitivo se preparó por lista explícita y se verificaron en la imagen la ausencia de las firmas y de SQLite y las tres huellas del código y las pruebas.
- Imagen del candidato con los iconos en fila, construida con el Dockerfile vigente: `sha256:3347f6ccf2c2d84c4eab472027f4bf6764a74139083d740693d62e060891a6c8`. El disco `C:` se quedó sin espacio durante la exportación de la imagen derivada y Docker Desktop no se recuperó tras dos intentos de arranque. El primer intento de Windows también se interrumpió por falta de espacio. La suite completa de Windows pasó al usar temporales en `D:` y la demo en Chrome se comprobó desde una copia aislada en ese disco.
- Durante la validación inicial de la ruta en Windows, el cliente Flask recibió `FACTURA-012.pdf` de 185.802 bytes en ambos modos. La factura se abrió con PyMuPDF 2.2 y se revisó visualmente la página renderizada. Se comprobaron el número de factura y los importes `35.00`, `7.35` y `42.35`.
- Una segunda factura ficticia con 80 partidas devolvió 193.604 bytes y cuatro páginas en ambos modos. PyMuPDF renderizó las cuatro páginas y verificó las 80 partidas y la igualdad del texto de cada página entre los dos modos.
- Dependencias resueltas en Windows para la suite y el proyecto: `blinker 1.9.0`, `click 8.5.1`, `colorama 0.4.6`, `Flask 3.1.3`, `Flask-SQLAlchemy 3.1.1`, `greenlet 3.5.6`, `iniconfig 2.3.1`, `itsdangerous 2.2.0`, `Jinja2 3.1.6`, `MarkupSafe 3.0.4`, `packaging 26.4`, `Playwright 1.65.2`, `pluggy 1.7.0`, `Pygments 2.21.0`, `pytest 9.2.0`, `SQLAlchemy 2.1.9`, `typing-extensions 4.16.0`, `tzdata 2026.6`, `Werkzeug 3.1.9`.

## Revisión

- `git diff --check` pasó. Alcance limitado a las facturas, sus pruebas y esta entrega.
- Dictamen del candidato **PENDIENTE DE REVISIÓN**. La publicación queda pendiente de la suite en Docker Linux y de la validación con un Agente 2 independiente.

## Autorizaciones y estado

- Candidato local sin commit, publicación ni despliegue. Las autorizaciones y la verificación de copias corresponden a la fase de publicación.
- Tras el despliegue, abrir el listado con Chrome en el iPhone afectado, pulsar «Descargar PDF» y verificar en Archivos el nombre, que pese más de 0 bytes y que se abra con todas sus páginas.
