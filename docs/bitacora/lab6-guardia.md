# Guardia Nocturna — Postmortems sin culpables (Unidad 5, 5.7.8)

**Alumno:** E001 (José Antonio Calvillo Olmedo)

---

## INC-601 · Bloqueo de fila en la ficha del alumno 101 (`enq: TX - row lock contention`)

- **Detección:** 15:33 UTC — Ticket `INC-601` (prioridad ALTA) abierto por Ana García (Secretaría), reportando que la pantalla se queda colgada al guardar la ficha del estudiante `101` en `FREEPDB1`.
- **Impacto:** La sesión de Secretaría (`ANA_GARCIA`) quedó bloqueada esperando liberar el registro `101` de `ADMIN_ACADEMIA.ACA_ESTUDIANTES`, impidiendo actualizar el estado del alumno.
- **Diagnóstico:** Al ejecutar `08-diagnostico.sql` con `C##OPS_RO`, la sección 1 mostró a `ANA_GARCIA` esperando en el evento `enq: TX - row lock contention` (`Application`) con `BLOCKING_SESSION` apuntando a una sesión de `APP_ACADEMIA` inactiva en `PL/SQL lock timer`. La sección 3 confirmó que el bloqueador retenía el bloqueo exclusivo de fila (`TX` con `lmode = 6`, `block = 1`) y la sección 4 mostró `1` bloque y `1` registro de undo pendiente (`V$TRANSACTION`).
- **Causa raíz:** Una sesión de aplicación mantuvo abierta una transacción `UPDATE` sobre la fila `101` sin ejecutar `COMMIT` ni `ROLLBACK`, reteniendo el bloqueo de fila indefinidamente.
- **Intervención:** Se aplicó la intervención mínima sobre la sesión causante sin reiniciar la base ni afectar al resto de usuarios: `ALTER SYSTEM KILL SESSION '<sid>,<serial#>' IMMEDIATE;`, lo que forzó a PMON a deshacer el `UPDATE` no confirmado y liberar la fila.
- **Validación:** Se volvió a ejecutar `08-diagnostico.sql` comprobando que `BLOCKING_SESSION` quedó vacío (`0` sesiones bloqueadas) y que la sesión de `ANA_GARCIA` completó el guardado dejando la fila `101` en estado `ACTIVO`.
- **Acción preventiva:** Configurar tiempos máximos de inactividad con transacción abierta en el perfil (`IDLE_TIME`) o timeouts a nivel de aplicación para evitar transacciones abiertas sin confirmar.

---

## INC-602 · Error `ORA-12514` al conectar la aplicación de matrículas al servicio `academia_app`

- **Detección:** 15:33 UTC — Ticket `INC-602` (prioridad CRÍTICA) del equipo de matrículas reportando que ninguna instancia de la aplicación logra conectar y recibe `ORA-12514`.
- **Impacto:** Indisponibilidad total del acceso de red para la aplicación de matrículas (`APP_ACADEMIA`) contra `FREEPDB1`.
- **Diagnóstico:** Comprobamos con `turno.sql` que la instancia `FREE` y `FREEPDB1` estaban `OPEN` y `READ WRITE`. En la sección 6 de `08-diagnostico.sql` (`CDB_SERVICES` frente a `V$ACTIVE_SERVICES`), el servicio `academia_app` figuraba definido en disco pero con `ARRANCADO = NO`, por lo que `LREG` no lo estaba anunciando al listener.
- **Causa raíz:** El servicio `academia_app` estaba detenido (no iniciado en memoria) o no se había guardado su estado activo con `SAVE STATE` tras un cierre/reinicio.
- **Intervención:** Se arrancó únicamente el servicio afectado sin reiniciar la instancia y se persistió su estado: `EXEC DBMS_SERVICE.START_SERVICE('academia_app');` seguido de `ALTER PLUGGABLE DATABASE FREEPDB1 SAVE STATE;`.
- **Validación:** Se ejecutó `bash scripts/ops/app.sh scripts/lab6/06-app-sigue.sql`, verificando que el listener acepta conexiones por `academia_app` y devuelve `ESTUDIANTES = 17600` sin errores.
- **Acción preventiva:** Incluir siempre `ALTER PLUGGABLE DATABASE FREEPDB1 SAVE STATE;` en los procedimientos de alta o arranque de servicios y monitorizar `V$ACTIVE_SERVICES` en la lista de turno.

---

## INC-603 · Error `ORA-28000` (cuenta bloqueada) en `APP_ACADEMIA` tras despliegue

- **Detección:** 15:33 UTC — Ticket `INC-603` (prioridad ALTA) del equipo de matrículas informando que tras el despliegue de las 21:00 la aplicación falla al autenticar con `ORA-28000: The account is locked`.
- **Impacto:** La aplicación de matrículas no puede iniciar sesión en `FREEPDB1`, deteniendo la operativa del módulo.
- **Diagnóstico:** En la sección 7 de `08-diagnostico.sql` (`CDB_USERS` + `CDB_PROFILES`), la cuenta `APP_ACADEMIA` aparecía con `ACCOUNT_STATUS = LOCKED` (bloqueo manual, no `LOCKED(TIMED)` por intentos fallidos) y con el perfil `DEFAULT` (`FAILED_LOGIN_ATTEMPTS = UNLIMITED`).
- **Causa raíz:** El script trimestral de bajas de personal ejecutado en el turno de tarde bloqueó cuentas de usuario sin filtrar y distinguir entre cuentas nominales de personas (`PROFILE = 'PRF_PERSONAS'`) y cuentas de servicio de aplicación (`APP_ACADEMIA`).
- **Intervención:** Se desbloqueó exclusivamente la cuenta de aplicación afectada: `ALTER USER app_academia ACCOUNT UNLOCK;`.
- **Validación:** Se probó la conexión real de la aplicación mediante `bash scripts/ops/app.sh scripts/lab6/06-app-sigue.sql`, confirmando el acceso correcto con `ROL_APP_ACADEMIA` activo.
- **Acción preventiva:** Modificar el script de bajas trimestrales para que filtre explícitamente por `PROFILE = 'PRF_PERSONAS'` (cuentas nominales humanas) y excluya las cuentas técnicas de aplicación.
