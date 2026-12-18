# Laboratorio 8 · Respuestas · E001

## Parte B · C01 · La sesión bloqueadora
1. En `docs/bitacora/lab8/evidencia/casos/20261218T152828Z_C01_diagnosticar.txt` la que bloquea es `SID 212, SERIAL# 33005` (`U8`, accion `pantalla-ana`), `INACTIVE` hace `16` s (`LAST_CALL_ET`), aguantando la tx `6.1.718` en `X(6)` sobre la cuenta `1` (`Ana`, `U8.CUENTA`). En `20261218T152821Z_C01_provocar.txt` habia 3 sesiones esperando (`S2`, `S3` y `S4`), y en `20261218T152827Z_C01_entender.txt` el `FOR UPDATE WAIT 5` casco con `ORA-00054` y `ORA-40097`.
2. Subir aislamiento no evita que un `UPDATE` espere a otro escritor en la misma fila, y reiniciar la instancia solo corta el bloqueo tirando el servicio (si la app reintenta, vuelve igual). `MAX_IDLE_BLOCKER_TIME` mata sola una sesion bloqueadora inactiva tras X minutos; en `20261218T152833Z_C01_solucionar.txt` y `20261218T152834Z_C01_validar.txt` se puso en `5` min (saldo final `1015`).

## Parte B · C02 · El interbloqueo (ORA-00060)
1. En `docs/bitacora/lab8/evidencia/casos/20261218T153111Z_C02_provocar.txt` y `20261218T153112Z_C02_entender.txt` se ve el cruce `L1 (201->202)` y `L2 (202->201)`: `L1` tiene `201` y pide `202`, `L2` tiene `202` y pide `201`. En `20261218T153116Z_C02_diagnosticar.txt` salio `ORA-00060` a las `15:31:11` con su `Deadlock graph` en traza.
2. Oracle tira solo la sentencia victima (`L1`, `ORA-00060`), no toda la tx; `L2` acabo `OK`. Entrando siempre ordenado por `id_cuenta` (`SELECT ... WHERE id_cuenta IN (p_origen, p_destino) ORDER BY id_cuenta FOR UPDATE` en `20261218T153118Z_C02_solucionar.txt`) se corta el ciclo: en `20261218T153124Z_C02_validar.txt` ambas `OK` (`201=1010`, `202=990`).

## Parte B · C03 · La clave ajena sin índice
1. En `docs/bitacora/lab8/evidencia/casos/20261218T153205Z_C03_diagnosticar.txt` y `20261218T153225Z_C03_observar.txt` en 26ai el `DELETE` de cuenta `10003` (sin movs) se queda en `enq: TX` pidiendo `REQUEST = S(4)` contra el `INSERT` de cafeteria (cuenta `55`), `ROW_WAIT_OBJ#` en `MOVIMIENTO` (`FK_MOV_CUENTA` en `ID_CUENTA` sin indice).
2. Al crear `u8.ix_mov_cuenta` en `u8.movimiento (id_cuenta)` (`20261218T153215Z_C03_solucionar.txt`, ~6,8 s de `2.5` a `9.3`), en `20261218T153223Z_C03_validar.txt` el `DELETE` salio al momento con el `INSERT` abierto. Se hizo `ONLINE` para no frenar el DML en marcha (aunque espera a que cierren las tx previas).

## Parte B · C04 · La actualización perdida
1. En `docs/bitacora/lab8/evidencia/casos/20261218T153251Z_C04_entender.txt` con 3 ingresos de 100 € en cuenta `400` tocaba `1300`, y sin el arreglo se perdian ingresos sin error ni espera (`20261218T153252Z_C04_diagnosticar.txt`). Paso a paso: `T1 lee saldo -> T2 lee mismo saldo -> T1 escribe saldo+100 -> T2 escribe saldo+100` (el segundo pisa al primero).
2. `SELECT ... FOR UPDATE` (`20261218T153253Z_C04_solucionar.txt`, validado en `20261218T153258Z_C04_validar.txt`, saldo `1300`) frena al leer y serializa escritores; el `UPDATE` directo (`saldo = saldo + x`) es mas simple y rapido sin leer antes; con `VERSION` (optimista) evitas bloqueos largos pero tienes que reintentar si tocan 0 filas.

## Parte B · C09 · ORA-00054 y la cola de pagos
1. En `docs/bitacora/lab8/evidencia/casos/20261218T153413Z_C09_entender.txt` dos `ORA-00054` al instante (`TX` con `ORA-40097` y `XID 9.18.771` en `FOR UPDATE NOWAIT`, y `TM` en el DDL) porque `ddl_lock_timeout` estaba a `0` (`20261218T153414Z_C09_diagnosticar.txt`).
2. Con `SKIP LOCKED` cada cobrador salta lo bloqueado y sigue con el resto; con `ALTER SESSION SET ddl_lock_timeout = 60` (`20261218T153423Z_C09_solucionar.txt`) el `ALTER TABLE` espero ~4,8 s (de `0.7` a `5.5`) hasta acabar el cobro y cambio `PAGO_PENDIENTE.ESTADO` a `VARCHAR2(12)` (`20261218T153424Z_C09_validar.txt`). `NOWAIT` falla ya, `WAIT n` espera hasta `n` s y `SKIP LOCKED` pasa de lo ocupado.

