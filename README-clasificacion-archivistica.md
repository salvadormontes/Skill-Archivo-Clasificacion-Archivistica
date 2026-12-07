# Clasificación archivística

**Skill para Claude | Skills-Archivo**

Diseña, revisa y aplica cuadros de clasificación archivística basados en las funciones y actividades de una organización, tomando como referencia ISO 15489-1:2016 y manteniendo vínculos con la descripción archivística, los productores y las funciones.

## Descripción

La Skill `clasificacion-archivistica` apoya a profesionales de archivos en el análisis funcional y en la construcción, aplicación, revisión y reestructuración de cuadros de clasificación. Su enfoque prioriza las funciones y actividades que originan los documentos, en lugar de reproducir automáticamente la estructura orgánica de una institución.

Forma parte de **Skills-Archivo**, una iniciativa independiente que desarrolla recursos de inteligencia artificial especializados para apoyar el trabajo archivístico.

## ¿Qué permite hacer?

La Skill contempla cuatro modos principales de trabajo:

1. **Diseñar:** elaborar un cuadro de clasificación desde cero o a partir de organigramas, inventarios, mandatos y listas de funciones.
2. **Clasificar:** proponer la ubicación de funciones, actividades, series, expedientes o documentos dentro de un cuadro existente.
3. **Revisar:** analizar un cuadro e identificar solapamientos, vacíos, problemas de codificación, títulos ambiguos o clases poco delimitadas.
4. **Reestructurar:** orientar la transición de un cuadro orgánico a uno funcional mediante una tabla de equivalencias que documente los cambios y conserve la trazabilidad.

## Referencias y articulación archivística

La referencia normativa principal es **ISO 15489-1:2016**, especialmente las cláusulas relacionadas con la comprensión de la actividad, los esquemas de clasificación de la actividad, los controles de documentos, las reglas de acceso, las autoridades de disposición y la clasificación e indización.

La Skill también contempla relaciones con:

- **ISAD(G):** descripción archivística de las agrupaciones y series documentales.
- **ISAAR(CPF):** identificación y descripción de instituciones, personas y familias como productores.
- **ISDF:** descripción de funciones.

Estas referencias se utilizan para orientar la coherencia entre clasificación, descripción, productores y funciones; no implican que la Skill certifique el cumplimiento integral de dichas normas.

## Metodología de trabajo

El flujo de diseño propuesto comprende:

1. Identificar el tipo de organización, su mandato, el marco legal, los sistemas y los soportes documentales.
2. Analizar funciones, actividades y, cuando sea necesario, procesos o transacciones.
3. Estructurar las clases en un modelo jerárquico o relacional, según las necesidades y los sistemas disponibles.
4. Definir códigos estables, títulos claros y notas de alcance.
5. Vincular las clases con requisitos de retención y disposición, reglas de acceso y descripción archivística.
6. Validar el cuadro con las personas que ejecutan las funciones y probarlo con una muestra documental.
7. Establecer revisiones periódicas y conservar las versiones anteriores.

Los niveles función → actividad → proceso/transacción → serie son una estructura habitual de trabajo, no una cantidad de niveles impuesta por ISO 15489-1:2016.

## Principios y controles

- Priorizar funciones y actividades sobre unidades administrativas.
- No inventar mandatos legales, funciones, códigos ni plazos de retención.
- Identificar expresamente la información faltante como `[Dato pendiente: …]`.
- Diferenciar los requisitos de la norma de las recomendaciones de práctica profesional.
- Evitar clases genéricas como «Varios», «Miscelánea» u «Otros», salvo justificación documentada.
- No utilizar la materia o el tema como criterio principal de clasificación; distinguir clasificación de indización.
- Conservar como metadato la clasificación anterior cuando se reclasifiquen documentos.
- Mantener vínculos entre clases, funciones, productores, acceso y disposición.
- Someter los resultados a revisión y validación profesional.

## Estructura del paquete

```text
clasificacion-archivistica/
├── SKILL.md
├── references/
│   ├── fuentes-y-verificacion.md
│   ├── metodologia-cuadro.md
│   └── iso-15489-1-clasificacion.md
└── assets/
    └── plantilla-cuadro-clasificacion.csv
```

### Archivos incluidos

