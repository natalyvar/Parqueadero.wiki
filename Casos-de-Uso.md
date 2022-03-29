### Almacenar un destino de viaje
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | Nataly - 29-03-22 |
| Nombre | Registro Parqueadero |
| Descripción | Hacer un registro para un parqueadero con los siguientes datos placa, identificación y fecha, hora de ingreso y para la salida es la placa. |
| Datos entrada| Placa, fecha y hora de ingreso. |
| Datos salida| Placa |
| Actor | usuario |
| Requerimiento  base  | RQ01|
| Precondiciones  | N/A|
| Postcondiciones | N/A |

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Registrar los datos entrada que son placa, fecha, hora e identificación |  |
| 2. Hacer click sobre botón "Guardar"| 3. Validar que los datos no estén vacíos  |
| | 4. Registrar datos de salida que es la placa |

## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Los datos no son vacíos | 3.1. No almaceno  |
|  | 3.2. Mensaje en pantalla "Datos vacíos"|
|  | 3.3. Volver a la pantalla de Resgistro|
