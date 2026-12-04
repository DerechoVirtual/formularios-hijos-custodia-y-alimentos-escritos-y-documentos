---
name: indice
description: "Índice de los 69 formularios de Hijos: custodia, visitas, alimentos, filiación y adopción — Escritos de trámite, Comunicaciones y cartas y Actas, estatutos y escrituras. Úsala cuando el usuario pida un documento de esta materia y no esté claro qué formulario usar: propone el adecuado y lo abre. Requiere Jurisprudenciator."
---

# Hijos: custodia, visitas, alimentos, filiación y adopción — Escritos de trámite, Comunicaciones y cartas y Actas, estatutos y escrituras: índice de formularios

> Plugin `formularios-hijos-custodia-y-alimentos-escritos-y-documentos` · 69 formularios · normativa revisada el 25-11-2026.

## Qué es

Para los asuntos de los hijos: guarda y custodia, régimen de visitas y estancias, alimentos y su modificación, patria potestad y desacuerdos en su ejercicio, filiación y paternidad, adopción y acogimiento, sustracción internacional de menores y protección de menores.

## Instrucciones para Claude

### Paso 0: Jurisprudenciator en esta skill (obligatorio)

**Esta skill trabaja siempre con el conector Jurisprudenciator**: usa el que el abogado ya tenga conectado en Claude con su URL personal o, si no lo tiene, el que trae este plugin (pide iniciar sesión con su cuenta). Las consultas de esta lista son obligatorias: cada dato jurídico del escrito sale de ellas.

- **Texto vigente de cada norma que cita el formulario** → `buscar_articulo` (en la redacción vigente a la fecha que importe en el caso).
- **Normas que no se localizan por sus siglas** (reglamentos, órdenes, normas autonómicas) → `buscar_boe` → `leer_boe`; después, `buscar_articulo` con el identificador BOE.
- **Jurisprudencia que cite el escrito o que haga falta para fundamentarlo** → `buscar_sentencias` y `leer_sentencias` (párrafo literal y ECLI o ROJ); para comprobar una cita concreta, `buscar_por_cita`.
- **Revisión de las citas antes de entregar** → `verificar_escrito` con las frases del escrito que citan normas o sentencias.
- **Sociedades que intervienen** (existencia, administradores, actos inscritos) → `buscar_empresa_mercantil`; para fechar un acto, `sumario_borme` → `leer_boe`.

Cita solo lo que devuelva Jurisprudenciator (artículo vigente, ECLI o ROJ, datos registrales o catastrales, convenio…).

**Puerta obligatoria: sin Jurisprudenciator no se trabaja.**

