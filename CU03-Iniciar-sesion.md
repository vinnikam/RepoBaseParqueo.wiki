
## Descripción

| Campo| Información|
| -----| ---- |
| Autor | @Vinni |
| Nombre | Iniciar sesion |
| Descripción | El Administrador y el votante deben iniciar sesión. El administrador con un nombre de usuario y contraseña asignados y posteriormente acceder a las funcionalidades. El Votantes se autentican usando únicamente su código de estudiante y código aleatorio. |
| Datos salida| N/A  |
| Actor | Administrador - Votante |
| Requerimiento  base  | RQ 1|
| Precondiciones  | El administrador recibirá sus datos de ingreso vía correo. El Votante usa su código único asignado en la entidad educativa y un código enviado por correo. |
| Postcondiciones | Acceso a las pantallas seguras  |
| Mockup| ![Mockup](https://github.com/user-attachments/assets/ec601ea7-b512-4794-9e70-d5fe8a355272) |

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Admin: Digita nombre de usuario y contraseña   |  |
| 2. Admin: Hace click sobre botón validar| 3. Lanza validación de los datos contra persistencia (BD)  |
| | 4. Redirección a la zona segura |


## Excepciones

| Paso | Solución|
| -----| ---- |
|3. No existe |1. Genera mensaje en pantalla **no existe usuario con los datos ingresados**. 2. Redirige a pantalla de inicio de sesión.  |
|4. Pagina segura no existe |1. Presenta mensaje **Espacio no disponible, intente despues**. 2. Redirige a pantalla de inicio de sesión. |

