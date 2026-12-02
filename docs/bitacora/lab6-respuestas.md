# Laboratorio 6 — Respuestas de Comprobación y Simulacro 1Z0-182

**Alumno:** E001 (José Antonio Calvillo Olmedo)  
**Repositorio:** `oracle-database-lab`

---

## 1. Preguntas de comprobación (Sección 9)

### 9.1. Partes A–C: Rol operativo, parámetros y estados

**1. ¿Cuántos errores `ORA-` tenía tu alert log en 24 h en la Parte B y a qué se debían? ¿Por qué ese número no es una alarma por sí solo?**  
En la evidencia `01-turno.script.log` (bloque 4), el recuento de `ERRORES_ORA_24H` refleja los errores acumulados en las últimas 24 horas (provenientes de los simulacros de fallo del Lab 5, como `ORA-01113`, `ORA-01110`, `ORA-63999`, más el ruido conocido del contenedor `ORA-00800` y `ORA-20013`). Un número aislado no es una alarma por sí solo porque en operaciones se compara siempre contra una **línea base (*baseline*)**: si sabemos que esos errores corresponden a pruebas controladas o ruido conocido del contenedor, solo nos alarmará un incremento anómalo o un código `ORA-` nuevo.

**2. ¿A qué hora empieza y cuánto dura la ventana de mantenimiento de un miércoles en tu base? ¿Qué tareas automáticas corren en ella?**  
Según `01-automatizacion.spool.log` (bloques 1 y 2), la ventana `WEDNESDAY_WINDOW` empieza a las **`22:00`** (`byday=WED; byhour=22`) y tiene una duración de **`4` horas** (hasta las 02:00). Dentro de ella se ejecutan los tres clientes de **AutoTask** (`DBA_AUTOTASK_CLIENT`):
- `auto optimizer stats collection` (recogida automática de estadísticas del optimizador).
- `auto space advisor` (análisis de segmentación y espacio recuperable).
- `sql tuning advisor` (análisis automático de consultas SQL de alto impacto).

**3. Explica con tu salida de la Parte C la diferencia entre lo que mostraban `V$SPPARAMETER` y `V$PARAMETER` tras el `SCOPE = SPFILE`. ¿Qué habría pasado en el siguiente reinicio sin el `RESET`?**  
En `02-parametros.script.log` (bloque 5), tras ejecutar `ALTER SYSTEM SET db_files = 250 SCOPE = SPFILE;`, la vista `V$SPPARAMETER` mostraba `VALUE = 250` y `ISSPECIFIED = TRUE` (el cambio escrito en el fichero binario en disco), mientras que `V$PARAMETER` seguía mostrando `200` (el valor activo en la memoria de la instancia actual). Si no hubiéramos ejecutado `ALTER SYSTEM RESET db_files SCOPE = SPFILE;`, en el siguiente reinicio Oracle habría leído el `250` del SPFILE y la instancia habría arrancado con ese límite modificado.

**4. ¿Por qué `RESET` fue la vuelta atrás correcta para `db_files` y no lo habría sido para `processes`? Cita la línea de tu PFILE que lo demuestra.**  
Porque como demuestra nuestra copia de seguridad de texto `init_desde_spfile.ora` (generada en el paso 2 antes de tocar nada), `db_files` **no estaba especificado** en el SPFILE (tomaba su valor por defecto `200`), así que `RESET` borra la línea añadida y lo devuelve exactamente a su estado original. En cambio, `processes` sí está fijado explícitamente en el SPFILE (`*.processes=200` o `FREE.processes=200` en `init_desde_spfile.ora`), por lo que un `RESET` habría borrado su valor fijado devolviéndolo al valor por defecto interno de Oracle en lugar de `200`.

**5. Tras el reinicio sin estado guardado, ¿qué error obtuvo `C##OPS_RO` y por qué la instancia decía `Database opened`?**  
En `02-estados-pdb.script.log` (bloque 4), tras `DISCARD STATE` y reiniciar, la instancia raíz (`CDB$ROOT`) completó el arranque (`Database opened`), pero `FREEPDB1` quedó en modo **`MOUNTED`**. Al intentar conectar `C##OPS_RO` por el servicio `freepdb1`, obtuvo **`ORA-01109: database not open`** (y sobre un servicio personalizado como `academia_app` daría `ORA-12514`), porque en Multitenant el estado de apertura de cada PDB es independiente del CDB y sin `SAVE STATE` las PDB arrancan cerradas (`MOUNTED`).