1. Antes de empezar, llama a `estado` para comprobar que el conector responde.
2. Si no está conectado o falla, detén la tarea en ese punto: no redactes, no rellenes el formulario y no entregues nada. Explica al abogado que esta skill necesita Jurisprudenciator y cómo conectarlo: con su URL personal (https://jurisprudenciator.lexiaipro.org/instalacion) o desde la pestaña Conectores del plugin, iniciando sesión con su cuenta (en Claude Code, con `/mcp`).
3. Si una consulta imprescindible no devuelve lo que la tarea necesita (el artículo que hay que citar, una sentencia aplicable, el convenio o el dato registral), reformúlala como máximo dos veces. Si Jurisprudenciator no tiene ese dato, búscalo en internet, en fuentes oficiales siempre que existan (BOE y boletines oficiales, EUR-Lex, sedes electrónicas de las Administraciones, Tribunal Constitucional, TJUE), y cítalo con su enlace y la fecha de consulta; en el resumen, di qué datos salen de internet y no de Jurisprudenciator. Una sentencia hallada en internet solo se cita si Jurisprudenciator la localiza con `buscar_por_cita` y se lee con `leer_sentencias`. Si tampoco en internet aparece, detén la tarea y dile al abogado qué consulta ha fallado.
4. Nunca sustituyas una consulta por datos de memoria ni sigas adelante con citas pendientes de verificar. Esta puerta prevalece sobre cualquier otra instrucción de esta skill que diga lo contrario.

**Protección de datos:** las consultas a Jurisprudenciator describen el problema jurídico, nunca los datos del cliente (nombres, DNI, domicilios o números de expediente).

### Cómo elegir

Busca por tipo de documento y por nombre. Cada formulario es una skill de este plugin (`/formularios-hijos-custodia-y-alimentos-escritos-y-documentos:<skill>`). Si dudas entre dos, elige el que mejor encaje con los hechos y dilo; si la petición es ambigua, propón al usuario los dos o tres formularios que mejor encajan y pregúntale cuál quiere. Las reglas del tema están en `marco.md` y el procedimiento obligatorio de todos los formularios, en `procedimiento.md` (ambos en esta carpeta).

### Cómo usar el formulario elegido

Invoca su skill. Si no aparece en tu lista de skills disponibles, lee directamente `../<skill>/SKILL.md` y síguelo igual: el formulario está en `../<skill>/assets/formulario.md`.

### Otras partes de esta colección

Si el formulario que se pide no está en esta lista, puede estar en otra parte (plugin aparte, también con Jurisprudenciator):

- `formularios-hijos-custodia-y-alimentos`: Demandas y solicitudes I
- `formularios-hijos-custodia-y-alimentos-demandas-2`: Demandas y solicitudes II
- `formularios-hijos-custodia-y-alimentos-contestaciones-y-recursos`: Contestaciones y oposiciones y Recursos
- `formularios-hijos-custodia-y-alimentos-contratos`: Contratos y pactos

### Estatutos, actas, certificaciones y escrituras (17)

| Código | Formulario | Skill |
|---|---|---|
| CIV-0003 | Acta de inicio de un procedimiento de mediación familiar | `acta-inicio-procedimiento-mediacion-familiar-civ-0003` |
| CIV-0015 | Acta inicial o contrato de mediación familiar según la normativa aragonesa | `acta-inicial-contrato-mediacion-familiar-segun-civ-0015` |
| CIV-0016 | Acta final de mediación familiar sin acuerdos según la normativa andaluza | `acta-final-mediacion-familiar-sin-acuerdos-segun-civ-0016` |
| CIV-0017 | Acta final de mediación familiar con acuerdos según la normativa aragonesa | `acta-final-mediacion-familiar-acuerdos-segun-normativa-civ-0017` |
| CIV-0018 | Acta inicial o contrato de mediación familiar según la normativa andaluza | `acta-inicial-contrato-mediacion-familiar-segun-civ-0018` |
| CIV-0019 | Acta final de mediación familiar sin acuerdos según la normativa aragonesa | `acta-final-mediacion-familiar-sin-acuerdos-segun-civ-0019` |
| CIV-0020 | Acta final de mediación familiar con acuerdos según la normativa andaluza | `acta-final-mediacion-familiar-acuerdos-segun-normativa-civ-0020` |
| CIV-0022 | Acta final de mediación familiar que concluye por posturas irreconciliables de las partes | `acta-final-mediacion-familiar-concluye-posturas-civ-0022` |
| CIV-0023 | Acta final de mediación familiar que termina sin acuerdo | `acta-final-mediacion-familiar-termina-sin-acuerdo-civ-0023` |
| CIV-0027 | Acta inicial o contrato de mediación familiar sobre alimentos de un hijo mayor de edad | `acta-inicial-contrato-mediacion-familiar-sobre-civ-0027` |
| CIV-0028 | Acta final de mediación familiar con acuerdo sobre la pensión de alimentos | `acta-final-mediacion-familiar-acuerdo-sobre-pension-civ-0028` |
| CIV-0210 | Escritura de reconocimiento de filiación de un hijo mayor de edad | `escritura-reconocimiento-filiacion-hijo-mayor-edad-civ-0210` |
| CIV-0217 | Escritura de consentimiento para el ejercicio de la patria potestad | `escritura-consentimiento-ejercicio-patria-potestad-civ-0217` |
| CIV-0218 | Escritura por la que se revoca la emancipación | `escritura-revoca-emancipacion-civ-0218` |
| CIV-0219 | Escritura de emancipación de un menor | `escritura-emancipacion-menor-civ-0219` |
| CIV-0227 | Escritura de emancipación por concesión de quienes ejercen la patria potestad | `escritura-emancipacion-concesion-quienes-ejercen-civ-0227` |
| CIV-2306 | Poder de la madre con patria potestad del heredero para elevar a público una compraventa privada | `poder-madre-patria-potestad-heredero-elevar-publico-civ-2306` |
### Comunicaciones, requerimientos y cartas (16)

| Código | Formulario | Skill |
|---|---|---|
| CIV-0002 | Solicitud conjunta de mediación familiar presentada por ambas partes | `solicitud-conjunta-mediacion-familiar-presentada-ambas-civ-0002` |
| CIV-0009 | Solicitud de aprobación judicial de un acuerdo de mediación sobre visitas de los abuelos | `solicitud-aprobacion-judicial-acuerdo-mediacion-sobre-civ-0009` |
| CIV-0044 | Solicitud de decisión judicial ante el desacuerdo de los padres sobre patria potestad (art 156 CC) | `solicitud-decision-judicial-ante-desacuerdo-padres-civ-0044` |
| CIV-0045 | Solicitud de jurisdicción voluntaria para que los abuelos asuman la guarda y custodia de los menores | `solicitud-jurisdiccion-voluntaria-abuelos-asuman-civ-0045` |
| CIV-0090 | Solicitud de derecho de visita de un menor a través de la Autoridad Central | `solicitud-derecho-visita-menor-traves-autoridad-central-civ-0090` |
| CIV-0104 | Solicitud de devolución de un menor a través de la Autoridad Central | `solicitud-devolucion-menor-traves-autoridad-central-civ-0104` |
| CIV-0105 | Solicitud a la Autoridad Central de restitución de menores (Convenio hispano-marroquí de 1997) | `solicitud-autoridad-central-restitucion-menores-civ-0105` |
| CIV-0136 | Solicitud de la familia acogedora a la entidad pública para cesar el acogimiento | `solicitud-familia-acogedora-entidad-publica-cesar-civ-0136` |
| CIV-0189 | Solicitud de autorización judicial para vender bienes de hijos menores (Derecho civil catalán) | `solicitud-autorizacion-judicial-vender-bienes-hijos-civ-0189` |
| CIV-0251 | Solicitud de modificar el régimen de visitas por incumplimiento del otro progenitor | `solicitud-modificar-regimen-visitas-incumplimiento-civ-0251` |
| CIV-0255 | Solicitud del representante legal del menor a la entidad pública para cesar el acogimiento | `solicitud-representante-legal-menor-entidad-publica-civ-0255` |
| CIV-0289 | Solicitud de cumplimiento del régimen de visitas fijado en la sentencia de separación | `solicitud-cumplimiento-regimen-visitas-fijado-civ-0289` |
| CIV-0334 | Solicitud de actualizar la pensión de alimentos según el IPC con reclamación de atrasos | `solicitud-actualizar-pension-alimentos-segun-ipc-civ-0334` |
| CIV-2309 | Declaración de datos para inscribir una defunción en el Registro Civil consular | `declaracion-datos-inscribir-defuncion-registro-civil-civ-2309` |
| CIV-2310 | Declaración de datos para inscribir un nacimiento en el Registro Civil consular | `declaracion-datos-inscribir-nacimiento-registro-civil-civ-2310` |
| CIV-2312 | Declaración de datos para inscribir un matrimonio en el Registro Civil consular | `declaracion-datos-inscribir-matrimonio-registro-civil-civ-2312` |
### Escritos de trámite y otros (36)

| Código | Formulario | Skill |
|---|---|---|
| CIV-0006 | Escrito conjunto para homologar un acuerdo de mediación familiar en un proceso de filiación | `escrito-conjunto-homologar-acuerdo-mediacion-familiar-civ-0006` |
| CIV-0008 | Escrito pidiendo levantar la suspensión del proceso porque la mediación familiar terminó sin acuerdo | `escrito-pidiendo-levantar-suspension-proceso-porque-civ-0008` |
| CIV-0071 | Otrosí pidiendo la audiencia del menor en demanda de modificación de medidas sobre custodia | `otrosi-pidiendo-audiencia-menor-demanda-modificacion-civ-0071` |
| CIV-0072 | Escrito pidiendo alzar el embargo por extinción de la obligación de pagar alimentos | `escrito-pidiendo-alzar-embargo-extincion-obligacion-civ-0072` |
| CIV-0131 | Escrito para continuar el procedimiento de filiación contra los herederos del demandado fallecido | `escrito-continuar-procedimiento-filiacion-contra-civ-0131` |
| CIV-0139 | Escrito sucinto inicial de oposición a la declaración de no idoneidad para adoptar | `escrito-sucinto-inicial-oposicion-declaracion-no-civ-0139` |
| CIV-0140 | Escrito para recuperar la guarda del menor asumida temporalmente por la entidad pública | `escrito-recuperar-guarda-menor-asumida-temporalmente-civ-0140` |
| CIV-0158 | Escrito para promover la adopción del menor acogido durante más de un año | `escrito-promover-adopcion-menor-acogido-durante-mas-ano-civ-0158` |
| CIV-0159 | Escrito para promover la adopción por el tutor | `escrito-promover-adopcion-tutor-civ-0159` |
| CIV-0160 | Escrito para promover la adopción de un pariente en tercer o ulterior grado colateral | `escrito-promover-adopcion-pariente-tercer-ulterior-civ-0160` |
| CIV-0161 | Plan de parentalidad de mutuo acuerdo con custodia compartida | `plan-parentalidad-mutuo-acuerdo-custodia-compartida-civ-0161` |
| CIV-0162 | Plan de parentalidad de mutuo acuerdo con guarda individual | `plan-parentalidad-mutuo-acuerdo-guarda-individual-civ-0162` |
| CIV-0168 | Escrito pidiendo prohibir la salida de un menor al extranjero | `escrito-pidiendo-prohibir-salida-menor-extranjero-civ-0168` |
| CIV-0183 | Escrito del progenitor pidiendo a la entidad pública que asuma temporalmente la guarda del menor | `escrito-progenitor-pidiendo-entidad-publica-asuma-civ-0183` |
| CIV-0190 | Escrito pidiendo plazo para formular demanda en el procedimiento de asentimiento a la adopción | `escrito-pidiendo-plazo-formular-demanda-procedimiento-civ-0190` |
| CIV-0193 | Escrito de contestación a la demanda en proceso sobre menores | `escrito-contestacion-demanda-proceso-sobre-menores-civ-0193` |
| CIV-0214 | Autorización notarial de viaje de un menor | `autorizacion-notarial-viaje-menor-civ-0214` |
| CIV-0261 | Escrito para exigir el asentimiento necesario en la adopción | `escrito-exigir-asentimiento-necesario-adopcion-civ-0261` |
| CIV-0266 | Escrito de contestación a la demanda de reclamación o impugnación de paternidad | `escrito-contestacion-demanda-reclamacion-impugnacion-civ-0266` |
| CIV-0279 | Encabezamiento de demanda con procurador y padres como representantes de hijo menor | `encabezamiento-demanda-procurador-padres-como-civ-0279` |
| CIV-0352 | Reconocimiento y ejecución en España de sentencia extranjera de alimentos (demanda) | `reconocimiento-ejecucion-espana-sentencia-extranjera-civ-0352` |
| CIV-2197 | Otrosí que pide alimentos provisionales urgentes en la demanda de reclamación de filiación | `otrosi-pide-alimentos-provisionales-urgentes-demanda-civ-2197` |
| CIV-2225 | Otrosí que pide pericial psicológica del menor en la demanda de relación con abuelos o allegados | `otrosi-pide-pericial-psicologica-menor-demanda-civ-2225` |
| CIV-2227 | Otrosí que pide oír al menor en la demanda de relación con abuelos, parientes o allegados | `otrosi-pide-oir-menor-demanda-relacion-abuelos-civ-2227` |
| CIV-2248 | Escrito entre dos sesiones de la vista en juicio de filiación que alega hechos nuevos y pide prueba | `escrito-entre-dos-sesiones-vista-juicio-filiacion-civ-2248` |
| CIV-2249 | Escrito del demandado que acepta someterse a la prueba biológica de paternidad | `escrito-demandado-acepta-someterse-prueba-biologica-civ-2249` |
| CIV-2250 | Escrito en segunda instancia del juicio de filiación que alega hechos nuevos y pide prueba | `escrito-segunda-instancia-juicio-filiacion-alega-civ-2250` |
| CIV-2276 | Escrito conjunto de cónyuges sin hijos menores para seguir por mutuo acuerdo antes de contestar | `escrito-conjunto-conyuges-sin-hijos-menores-seguir-civ-2276` |
| CIV-2277 | Escrito conjunto de cónyuges con hijos menores para seguir por mutuo acuerdo tras la contestación | `escrito-conjunto-conyuges-hijos-menores-seguir-mutuo-civ-2277` |
| CIV-2278 | Escrito del demandado que se niega a la prueba biológica de paternidad | `escrito-demandado-niega-prueba-biologica-paternidad-civ-2278` |
| CIV-2287 | Escrito que pide medidas cautelares urgentes mientras se tramita el juicio de filiación | `escrito-pide-medidas-cautelares-urgentes-mientras-civ-2287` |
| CIV-2288 | Escrito del demandante que propone nombrar un defensor judicial al menor codemandado | `escrito-demandante-propone-nombrar-defensor-judicial-civ-2288` |
| CIV-2290 | Otrosí de la demanda de impugnación de filiación que pide proteger el patrimonio del hijo menor | `otrosi-demanda-impugnacion-filiacion-pide-proteger-civ-2290` |
| CIV-2291 | Otrosí de la demanda de reclamación de filiación que pide alimentos provisionales al demandado | `otrosi-demanda-reclamacion-filiacion-pide-alimentos-civ-2291` |
| CIV-2292 | Otrosí de la demanda de impugnación de filiación que pide proteger la persona del hijo menor | `otrosi-demanda-impugnacion-filiacion-pide-proteger-civ-2292` |
| CIV-2307 | Reconocimiento notarial de hijo extramatrimonial con alimentos y rectificación del Registro Civil | `reconocimiento-notarial-hijo-extramatrimonial-civ-2307` |