## Parte B · C13 · SAVEPOINT y LOCK TABLE
1. En `docs/bitacora/lab8/evidencia/casos/20261218T152737Z_C13_validar.txt` quedan `501=900`, `502=1100` y `503=0` (comision pendiente anotada); antes (`20261218T152717Z_C13_entender.txt`) fallaba con `ORA-02290` y `501`/`502` volvian a `1000`. `ROLLBACK TO SAVEPOINT` deshace solo lo de despues y deja la tx abierta con sus locks.
2. En `docs/bitacora/lab8/evidencia/casos/20261218T152734Z_C13_diagnosticar.txt` hay `TM` `RX(3)` en `CUENTA`: `LOCK TABLE ... IN SHARE MODE NOWAIT` dio `ORA-00054` (choca con `RX`), `ROW SHARE` si entro. S2 siguio esperando la `502` porque `ROLLBACK TO` no suelta locks hasta cerrar la tx, y S3 entro al soltar.

## Parte B · C14 · Lectura consistente del cuadre
1. En `docs/bitacora/lab8/evidencia/casos/20261218T153527Z_C14_entender.txt` con `READ COMMITTED` salio `DIFERENCIA=500` tras meter `500`; en `20261218T153532Z_C14_diagnosticar.txt` y `20261218T153537Z_C14_validar.txt` con `SERIALIZABLE` y `SET TRANSACTION READ ONLY` dio `0` (con los `500` confirmados en cuenta 1: `1500`). Pasa eso porque `READ COMMITTED` coge snapshot nuevo en cada sentencia.
2. El `UPDATE` dentro de `READ ONLY` (`20261218T153532Z_C14_diagnosticar.txt`) dio `ORA-01456: may not perform insert, delete, update operation inside a READ ONLY transaction`. Estirar una tx `READ ONLY` obliga a guardar undo viejo y sube el riesgo de `ORA-01555`.

## Parte C · C05 · ORA-01555
1. En `docs/bitacora/lab8/evidencia/casos/20261218T154314Z_C05_provocar.txt` y `20261218T154353Z_C05_diagnosticar.txt` el undo activo era `UNDO_L8` (`undo_retention = 900` s); en `20261218T154352Z_C05_entender.txt` el informe cayo a los `20.6` s con `ORA-01555: snapshot too old` (`_SYSSMU17_3909212697$`). `V$UNDOSTAT` marca `MAXQUERYLEN` y `SSOLDERRCNT` (> 0 si hay `ORA-01555`).
2. Lo sufre el lector largo y lo causan los escritores que pisan el undo ya commiteado. Con `AUTOEXTEND ON NEXT 50M MAXSIZE 2G` y `undo_retention = 1800` (`20261218T154407Z_C05_solucionar.txt`), leyó `200000 filas` OK en `21.7` s (`20261218T154435Z_C05_validar.txt`). `RETENTION GUARANTEE` exige hueco y puede tirar `ORA-30036` a escritores.

## Parte C · C06 · ORA-30036
1. En `docs/bitacora/lab8/evidencia/casos/20261218T154526Z_C06_entender.txt` la carga fallo a los `16.1` s con `ORA-30036: unable to extend segment by 8 in undo tablespace 'UNDO_L8'`. Con `AUTOEXTEND ON NEXT 50M MAXSIZE 2G` (`20261218T154532Z_C06_solucionar.txt`), en `20261218T154700Z_C06_validar.txt` las `200000` filas acabaron usando `44.1 MB` de undo (`V$TRANSACTION.USED_UBLK`).
2. Cortar la carga en lotes con `COMMIT` rompe atomicidad (si falla a medias quedan datos a medias) y pasa el problema a lectores (`ORA-01555`, `20261218T154713Z_C06_observar.txt`). Solo vale si se puede reintentar sin duplicar o compensar.

## Parte C · C12 · Recuperación de la instancia
1. En `docs/bitacora/lab8/evidencia/casos/20261218T154859Z_C12_provocar.txt` cuenta `1` commiteada en `1111` y cuenta `2` (`2222`) sin commit antes del `SHUTDOWN ABORT`. Tras recuperar (`20261218T155229Z_C12_validar.txt`), la `1` sigue en `1111` y la `2` vuelve a `1000`. En alert log (`20261218T155227Z_C12_solucionar.txt` y `20261218T155229Z_C12_validar.txt`): `Completed redo application of 62.26MB` y `Completed crash recovery`.
2. En *crash recovery*, `roll forward` mete todo el redo (commit o no) y `rollback` tira lo no commiteado con undo (al abrir). No hace falta restaurar backups porque los datafiles estan sanos en disco.