---

### 9.1.1. Partes D–E: Servicios, sesiones y diccionario

**6. ¿Qué `SID`, `SPID` y evento tenía la sesión de la aplicación en tu ejecución? ¿Qué te dicen `MODULE`, `ACTION` y `CLIENT_IDENTIFIER` que no te diría `USERNAME`?**  
En `03-sesiones.script.log` (bloque 3), la sesión de `APP_ACADEMIA` entró por el servicio `academia_app` en el contenedor `3` (`FREEPDB1`) esperando en el evento **`PL/SQL lock timer`** (por el `DBMS_SESSION.SLEEP(40)`), asociada a su proceso dedicado de Linux (`oracleFREE (LOCAL=NO)` con su correspondiente `SID` y `SPID`). Mientras que `USERNAME` solo dice `APP_ACADEMIA` (común para todo el pool de conexiones de la app), los atributos de instrumentación **`MODULE = matriculas`**, **`ACTION = cierre-periodo`** y **`CLIENT_IDENTIFIER = ana.garcia@ucam`** permiten identificar exactamente qué funcionalidad del código se está ejecutando y qué usuario final de negocio lanzó la petición.

**7. Tras `CANCEL SQL`, ¿cuántas transacciones abiertas tenía la aplicación? ¿Y tras `KILL SESSION`? ¿En qué estado quedó la fila `101` y por qué?**  
En `03-sesiones.script.log` (bloques 4 y 5):
- Tras `ALTER SYSTEM CANCEL SQL`, se canceló únicamente la llamada en curso (`ORA-01013` en el `SLEEP`), pero la sesión siguió viva (`sigo viva`) y mantuvo **`1` transacción abierta** (`TRANSACCIONES_ABIERTAS_DE_LA_APP = 1`).
- Tras `ALTER SYSTEM KILL SESSION ... IMMEDIATE`, la sesión murió (`SESIONES_APP_VIVAS = 0`), PMON deshizo su transacción no confirmada y la fila `101` volvió a quedar en **`ACTIVO`**.

**8. ¿Qué valor tiene `common_user_prefix` en tu imagen? ¿Qué implica para el nombre de una cuenta común?**  
En `03-cuenta-app.script.log` (bloque 1), en nuestra imagen oficial de Oracle AI Database 26ai `common_user_prefix` vale **`C##`**. Esto implica que cualquier usuario común creado en `CDB$ROOT` con `CONTAINER = ALL` debe empezar obligatoriamente por `C##` (como `C##OPS_RO`), fallando con `ORA-65096` si se omite el prefijo, mientras que los usuarios locales de una PDB (como `APP_ACADEMIA` o `ANA_GARCIA`) no pueden llevar ese prefijo (`ORA-65094`).

**9. Completa con tus cifras la tabla de las tres miradas (`ALL_TABLES`, `DBA_USERS`, `CDB_USERS`, `V$DATAFILE`) y explica una diferencia.**  
Según `04-tres-miradas.script.log`:
- **`C##OPS_RO` en `CDB$ROOT` (con `CONTAINER_DATA = ALL`):** `ALL_TABLES` de `ADMIN_ACADEMIA` = `0`, `DBA_USERS` = `34`, `CDB_USERS` = `34` (`CON_ID 1`) y `41` (`CON_ID 3`), `V$DATAFILE` = `17`.
- **`C##OPS_RO` en `FREEPDB1`:** `ALL_TABLES` de `ADMIN_ACADEMIA` = `0`, `DBA_USERS` = `41`, `CDB_USERS` = `41` (solo `CON_ID 3`), `V$DATAFILE` = `10`.
- **`APP_ACADEMIA` en `FREEPDB1`:** `ALL_TABLES` de `ADMIN_ACADEMIA` = `1` (`ACA_ESTUDIANTES`), y `ORA-00942` al consultar `DBA_USERS`, `CDB_USERS` o `V$DATAFILE`.
*Explicación:* `C##OPS_RO` ve `0` en `ALL_TABLES` de `ADMIN_ACADEMIA` porque `SELECT_CATALOG_ROLE` permite leer el diccionario de datos pero no otorga privilegios de lectura sobre los datos de tablas de negocio, mientras que `APP_ACADEMIA` ve `1` porque tiene privilegios sobre `ACA_ESTUDIANTES` pero carece de acceso al diccionario (`ORA-00942`).

