# Introducción y relación con el Tema 6

El Tema 6 pide una aplicación distribuida con microservicios comunicados mediante Kafka, donde un servicio reciba
información, otro la procese y los componentes puedan ejecutarse con Docker. Tomamos esos requisitos como
punto de partida y buscamos un caso que pudiéramos explicar de principio a fin sin esconder el recorrido del dato.

Nuestro flujo comienza cuando Control de Acceso recibe una placa y el tipo de movimiento. Desde ese momento
evitamos que un servicio llame directamente al siguiente: Kafka transporta el evento, Disponibilidad aplica las reglas
y Notificaciones recibe únicamente los cambios que le interesan. La interfaz muestra lo que ocurre, pero no
reemplaza ese recorrido real.

## Requisitos de la actividad y respuesta del proyecto

| Requisito | Respuesta implementada |
|---|---|
| Microservicios independientes | Acceso, Disponibilidad y Notificaciones tienen código, configuración, API y Dockerfile propios. |
| Comunicación mediante Kafka | Acceso publica en can-i-park.movimientos; Disponibilidad publica transiciones en can-i-park.estados. | 
| Un servicio recibe y otro procesa  | Acceso recibe placa/tipo; Disponibilidad aplica las reglas del estacionamiento. |
| Docker | Docker Compose construye y levanta Kafka, los tres microservicios y la interfaz | 
| Documentación | README, arquitectura, decisiones, pruebas, Github Wiki. | 
| Reutilización y modularidad | canipark_shared concentra contratos y utilidades Kafka; los servicios no importan código interno entre sí. | 

