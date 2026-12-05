# Restauración de la agenda de MediPoli en dev

El 5 de diciembre de 2026 se ejecutó una restauración de `medipoli-dev-agenda` en Ohio. La recuperación al punto en el tiempo estaba habilitada con una retención configurada de 35 días. El ensayo se realizó con la cuenta del proyecto y las mismas comprobaciones de ambiente, restauración, lectura y retiro documentadas en `scripts/restaurar-dev.mjs`.

| Hora de Bogotá | Comprobación |
|---|---|
| 13:28:39 | Punto recuperable elegido y confirmado en la creación de la tabla temporal. |
| 13:33:39 | Inicio del ensayo. DynamoDB aceptó la restauración. |
| 13:38:47 | La tabla temporal se observó en estado `ACTIVE`. |
| 13:39:14 | Lectura consistente de una muestra de 100 elementos con `Scan` y `Limit=100`. |
| 13:40:14 | Solicitud de retiro de la tabla temporal del ensayo. |
| 13:41:10 | La tabla temporal ya no existía y la agenda original seguía en estado `ACTIVE`. |

La duración observada hasta verificar la lectura fue de **5 min 36 s**. La diferencia entre el inicio del ensayo y el punto elegido fue de **4 min 59 s**. La muestra confirma lectura de la copia. El RTO del servicio completo requiere una prueba que incluya detección, verificación de integridad y cambio de origen. La brecha temporal del respaldo aproxima el punto de recuperación. Su validación con datos de negocio requiere comparar revisiones de citas sintéticas.

## Repetir el ensayo

1. Abrir una sesión del proyecto de MediPoli con permisos sobre su agenda de desarrollo y con la región `us-east-2`.
2. Configurar `AWS_EXPECTED_ACCOUNT` y `MEDIPOLI_ENV=dev`. Ejecutar `node scripts/restaurar-dev.mjs --ensayar`.
3. Registrar el punto elegido, la duración y el conteo obtenido. Si una ejecución se interrumpe, identificar la tabla temporal creada por esa ejecución y comprobar su retiro. Verificar que la tabla de origen sigue activa.

El código de la agenda y los resultados del ensayo quedan vinculados a la [revisión de U4](https://github.com/aisergio/MediPoli/pull/6).