**10. Con tu salida de `04-deltas`: ¿cuántas lecturas lógicas por recorrido y cuánto `DB time` costó la carga? ¿Qué indica la relación entre `DB time` y `DB CPU`?**  
En `04-deltas.script.log` (bloque 4), los 10 recorridos completos de `TIENDASUR.PEDIDO` consumieron un delta de **`1,19 s` de `DB time`**, **`0,91 s` de `DB CPU`** y `53.780` lecturas lógicas totales (**`5.378` lecturas lógicas por recorrido**). El hecho de que `DB time` (`1,19 s`) sea prácticamente igual a `DB CPU` (`0,91 s`) indica que la carga no sufrió esperas significativas de disco ni bloqueos (los bloques de `PEDIDO` ya estaban cacheados en el Buffer Cache) y casi todo el tiempo se empleó en procesamiento de CPU.

---

### 9.1.2. Partes F–G: Espacio y acceso

**11. Da las tres medidas (asignado, libre, máximo) de `TBS_ACADEMIA_HIST` antes de la carga y explica cuál usarías para alertar.**  
Según `05-almacenamiento.script.log` (bloque 2), antes de la carga `TBS_ACADEMIA_HIST` presentaba:
- **Asignado (`DBA_DATA_FILES`):** `10 MB`.
- **Libre dentro de lo asignado (`DBA_FREE_SPACE`):** `3,9 MB`.
- **Máximo alcanzable (`MAXBYTES`):** `40 MB` (uso sobre el máximo: `15,16 %`).  
Para alertar usaría siempre el **porcentaje sobre el máximo alcanzable (`DBA_TABLESPACE_USAGE_METRICS`)**, ya que un tablespace con `AUTOEXTEND` puede estar al 90 % de su tamaño inicial de `10 MB` sin suponer ningún riesgo mientras pueda crecer hasta su techo de `40 MB`.

**12. ¿Quién insertó y quién «pagó» en el `ORA-01950`? ¿Por qué ampliar el tablespace no habría resuelto el `ORA-01536`?**  
En `05-almacenamiento.script.log` (bloques 4 y 5), quien ejecutó el `INSERT` fue `SYS`, pero quien "pagó" la cuota fue **`CARGA_HIST`**, porque en Oracle la cuota de almacenamiento se descuenta siempre al **propietario del segmento** (`CARGA_HIST.REGISTRO`), no al usuario que lanza la sentencia. Ampliar el tablespace no habría resuelto `ORA-01536: space quota exceeded` porque al tablespace le sobraba espacio (`38 MB` disponibles hasta `40 MB`); el límite estaba en la cuota de `2 MB` asignada al usuario `CARGA_HIST`.

**13. ¿Cuánto tiempo estuvo suspendida la carga reanudable y qué evidencia de ello dejó Oracle en el alert log?**  
En `05-resumable.script.log`, la sentencia `INSERT` de `APP_ACADEMIA` (con `TIMEOUT 180`) quedó suspendida al agotar los `2 MB` de cuota y esperó unos **`12–14` segundos** (`16:39:39` a `16:39:53` en el ejemplo) hasta que se amplió la cuota de `CARGA_HIST` a `30M`, completando las `20.000` filas sin error ni rollback. En el *alert log* quedaron registradas dos líneas de trazabilidad automática: `statement in resumable session 'carga-historico' was suspended due to ORA-01536...` y posteriormente `statement in resumable session 'carga-historico' was resumed`.

**14. Antes y después del `SHRINK`: filas, bloques y cuota consumida. ¿Por qué un `DELETE` no devolvió el espacio?**  
Según `05-hwm-shrink.script.log`:
- **Antes del `DELETE`:** `20.000` filas, `2.944` bloques (`23 MB`).
- **Tras el `DELETE` del 90 %:** `2.000` filas, **`2.944` bloques (`23 MB`)** (sin cambios).
- **Tras `ENABLE ROW MOVEMENT` y `SHRINK SPACE`:** `2.000` filas, **`304` bloques (`2,4 MB`)** y cuota usada reducida a `2,4 MB`.  
Un `DELETE` normal libera huecos dentro de los bloques pero **no baja la marca de agua alta (*High-Water Mark*, HWM)** del segmento, por lo que Oracle sigue reservando los `2.944` bloques para la tabla hasta que se compacta con `SHRINK SPACE`.

