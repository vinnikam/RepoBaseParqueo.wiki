### Almacenar un destino de viaje
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | @Vinni - 26/08/2014|
| Nombre | Ver información del álbum |
| Descripción | El usuario puede visualiza los datos del álbum tales como nombre, autor o autores, año y empresa de discos. Adicionalmente visualizará el listado de las canciones visualizando nombre, autor y tiempo. La Lista debe estar ordenada por año del álbum de menor a mayor.  |
| Datos entrada| N/A |
| Datos salida| nombre álbum, autor o autores, año, empresa discos, listado de discos (nombre, autor y tiempo)  |
| Actor | usuario |
| Requerimiento  base  | RQ01 |
| Precondiciones  | Existencia del álbum |
| Postcondiciones | N/A  |
| Mockup| N/A  |

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Hace click sobre el nombre del álbum |  |
| | 2. Se consulta en la persistencia los datos del álbum |
| | 3. Se carga en la pantalla la información del álbum y sus canciones |



## Excepciones

| Paso | Solución|
| -----| ---- |
| 2. Al consultar la información se obtiene una abrupta desconexión de la persistencia | Generar un mensaje en un popup  |
> [!WARNING]
> No se tiene conexión con los datos


