<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Wiki TPE Ingeniería de software: Trotamundos</h1>
<p>El fin de este proyecto es diseñar la arquitectura del sistema 'Trotamundos' mediante iteraciones ADD, documentando todas las decisiones elegidas con sus respectivas ventajas y desventajas, con sus distintos tipos de vistas (vista estática, dinámica, hexagonal, etc.), y mediante la elaboración de un prototipo.</p>
<h3>¿Qué es el sistema 'Trotamundos'?</h3>
<p>El sistema Trotamundos es un panel de gestión de viajes en línea para permitir a los viajeros ver todas sus reservas existentes organizadas por viaje, ya sea a través de la web o desde su dispositivo móvil. El objetivo es ofrecer un único punto de verdad para todos los arreglos de viaje (hoteles, autos, vuelos, trenes, autobuses) en una interfaz simple centrada en el viaje, mitigando la frustración de rastrear múltiples aplicaciones y bandejas de correo.</p>
<hr>
<h3>Requerimientos iniciales</h3>

Página | Qué contiene
-- | --
Diagrama de contexto | Límites del sistema y actores externos
Casos de uso | Qué hace el sistema
Atributos de calidad | Escenarios SEI de 6 partes
Árbol de utilidad | Escenarios priorizados (importancia, dificultad)
Restricciones y concerns | Lo no negociable y las preocupaciones de diseño
Drivers arquitectónicos | Resumen priorizado que guía el diseño


<h3>Código y seguimiento</h3>
<ul>
<li><a href="https://github.com/%3Cusuario%3E/trotamundos/tree/main/specs">Contratos (specs)</a>: OpenAPI y AsyncAPI</li>
<li><a href="https://github.com/%3Cusuario%3E/trotamundos/tree/main/prototype">Prototipo</a></li>
<li><a href="https://github.com/%3Cusuario%3E/trotamundos/blob/main/TEAM-LOG.md">Registro de trabajo del equipo</a></li>
</ul></body></html><!--EndFragment-->
</body>
</html># Wiki TPE Ingeniería de software: Trotamundos

El fin de este proyecto es diseñar la arquitectura del sistema 'Trotamundos' mediante iteraciones ADD, documentando todas las decisiones elegidas con sus respectivas ventajas y desventajas, con sus distintos tipos de vistas (vista estática, dinámica, hexagonal, etc.), y mediante la elaboración de un prototipo.

### ¿Qué es el sistema 'Trotamundos'?

El sistema Trotamundos es un panel de gestión de viajes en línea para permitir a los viajeros ver todas sus reservas existentes organizadas por viaje, ya sea a través de la web o desde su dispositivo móvil. El objetivo es ofrecer un único punto de verdad para todos los arreglos de viaje (hoteles, autos, vuelos, trenes, autobuses) en una interfaz simple centrada en el viaje, mitigando la frustración de rastrear múltiples aplicaciones y bandejas de correo.

---

### Requerimientos iniciales

| Página | Qué contiene |
|---|---|
| [[Diagrama de contexto](https://claude.ai/chat/Diagrama-de-contexto)](Diagrama-de-contexto) | Límites del sistema y actores externos |
| [[Casos de uso](https://claude.ai/chat/Casos-de-uso)](Casos-de-uso) | Qué hace el sistema |
| [[Atributos de calidad](https://claude.ai/chat/Atributos-de-calidad)](Atributos-de-calidad) | Escenarios SEI de 6 partes |
| [[Árbol de utilidad](https://claude.ai/chat/Arbol-de-utilidad)](Arbol-de-utilidad) | Escenarios priorizados (importancia, dificultad) |
| [[Restricciones y concerns](https://claude.ai/chat/Restricciones-y-concerns)](Restricciones-y-concerns) | Lo no negociable y las preocupaciones de diseño |
| [[Drivers arquitectónicos](https://claude.ai/chat/Drivers-arquitectonicos)](Drivers-arquitectonicos) | Resumen priorizado que guía el diseño |

### Iteraciones ADD

Todo el proceso está en una sola página: una explicación breve del método y los links a cada iteración.

- [[Proceso ADD e iteraciones](https://claude.ai/chat/Proceso-ADD)](Proceso-ADD)

### Documentación derivada de las iteraciones

| Página | Qué contiene |
|---|---|
| [[Arquitectura de Trotamundos](https://claude.ai/chat/Arquitectura)](Arquitectura) | Documento central: resumen de todo y trazabilidad entre drivers, decisiones y vistas |
| [[ADRs](https://claude.ai/chat/ADRs)](ADRs) | Decisiones de diseño con sus alternativas, ventajas y desventajas |
| [[Vistas](https://claude.ai/chat/Vistas)](Vistas) | Modelo de dominio, vista estática (módulos), componentes y conectores, despliegue, secuencias e interfaces |

### Código y seguimiento

- [[Contratos (specs)](https://github.com/%3Cusuario%3E/trotamundos/tree/main/specs)](https://github.com/<usuario>/trotamundos/tree/main/specs): OpenAPI y AsyncAPI
- [[Prototipo](https://github.com/%3Cusuario%3E/trotamundos/tree/main/prototype)](https://github.com/<usuario>/trotamundos/tree/main/prototype)
- [[Registro de trabajo del equipo](https://github.com/%3Cusuario%3E/trotamundos/blob/main/TEAM-LOG.md)](https://github.com/<usuario>/trotamundos/blob/main/TEAM-LOG.md)
