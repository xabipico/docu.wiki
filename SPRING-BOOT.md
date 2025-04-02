# SPRING BOOT

### SQL SERVER

La base de datos ignora la anotación `@Transactional(readOnly = true)` en algunos casos. Algunas bases de datos no imponen restricciones de solo lectura en la transacción. Esto significa que, aunque Spring marque la transacción como "read-only", la base de datos sigue permitiendo inserts, updates y deletes.

En SQL Server, para verificar el nivel de aislamiento y si la transacción está en modo solo lectura, puedes usar este comando:

`DBCC USEROPTIONS;`

🔹 **Cómo interpretar el resultado:**
Este comando devuelve una lista de configuraciones activas para la sesión actual. Busca la opción "isolation level" y verifica qué valor tiene:

- **read committed** → Es el valor por defecto y no impide INSERT ni UPDATE.
- **repeatable read o serializable** → Restringen lectura concurrente, pero no bloquean INSERT.
- **read uncommitted** → No bloquea nada (permite lecturas sucias).