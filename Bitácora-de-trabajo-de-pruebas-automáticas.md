# Tabla de Contenidos
- [General](#general)
- [Miembros](#miembros)
- [Aplicaciones a probar:](#aplicaciones-a-probar-)
  * [Wikipedia](#wikipedia)
  * [Glucosio](#glucosio)
  * [Car Report](#car-report)
  * [Mantis](#mantis)
  * [Open Source Billing](#open-source-billing-)
- [Herramientas](#herramientas)
# General
El objetivo de esta bitácora es el de servir como un registro del trabajo realizado durante la materia de MISO 4208.

# Miembros
- Gerson Florez
- Camilo Forero
- Sergio Bravo

# Aplicaciones a probar
## Wikipedia
### Descripción:
Wikipedia es una aplicación que no necesita introducción, pues se ha logrado consolidar como la enciclopedia líder en el mundo entero. 
### Plataforma:
Móvil - iOS
### Código Fuente:
https://github.com/wikimedia/wikipedia-ios 
## Glucosio
### Descripción:  
Es una aplicación móvil disponible para iOS y Android, sin embargo, para los objetivos de la asignatura se realizarán las pruebas para Android.

Esta aplicación está destinada para pacientes diabéticos, ya que les permite mantener un registro de diferentes mediciones que son importantes para este tipo de enfermedad, tal como niveles de azúcar en la sangre, peso, entre otros.
### Plataforma:
Móvil - Android
### Código Fuente:

https://github.com/Glucosio/glucosio-android

## Car Report
Esta aplicación Open Source se encuentra disponible para plataforma Android; está orientada a que los usuarios lleven un control sobre el consumo de combustible de los vehículos que tienen registrados en la aplicación.

Permite tener varios tipos de vehículo, registrar movimientos de combustible y a su vez, generar gráficas que permitan analizar el comportamiento del usuario, costos por kilometraje, entre otros.
### Plataforma:
Móvil - Android
### Código Fuente: 
https://bitbucket.org/frigus02/car-report/

## Mantis
### Descripción:
Mantis es una aplicación bastante interesante, pues es una opción gratuita y open source, que permite a sus usuarios reportar, y monitorear el estado de bugs.
### Plataforma:
Web
### Código Fuente: 
https://github.com/mantisbt/mantisbt

## Open Source Billing:
### Descripción:
Es una aplicación Open Source que permite crear y enviar facturas, administrar clientes y compañías. También permite realizar informes de ganancias, entre otros.
### Plataforma:
Web
### Código Fuente:
https://github.com/vteams/open-source-billing

Para instalarla localmente siga los pasos de instalación descritos en la pagina de github de la aplicación. Al finalizar los pasos de instalación tenga en cuenta lo siguiente:
Debe renombrar los archivos development.rb.copy y test.rb.copy por development.rb y test.rb respectivamente como se observa en la figura a continuación 

![](https://github.com/guflorezm/miso-4208/blob/master/imagenes-repo/environments-osb.png) 

Tambien puede utilizar la demo que se encuentra en la pagina oficial de la aplicación sino desea instalarla localmente
http://demo.opensourcebilling.org/

# Herramientas
El monitoreo de las pruebas, quién la realizó, el resultado que se obtuvo, qué se esperaba y qué se encontró, entre otros elementos, será registrado en este [documento](https://docs.google.com/spreadsheets/d/1hUNszF5HgN1uk1yPxDR3hWWFXvyU19vg0f9jVHM-OpU/edit?usp=sharing).

Para la realización de las pruebas se hará uso de:
- Xcode v8.3.2.
- Android Studio v2.3.
- Nightwatch.
- WebdriverIO