**15. ¿Qué valores tenía tu perfil `DEFAULT`? Justifica dos de los límites de `PRF_PERSONAS` para una persona de secretaría.**  
En `06-gobierno-acceso.script.log` (bloque 1), el perfil `DEFAULT` tenía `FAILED_LOGIN_ATTEMPTS = UNLIMITED` (o `10`), `PASSWORD_LIFE_TIME = UNLIMITED` y `PASSWORD_VERIFY_FUNCTION = NULL`. Para una cuenta nominal humana como `ANA_GARCIA` en `PRF_PERSONAS` se justifican:
- **`FAILED_LOGIN_ATTEMPTS = 3` y `PASSWORD_LOCK_TIME`:** Frenan ataques de fuerza bruta o adivinado de contraseñas bloqueando temporalmente la cuenta tras tres fallos.
- **`PASSWORD_VERIFY_FUNCTION = ora12c_verify_function` y `PASSWORD_LIFE_TIME = 90`:** Obligan a usar contraseñas robustas (rechazando claves débiles con `ORA-28003`) y a rotarlas trimestralmente.

**16. ¿Por qué Ana pudo leer `ACA_MATRICULAS` si nadie se la concedió por nombre? ¿Qué error obtuvo al cambiar el nombre de un alumno?**  
En `06-probar-acceso.script.log` (bloque 1), Ana pudo leer las `60.000` filas de `ACA_MATRICULAS` porque tiene asignado `ROL_SECRETARIA_ACADEMIA`, que a su vez hereda `ROL_LECTURA_ACADEMIA`, el cual posee el privilegio de esquema **`GRANT SELECT ANY TABLE ON SCHEMA admin_academia`**. Al intentar actualizar la columna `NOMBRES` obtuvo **`ORA-41900: missing UPDATE privilege on "ADMIN_ACADEMIA"."ACA_ESTUDIANTES"`**, ya que su privilegio de modificación está restringido únicamente a la columna `ESTADO`.

---

### 9.1.3. Partes H–I: Objetos, diagnóstico y guardia

**17. ¿Qué objetos se invalidaron en cada uno de los tres cambios de columna y por qué no se invalidó nada con la columna nueva?**  
En `07-objetos.script.log` (bloques 2, 3 y 4):
1. **Añadir columna `telefono`:** No se invalidó ningún objeto (`VALID` los tres), porque Oracle gestiona **dependencias de grano fino a nivel de columna** y ninguna vista ni función referenciaba esa columna nueva.
2. **Modificar `email_institucional`:** Se invalidó únicamente **`V_CONTACTO_LAB6`**, que es la única vista que selecciona esa columna.
3. **Modificar `nombres`:** Se invalidó **`V_ACTIVOS_LAB6`** (que selecciona `nombres`) y, en cascada, la función **`F_TOTAL_ACTIVOS_LAB6`** (que consulta esa vista), recompilándose todas ordenadamente después con `UTL_RECOMP.RECOMP_SERIAL`.

**18. Según tus advisors, ¿mejoraría el `DB time` duplicar la SGA? ¿Y por debajo de qué tamaño la PGA tendría sobreasignaciones?**  
En `07-memoria.spool.log` (bloque 5):
- **SGA (`V$SGA_TARGET_ADVICE`):** Duplicar la SGA (`factor = 2`, `3072 MB`) mantiene `ESTD_DB_TIME_FACTOR = 1` y las mismas lecturas físicas estimadas, por lo que **no mejoraría el `DB time`**.
- **PGA (`V$PGA_TARGET_ADVICE`):** Por debajo de los `512 MB` actuales (con `factor = 0.75` / `384 MB` o inferior), la columna `OVERALLOC` pasa de `0` a **`1`**, indicando que empezarían a producirse sobreasignaciones de memoria PGA.

**19. ¿Cuántas lecturas lógicas necesitó la consulta de la aplicación según la traza (o `tkprof`)? ¿Qué línea de la traza lo dice?**  
En `07-adr-trazas.script.log` (bloque 5), el informe de `tkprof` muestra en la columna **`query` (total) = `247` lecturas lógicas** (de las cuales `247` ocurren en la fase `Fetch` para devolver `1` fila), lo cual coincide con la línea en bruto de la traza:  
`FETCH #140346297328432:c=0,e=2635,p=0,cr=247,cu=0,mis=0,r=1...` donde **`cr=247`** (*consistent reads*).

