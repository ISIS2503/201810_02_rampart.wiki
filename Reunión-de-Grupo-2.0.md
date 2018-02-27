# Actividad de Diseño Detallado

## Middleware 

### Entidad Física
**Estructura de Mensaje**
la tarjeta Wiring enviará las siguientes cadenas a MQTT: 

"A0" - Estado normal

"A1" - Puerta abierta

"A2" - Movimiento sospechoso 

"A3" - Clave errónea 


### MQTT 
**URI**

Tópicos

***URI GENERAL***

{idAlarma}/conjunto{idConjunto}/Torre{idTorre}/Piso{idPiso}/Int{idApto}

***URI EXCEPCIONES***
En caso de no existir alguno de los parametros, se usaría.

{idAlarma}/conjunto{0}/Torre{0}/Piso{idPiso}/Int{idApto}

{idAlarma}/conjunto{0}/Torre{0}/Piso{0}/Int{idApto}

Donde

Tipo de Alarma:

A0 - Estado normal

A1 - Puerta abierta

A2 - Movimiento sospechoso 

A3 - Clave errónea 



**Filtros**
(#,*)

**Suscriptor: Propietario**
Puede acceder a todos los registros de la seguridad de su inmueble:

Activo representa que las notificaciones están Activadas, en caso contrario el estado sería: Inactivo.

Activo/A0/conjunto{idConjunto}/Torre{idTorre}/Piso{idPiso}/Int{idApto}
Activo/A1/conjunto{idConjunto}/Torre{idTorre}/Piso{idPiso}/Int{idApto}
Activo/A2/conjunto{idConjunto}/Torre{idTorre}/Piso{idPiso}/Int{idApto}
Activo/A3/conjunto{idConjunto}/Torre{idTorre}/Piso{idPiso}/Int{idApto}

Inactivo/A0/conjunto{idConjunto}/Torre{idTorre}/Piso{idPiso}/Int{idApto}
Inactiva/A1/conjunto{idConjunto}/Torre{idTorre}/Piso{idPiso}/Int{idApto}
Inactiva/A2/conjunto{idConjunto}/Torre{idTorre}/Piso{idPiso}/Int{idApto}
Inactivo/A3/conjunto{idConjunto}/Torre{idTorre}/Piso{idPiso}/Int{idApto}

**Descriptor: Seguridad Privada**

 Puede acceder a todos los registros de la seguridad de todos los inmuebles:

{idAlarma}/conjunto{idConjunto}/Torre{idTorre}/Piso{idPiso}/Int{idApto}