| Archivo | Propósito |
|---|---|
| `SKILL.md` | Instrucciones principales, activadores, modos de trabajo, reglas y formato de salida. |
| `references/fuentes-y-verificacion.md` | Fuentes consultadas, alcance de la verificación y límites documentales. |
| `references/metodologia-cuadro.md` | Procedimiento práctico para diseñar y mantener cuadros de clasificación. |
| `references/iso-15489-1-clasificacion.md` | Síntesis parafraseada de los apartados relevantes de ISO 15489-1:2016. |
| `assets/plantilla-cuadro-clasificacion.csv` | Encabezados para documentar las clases del cuadro. |

## Instalación y uso en Claude

1. Descarga el paquete de la Skill en formato `.skill`.
2. En Claude, abre la sección de **Settings / Capabilities** o el espacio de administración de Skills disponible en tu cuenta.
3. Activa la función de Skills, si está disponible en tu plan y espacio de trabajo.
4. Carga el archivo `.skill` siguiendo las indicaciones de Claude.
5. Una vez habilitada, solicita tareas relacionadas con cuadros de clasificación, análisis funcional, clasificación archivística, series documentales o reclasificación.

La disponibilidad y los nombres de las opciones de configuración pueden variar según la versión, el plan y el entorno de Claude.

## Ejemplos de solicitudes

- «Diseña un cuadro de clasificación funcional para esta institución a partir de su mandato y sus funciones».
- «Revisa este cuadro de clasificación e identifica clases solapadas o ambiguas».
- «Ayúdame a clasificar estas series documentales en el cuadro institucional».
- «Propón una tabla de equivalencias para transformar este cuadro orgánico en uno funcional».
- «Identifica qué datos faltan para vincular estas clases con retención y acceso».

Para obtener resultados fiables, proporciona el contexto institucional, el país, la legislación aplicable, los instrumentos existentes y ejemplos documentales pertinentes.

## Alcance y adaptación nacional

Esta Skill utiliza una referencia internacional como base metodológica. **No garantiza por sí sola el cumplimiento de la legislación archivística de todos los países de América Latina.**

Antes de elaborar una propuesta para una institución, deben identificarse y verificarse:

- El país y la legislación archivística aplicable.
- Las disposiciones de la autoridad archivística competente.
- Las normas de acceso a la información y protección de datos.
- Los mandatos y funciones legalmente atribuidos a la organización.
- Los manuales, políticas y cuadros institucionales vigentes.
- Los plazos y acciones de disposición aprobados por la autoridad competente.

La legislación nacional y los instrumentos institucionales aplicables prevalecen sobre cualquier recomendación general de la Skill. La IA no debe inventar referencias legales ni plazos de conservación.

## Limitaciones de verificación

La documentación del paquete indica que ISO 15489-1:2016 fue consultada para las definiciones y cláusulas señaladas en `references/fuentes-y-verificacion.md`. Las normas relacionadas que allí se enumeran no fueron revisadas íntegramente para esta Skill. Las equivalencias terminológicas en español son de uso profesional y no se presentan como traducción oficial de ISO.

La Skill no sustituye el criterio archivístico, la revisión de especialistas, la validación institucional ni la consulta de fuentes legales oficiales.

## Contribución y mejora

Las observaciones, casos de prueba y propuestas de mejora son bienvenidos. Para contribuir, se recomienda aportar:

- Casos de uso anonimizados y contextualizados.
- Cuadros de clasificación cuya publicación esté autorizada.
- Ejemplos de aplicación en distintos países de América Latina.
- Resultados de pruebas y observaciones de profesionales.
- Correcciones documentadas de referencias o metodología.

No compartas información personal, reservada, confidencial o documentos institucionales sin autorización.

## Proyecto

**Skills-Archivo**  
Iniciativa independiente de recursos de inteligencia artificial especializados para archivística.

**Autor:** Salvador Alberto Montes Jovel  
**Línea profesional:** Ecosistemas digitales, inteligencia artificial y memoria cultural.

Repositorio: https://github.com/salvadormontes/Skills-Archivo

---

*La inteligencia artificial puede apoyar el análisis y la organización archivística; las decisiones profesionales e institucionales requieren evidencia, contexto y validación humana.*