**20. Para cada incidente de la guardia: evidencia clave, intervención y validación (una línea por cada uno).**  
- **`INC-601` (Bloqueo de fila):** Evidencia clave: `V$SESSION` mostraba `enq: TX - row lock contention` y `BLOCKING_SESSION` en `APP_ACADEMIA` con `1` bloque en `V$TRANSACTION`; intervención: `ALTER SYSTEM KILL SESSION '<sid>,<serial#>' IMMEDIATE;`; validación: `08-diagnostico.sql` confirmó `0` bloqueos y fila `101` en `ACTIVO`.
- **`INC-602` (Servicio caído `ORA-12514`):** Evidencia clave: `08-diagnostico.sql` (sección 6) mostró `academia_app` con `ARRANCADO = NO`; intervención: `DBMS_SERVICE.START_SERVICE('academia_app')` + `SAVE STATE`; validación: `app.sh` conectó por `academia_app` devolviendo `17.600` estudiantes.
- **`INC-603` (Cuenta bloqueada `ORA-28000`):** Evidencia clave: `08-diagnostico.sql` (sección 7) mostró `APP_ACADEMIA` en estado `LOCKED`; intervención: `ALTER USER app_academia ACCOUNT UNLOCK;`; validación: `app.sh` autenticó correctamente por `academia_app`.

---

## 2. Simulacro de Examen 1Z0-182 (Sección 10: S1 a S22 y B1 a H1)

### Preguntas intercaladas (B1 a H1)
- **B1:** **B** — Si `DBA_TABLESPACE_THRESHOLDS` muestra `NONE`, MMON no generará alertas de espacio para ese tablespace hasta que se configure un umbral con `DBMS_SERVER_ALERT.SET_THRESHOLD` (Parte B.2 y F.1).
- **C1:** **B** — Un parámetro estático (`db_files`) rechaza `SCOPE=MEMORY` con `ORA-02095` y debe modificarse con `ALTER SYSTEM SET db_files = 300 SCOPE = SPFILE;` para que aplique en el próximo reinicio (Parte C.1).
- **C2:** **A y C** — Primero se abre la PDB (`ALTER PLUGGABLE DATABASE freepdb1 OPEN;`) y después se guarda su estado (`ALTER PLUGGABLE DATABASE freepdb1 SAVE STATE;`) para que vuelva a abrirse automáticamente en futuros reinicios (Parte C.2).
- **D1:** **B** — `ALTER SYSTEM CANCEL SQL` cancela únicamente la llamada SQL en curso sin cerrar la sesión ni deshacer la transacción pendiente (Parte D.3).
- **E1:** **B** — Conectado dentro de una PDB (`freepdb1`), las vistas `CDB_` filtran automáticamente y muestran únicamente las filas pertenecientes a esa PDB (Parte E.1).
- **F1:** **C** — La cuota la paga siempre el **propietario del segmento** (`HIST`), por lo que el menor cambio útil es `ALTER USER hist QUOTA 100M ON tbs_hist;` (Parte F.1).
- **G1:** **B** — La revocación de privilegios de sistema (`WITH ADMIN OPTION`) no es en cascada (B conserva `CREATE TABLE`), mientras que la de privilegios de objeto (`WITH GRANT OPTION`) sí cae en cascada (B pierde `SELECT ON hr.emp`) (Parte G.3).
- **G2:** **B** — `GRANT SELECT ANY TABLE ON SCHEMA ventas` permite leer todas las tablas actuales y futuras exclusivamente del esquema `VENTAS` (Parte G.1).
- **H1:** **B** — `ALTER TABLE ... MOVE` cambia los `ROWID` de las filas y deja los índices en estado `UNUSABLE`; el optimizador los ignora haciendo recorridos completos sin dar error (Parte H.1).

---

