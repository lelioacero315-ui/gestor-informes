# Gestor de Informes — Contrato CPS No. 1681 de 2026

**Gobernación de Casanare — Dirección de Talento Humano**
Contratista: LELIO EDUARDO ACERO PINTO · Supervisora: NINI JHOANA MARIÑO BERNAL

Aplicación web (un solo archivo `index.html`) para preparar los informes mensuales del contrato: se registran las 11 obligaciones, se cargan los documentos de soporte y se generan los tres entregables con el formato oficial.

**App en línea:** https://lelioacero315-ui.github.io/gestor-informes/

**Versión vigente: v55 · 18/12/2026** — Revisión de retención y documentos .doc en HTML (ver [Versión](#versión))

---

## Datos del contrato

| Concepto | Valor |
|---|---|
| Contrato | SECOP II CAS-GEN-CDPSP-0120-2026 · No. interno 1681 de 2026-08-03 |
| Acta de inicio | 4 de agosto de 2026 |
| Valor inicial | $13.119.321,00 (3 cuotas de $4.373.107,00) |
| Adición y Prórroga No. 1 | $6.559.660,50 · 1 mes y 15 días · CDP 2604061 del 27-10-2026 |
| Valor total | $19.678.981,50 |
| Terminación | 18 de diciembre de 2026 (antes: 3 de noviembre de 2026) |

| Informe | Periodo | Valor del acta | Pagado acumulado | Ejecución |
|---|---|---|---|---|
| No. 1 | 04/08 – 03/09/2026 | $4.373.107,00 | $4.373.107,00 | 33,33 % |
| No. 2 | 04/09 – 03/10/2026 | $4.373.107,00 | $8.746.214,00 | 66,67 % |
| No. 3 | 04/10 – 03/11/2026 | $4.373.107,00 | $13.119.321,00 | 66,67 % (sobre el valor con la adición) |
| No. 4 | 04/11 – 03/12/2026 | $4.373.107,00 | $17.492.428,00 | 88,89 % |
| No. 5 | 04/12 – 18/12/2026 | $2.186.553,50 | $19.678.981,50 | 100 % |

---

## Qué genera

| Archivo | Contenido |
|---|---|
| `INFORME ACTIVIDADES No. N.xlsx` | Informe de actividades (pestaña "INF. No. N", logo CONTRACTUS, escala 55 %) |
| `INFORME ACTIVIDADES No. N.docx` | Carta a la Secretaria General con la tabla ACTIVIDADES / ANEXOS |
| `ACTA RESUMEN FO-GD-11 No.N.docx` | Acta FO-GD-11 V.05 con las imágenes de evidencia incrustadas por obligación |

## Cómo se usa

1. **⚙️ Config:** número de informe, fechas del período y fecha de radicación. Guardar.
2. **📎 Docs:** arrastrar o seleccionar los soportes (se pueden cargar varios a la vez) y asignar cada uno a una o varias obligaciones.
3. **✍️ Actividades:** en cada obligación, pulsar **✨ Generar**. La descripción se redacta en prosa con el contenido de cada soporte asignado a esa obligación (radicados, fechas, personas, cifras); los avisos en ámbar indican qué revisar. Luego se pulsa **💾 Guardar actividad**.
4. **📅 Bitácora** (opcional): registro diario de actividades con su soporte.
5. **⚡ Generar:** descargar el Excel, el Word Carta y el Acta FO-GD-11.
6. **Al terminar el informe:** **➕ Nuevo informe** (descarga un respaldo, archiva el informe y deja la app lista para el próximo periodo).

## Archivos que acepta

- **PDF** (digital o escaneado): hasta 6 páginas como imagen y extracción de texto
- **Imágenes:** JPG, PNG, WEBP, GIF y BMP (se reducen automáticamente). Las fotos HEIC del iPhone se deben exportar primero como JPG.
- **Excel:** XLSX, XLSM, XLS, ODS y CSV (la tabla se convierte en imagen)
- **Word:** DOCX (texto e imágenes pegadas) y DOC (texto)
- **TXT**

## Dónde quedan los datos

Todo se guarda **en el navegador del equipo**: los datos de las actividades en localStorage y las imágenes y el texto de los documentos en IndexedDB. No se envía nada a ningún servidor.
- Si se borran los datos de navegación, se pierde la información. Conviene descargar los informes al terminar cada período.
- Los datos no pasan de un navegador a otro (Edge ↔ Chrome) ni de un equipo a otro.

---

## Cómo actualizar la app en GitHub

1. Entrar a https://github.com/lelioacero315-ui/gestor-informes
2. Pulsar **Add file → Upload files**.
3. Arrastrar el `index.html` nuevo (y este `README.md`). GitHub reemplaza los archivos que tengan el mismo nombre.
4. Escribir un mensaje, por ejemplo `v47 — Adición y Prórroga No. 1`, y pulsar **Commit changes**.
5. Esperar 1–2 minutos a que GitHub Pages publique (pestaña **Actions** → en verde ✓).
6. Abrir la app y pulsar **Ctrl + Shift + R** en Edge para forzar la versión nueva.

Para confirmar que se cargó la versión nueva: mira la etiqueta de versión arriba a la izquierda (ej. **v55 · 18/12/2026**). Si aparece en amarillo «⬆ Hay versión nueva», pulsa **🔄 Actualizar**. También puedes hacer clic derecho → *Ver código fuente*. Debe aparecer `<!-- v55-retencion-doc-html-2026-12-18 -->` cerca del inicio.

> Si GitHub Pages no está activo: **Settings → Pages → Source: Deploy from a branch → Branch: `main` / `(root)` → Save**.

## Requisitos técnicos

- Edge o Chrome actualizados
- Conexión a internet al cargar documentos: PDF.js, SheetJS y Mammoth se descargan de cdnjs, con jsdelivr como respaldo
- Las plantillas (Excel, Word Carta, FO-GD-11) y los logos van incluidos dentro de `index.html`

## Versión

**v55 (2026-12-18)** — Revisión de retención y documentos .doc en HTML
- Lee el libro de diferencias de retención en la fuente (mes, régimen, servidores y cada caso con su causa: falta de retención, novedad del mes, deducciones) y la sustentación técnica de la retención de un servidor.
- Los .doc que en realidad son HTML se leen como texto limpio, con las tablas celda por celda.
- Avisos y compromisos del Acta por la retención no practicada antes del cierre de la nómina.

**v54 (2026-12-17)** — Compromisos del Acta según el periodo
- Si el campo «Compromisos» del Acta está vacío, ya no se repiten los compromisos fijos del Acta No. 1: se arman con lo que queda pendiente en los soportes del periodo (PQRSD con término ampliado o trasladadas sin respuesta de fondo, ciclos de aportes por verificar, afiliaciones por confirmar, diferencias de prima por revisar) y, en el informe final, la entrega de soportes para el cierre del contrato.

**v53 (2026-12-17)** — Base de afiliación y PASIVOCOL en diciembre
- Lee la base de datos de trabajadores para afiliación (hoja DATOS): número de trabajadores, cargos (en plural), base salarial (IBC) y fecha de inicio de cobertura; la redacción la presenta como afiliación a COMFACASANARE de los trabajadores del proyecto vial de la Secretaría de Infraestructura.
- En diciembre, las Actividades 2 y 9 dejan constancia de que PASIVOCOL ya no se alimenta con información y no hubo archivos por cargar.
- Las etiquetas de la columna ANEXOS empiezan siempre en mayúscula.

**v52 (2026-12-17)** — Informe final (No. 5)
- Lee circulares (número, fecha, destinatarios y asunto), formularios de afiliación a COMFACASANARE, cruces de aportes a pensión por PQRSD y respuestas recibidas («RP MEMORANDO No. 1035 - MEMO No. 492»).
- En la Actividad 8, cada PQRSD sale una sola vez con todo su trámite: memorando a otra dependencia, respuesta recibida, oficios a los peticionarios, ampliación del término y cruces de aportes.
- Los asuntos tomados de correos se limpian (línea completa, sin mayúsculas sostenidas); la circular va en femenino.
- Actividad 10 del Informe No. 5: deja constancia de que es el informe final del contrato.

**v51 (2026-12-07)** — Prima de navidad de públicos y oficiales
- Lee el libro de prima de navidad con los dos regímenes: oficiales contra el articulado de la convención (cuántos cuadran exacto con KACTUS) y públicos contra el artículo 33 del Decreto 1045 de 1978 (cuántos quedan dentro de la banda), más el hallazgo principal (faltante y retención de más).
- Los derechos de petición escaneados sin número de PQRSD se reconocen por el nombre del archivo («DERECHO PETICION …»).

**v50 (2026-12-07)** — Prenómina KACTUS, prima de navidad y aviso de periodo
- Aviso amarillo cuando el informe en curso está en un periodo anterior al que toca por la fecha, con el botón «Usar Informe No. N en este informe» (cambia número y fechas, conserva soportes y textos).
- Lee el «Listado de Prenómina x Identificación» de KACTUS: prenómina del mes (servidores, devengado, descuentos, neto, vacaciones, incapacidades, salud, pensión, FSP y retención) y liquidación de la prima de navidad (valor, retención sobre primas y neto).
- Lee el libro de prima de navidad contra el articulado (cuántos servidores cuadran con KACTUS y cuáles quedan por revisar), el Informe Oficial PASIVOCOL (registros por formulario y avance) y oficios y memorandos que no tienen el número en el nombre del archivo (fecha, destinatario y PQRSD relacionadas).
- Los PDF se leen hasta 150 páginas; aviso cuando la prenómina es de un mes distinto al del informe.

**v49 (2026-12-07)** — Informe por fecha y soportes asignados
- En un navegador sin informe configurado, la app fija sola el informe que toca por la fecha (hoy: Informe No. 4, del 04/11 al 03/12/2026, noviembre) en vez del Informe No. 1 de agosto.
- Ya no se rellenan las actividades con los textos del Informe No. 1; los que la app había puesto sola se quitan.
- Al cargar un soporte, la app propone sus obligaciones según el tipo de documento (se confirman o cambian en «Asignar»).
- ✨ Generar avisa en ámbar cuando la actividad no tiene soportes asignados o hay soportes sin ninguna obligación.

**v48 (2026-11-03)** — Resultados de la auditoría de nómina y antecedentes con la adición
- Los libros de auditoría de nómina aportan sus resultados a las actividades 4, 5 y 6: servidores, devengado, novedades, conformes y por revisar en seguridad social, bases de parafiscales, retención reportada frente a la calculada, deducciones no aplicadas y descuentos sobre el tope (con aviso).
- Los Excel se leen hoja por hoja (máx. 40.000 caracteres por hoja), para que las hojas de resumen del final no se pierdan.
- Las imágenes de los Excel en el Acta muestran primero las hojas de resultados (RESUMEN, NÓMINA, LIQUIDACIÓN, PROC1) y no las de instrucciones.
- Word del informe: desde el Informe No. 3, la tabla de antecedentes muestra el plazo de 4 meses y 15 días, la terminación del 18/12/2026 y el valor de $19.678.981,50.

**v47 (2026-11-03)** — Adición y Prórroga No. 1
- Valor del contrato: $13.119.321,00 + adición $6.559.660,50 = $19.678.981,50 (CDP 2604061 del 27-10-2026). Nueva terminación: 18 de diciembre de 2026.
- Estado financiero del Word: fila ADICIONAL, total, valor pagado y por ejecutar con la adición desde el Informe No. 3 (los informes 1 y 2 conservan el valor inicial). Los valores muestran centavos.
- Ejecución automática = valor pagado ÷ valor total: 33,33 % / 66,67 % / 66,67 % / 88,89 % / 100 %.
- Periodos: Informe 4 del 04/11 al 03/12 y Informe 5 del 04/12 al 18/12 (medio mes, $2.186.553,50). No se crea un informe después del 18/12.

**v46 (2026-11-03)** — Descripción a partir de cada soporte
- Cada actividad relata en prosa todos los soportes que tiene asignados (ya no repite textos del informe anterior ni lista nombres de archivo).
- Lee formatos nuevos: correo de la Registraduría (oficio, reporte, solicitud de complemento, fechas y plazo), CETIL, planillas de aportes «Planilla Resumen», libros de auditoría de nómina, actualización de aportante (ICBF/SENA) y respuestas de fondos de pensiones anexas a los oficios.
- Actividades 5 y 6 sin frases fijas del Banco de Maquinaria cuando los soportes no son de esa nómina.
- Avisos nuevos: .zip que no se leen, libros de auditoría sin valores calculados y soportes con fecha fuera del período.

**v45 (2026-11-02)** — Redacción de descripciones
- El botón ✨ Generar redacta cada actividad con las frases del Informe No. 1, pero solo con los párrafos que tienen datos en los soportes: ya no quedan `[CORCHETES]` en el texto.
- Lee el reporte de la Registraduría, los certificados de estado de cédula, oficios y memorandos (con su asunto), la nómina, la liquidación, la planilla PILA y los libros de retención por procedimiento 1.
- Los avisos (archivos de otro mes, diferencias entre nómina, PILA, liquidación y retención) salen en ámbar debajo del botón, no dentro del texto.
- La columna ANEXOS del Word y del Excel usa la descripción de cada soporte (ya no «Soporte»).

**v44 (2026-10-21)** — Marca de versión
- Etiqueta con la versión y la fecha en el encabezado (ej. «v44 · 21/10/2026»).
- Si hay una versión más nueva publicada en GitHub, la etiqueta se pone en amarillo y avisa que hay que pulsar 🔄 Actualizar.

**v43 (2026-10-21)** — Acta igual al original e informes archivados
- Acta FO-GD-11 idéntica al formato de la entidad: TEMA, LUGAR, OBJETIVO, AGENDA/ACTIVIDADES y DESARROLLO como lista numerada (sin filas adicionales).
- Selector **Informe** en la barra superior: muestra número y mes de cada informe (en curso o archivado) y botón **➕ Nuevo informe**.
- Informes archivados en **solo lectura**: se pueden revisar actividades y soportes y descargar el Excel, el Word y el Acta, pero no modificarlos.
- Config → **Mes del informe** (automático según el periodo, editable).

**v42 (2026-10-21)** — Guardar, actualizar y siguiente informe
- Botón **💾 Guardar** en el encabezado y autoguardado mientras se escribe (también al cerrar u ocultar la app).
- Botón **🔄 Actualizar**: guarda y recarga la app con la última versión publicada.
- Config → **Descargar respaldo / Restaurar respaldo**: copia completa en un archivo .json (actividades, configuración y soportes con sus imágenes).
- Config → **Iniciar siguiente informe**: descarga un respaldo, archiva el informe actual en «Contratos guardados» y deja la app limpia con el periodo siguiente.

**v41 (2026-10-21)** — Formatos idénticos a los originales
- Acta Resumen sobre el formato oficial FO-GD-11 (encabezado, márgenes 2 cm, Arial 11, tabla, Compromisos, ASISTENTES y pie), con el contenido al estilo del Acta No. 1: sección por obligación, evidencia documental y pies «Ilustración N» numerados por Word.
- Word del informe sobre el INFORME ACTIVIDADES No. 1: el estado financiero ahora es una tabla con los valores de cada pago.
- Excel sobre el INFORME ACTIVIDADES No. 2: conserva tildes, ajusta el alto de filas y nombra la hoja «INF. No. N».
- Los archivos abren en Word y Excel sin reparación.
- Nuevos campos: pie de ilustración, páginas que van al Acta y obligación donde se muestra cada evidencia; anexos por actividad; contenido del Acta (tema, objetivo, metodología, hallazgos, compromisos); % de ejecución física.

**v40 (2026-10-20)**
- Corregido el bloqueo al cargar archivos: las imágenes se guardaban en localStorage y lo llenaban.
- Ahora se cargan PDF, imágenes, Excel, Word y TXT.
- El generador de descripción trabaja sobre el texto exacto del Informe No. 1 y deja entre corchetes los datos que faltan.
- En el Acta FO-GD-11, las imágenes conservan su proporción real.