## Parte C · C15 · Flashback, undo temporal y cambio de undo
1. En `docs/bitacora/lab8/evidencia/casos/20261218T155237Z_C15_provocar.txt` y `20261218T155249Z_C15_diagnosticar.txt` guarde el SCN en `u8.l8_c15_marca` antes de borrar movs de cuenta `77` (`0` filas). Con `INSERT ... SELECT ... AS OF SCN` (`20261218T155258Z_C15_solucionar.txt`) volvi a sacar las `20` filas (`20261218T155300Z_C15_validar.txt`), mientras aguante el undo (`undo_retention = 900` s).
2. En `20261218T155249Z_C15_diagnosticar.txt` y `20261218T155301Z_C15_observar.txt` `TEMP_UNDO_ENABLED = TRUE` manda el undo de temporales a `TEMP` y casi no genera redo (frente a `FALSE`). Al cambiar `UNDO_TABLESPACE` en caliente a `UNDO_L8B`, el viejo (`UNDOTBS1`) queda `PENDING OFFLINE` hasta que acaben las tx; luego volvi a `UNDOTBS1` y borre `UNDO_L8B`.

## Parte D · Incidente 1 · INC-803
- **Síntoma (con números):** `DELETE` de cuenta `10101` (sin movs) bloqueado (`docs/bitacora/lab8/evidencia/incidentes/20261218T155749Z_INC-803_romper.txt`); sesion `181,23273` (`INC-803` / `cafeteria`, `INACTIVE`) en `U8.MOVIMIENTO` y `212,10426` esperando `enq: TX - row lock contention`.
- **Pasos del PB-8 seguidos (herramientas y vistas):** `t8 bloqueos`, `t8 locks MOVIMIENTO`, `t8 fk U8` y `v$session` cruzada con `v$locked_object` y `dba_objects`.
- **Causa raíz:** FK `id_cuenta` en `U8.MOVIMIENTO` sin indice, bloqueando al borrar en `U8.CUENTA`.
- **Arreglo aplicado (órdenes exactas) y por qué ese:** `ALTER SYSTEM KILL SESSION '181,23273' IMMEDIATE;`, `CREATE INDEX u8.ix_mov_cuenta ON u8.movimiento(id_cuenta) ONLINE;`, `DELETE FROM u8.cuenta WHERE id_cuenta = 10101; COMMIT;` (mate primero la bloqueadora porque `ONLINE` espera a tx abiertas).
- **Verificación (archivo de evidencia con todo OK):** `incidente8 INC-803 verificar` (indice creado, sin esperas y cuenta `10101` fuera).
- **Prevención (qué evitaría que se repita) y qué precio aceptas:** Poner indice a las FK en hijas; asumo espacio y un poco mas de coste en escrituras.

## Parte D · Incidente 2 · INC-804
- **Síntoma (con números):** Informes de cierre de hasta 21 min cayendo con `ORA-01555` (`docs/bitacora/lab8/evidencia/incidentes/20261218T160749Z_INC-804_romper.txt`).
- **Pasos del PB-8 seguidos (herramientas y vistas):** `t8 undo` y `t8 parametros` (`V$UNDOSTAT`: `MAXQUERYLEN` y `SSOLDERRCNT`).
- **Causa raíz:** `UNDO_RETENTION` corto para 21 min (`1260` s) y datafile de undo sin `AUTOEXTEND`.
- **Arreglo aplicado (órdenes exactas) y por qué ese:** `ALTER SYSTEM SET undo_retention = 1800 SCOPE = BOTH;` y `ALTER DATABASE DATAFILE '<ruta>' AUTOEXTEND ON NEXT 16M MAXSIZE UNLIMITED;`.
- **Verificación (archivo de evidencia con todo OK):** `docs/bitacora/lab8/evidencia/incidentes/20261218T160947Z_INC-804_verificar.txt` (`INFORME OK: 200000 filas leídas`, `UNDO_RETENTION = 1800 s`, undo `AUTOEXTENSIBLE`).
- **Prevención (qué evitaría que se repita) y qué precio aceptas:** Ajustar `UNDO_RETENTION` a la consulta mas larga y mirar `V$UNDOSTAT`; asumo mas disco.

## Parte E · Reflexión
1. Lo mas parecido a un problema real es la sesion inactiva bloqueando (`C01`), la FK sin indice (`C03`) y el `ORA-01555` en informes largos (`C05`). A partir de ahora revisaria indices de FK antes de subir, pondria `MAX_IDLE_BLOCKER_TIME` y ajustaria `UNDO_RETENTION` + `AUTOEXTEND` segun la consulta mas larga.
2. Opcional.