### Simulacro final (S1 a S22)
- **S1:** **B** — El proceso de fondo **`MMON`** (*Manageability Monitor*) es el encargado de evaluar los umbrales de espacio y generar las alertas del servidor (Parte B.2).
- **S2:** **C** — Los parámetros con `ISSYS_MODIFIABLE = DEFERRED` se modifican indicando `DEFERRED` y entran en vigor únicamente para las **sesiones nuevas** que se conecten a partir de ese momento (Parte C.1).
- **S3:** **B** — `CREATE PFILE FROM MEMORY;` exporta a texto todos los parámetros activos en memoria, incluidos los valores por defecto o calculados automáticamente por Oracle (Parte C.1).
- **S4:** **B y C** — Una PDB abierta en `READ ONLY` no admite `OPEN READ WRITE` directo (`ORA-65019`): hay que cerrarla primero (`CLOSE IMMEDIATE`) y abrirla, o usar `ALTER PLUGGABLE DATABASE pdb OPEN READ WRITE FORCE;` en un solo paso (Parte C.2).
- **S5:** **C** — La vista **`DBA_PDB_SAVED_STATES`** (o `CDB_PDB_SAVED_STATES`) muestra el estado guardado mediante `SAVE STATE` para cada PDB (Parte C.2).
- **S6:** **B** — Intentar iniciar sesión en una PDB en modo restringido sin tener el privilegio `RESTRICTED SESSION` devuelve **`ORA-01035: Login denied. Database is in RESTRICTED mode`** (Parte C.2).
- **S7:** **A** — En instancias sin Grid Infrastructure, los servicios se crean, arrancan y detienen mediante el paquete **`DBMS_SERVICE`** (Parte D.1).
- **S8:** **B** — La relación entre la sesión y su proceso servidor en el sistema operativo se establece uniendo **`V$SESSION.PADDR = V$PROCESS.ADDR`** (Parte D.3).
- **S9:** **C** — `ALTER SYSTEM CANCEL SQL` interrumpe solo la instrucción SQL activa en ese instante; la sesión sigue conectada y **su transacción pendiente permanece abierta** (Parte D.3).
- **S10:** **C** — Al conectarse con privilegios `SYSOPER`, Oracle asigna la identidad de esquema **`PUBLIC`**, permitiendo operar la instancia sin visibilidad sobre los datos de usuario (Parte D.3).
- **S11:** **B** — Dentro de una PDB, `V$SYSMETRIC` aparece vacía (es de instancia); las métricas del último minuto de esa PDB se consultan en **`V$CON_SYSMETRIC`** (Parte E.3).
- **S12:** **A y C** — `DB time` mide el tiempo total invertido por las sesiones de primer plano en llamadas a la base de datos: **tiempo de CPU (`DB CPU`) + tiempo de espera no *Idle*** (Parte E.3).
- **S13:** **B** — Aunque inserte `SYS`, el segmento pertenece al dueño de la tabla (`HR`), por lo que es **`HR`** quien necesita cuota en `USERS` para evitar `ORA-01950` (Parte F.1).
- **S14:** **A y C** — Oracle no permite asignar cuotas de usuario (`ORA-30041`) sobre tablespaces de tipo **Undo** ni **Temporal** (Parte F.1).
- **S15:** **A y C** — Con `RESUMABLE` habilitado, al agotarse la cuota **la sentencia se suspende** en lugar de abortar, queda registrada en **`DBA_RESUMABLE`** y espera hasta el `TIMEOUT` a que el DBA amplíe la cuota o el espacio (Parte F.2).
- **S16:** **B** — `ALTER TABLE ... SHRINK SPACE` requiere que el tablespace use gestión automática de segmentos (**ASSM**) y que la tabla tenga habilitado **`ENABLE ROW MOVEMENT`** (Parte F.3).
- **S17:** **B** — Al superar `FAILED_LOGIN_ATTEMPTS` con un tiempo limitado en `PASSWORD_LOCK_TIME`, `DBA_USERS` muestra el estado **`LOCKED(TIMED)`** (Parte G.2).
- **S18:** **B** — La revocación de un privilegio de sistema concedido con `WITH ADMIN OPTION` **no se propaga en cascada**, por lo que `B` conserva `CREATE TABLE` (Parte G.3).
- **S19:** **A y B** — Un índice pasa a estado **`UNUSABLE`** al ejecutar `ALTER TABLE ... MOVE` sin `UPDATE INDEXES` (cambian los `ROWID`) o al marcarlo explícitamente con `ALTER INDEX ... UNUSABLE` (Parte H.1).
- **S20:** **B** — El procedimiento **`DBMS_MONITOR.SESSION_TRACE_ENABLE`** permite activar la traza SQL sobre la sesión de otro usuario indicando su `SESSION_ID` y `SERIAL_NUM` (Parte H.4).
- **S21:** **C** — El parámetro de inicialización **`DIAGNOSTIC_DEST`** define el directorio base del *Automatic Diagnostic Repository* (ADR) (Parte H.4).
- **S22:** **C** — Ante una espera `enq: TX - row lock contention`, el primer paso del método de troubleshooting es **identificar al bloqueador mediante `BLOCKING_SESSION`** en `V$SESSION` y analizar qué transacción mantiene abierta antes de intervenir (Parte I).
