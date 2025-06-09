# 🧠 Supuestos del Negocio y Capacidad Esperada

## MVP - Alcance funcional

Esta primera versión de la plataforma busca implementar las funcionalidades mínimas viables para una red social tipo Twitter:

- ✅ Publicación de tweets (con un límite de caracteres).
- ✅ Seguimiento y no seguimiento entre usuarios.
- ✅ Consulta del timeline propio, basado en los usuarios seguidos.

### Estrategia adoptada: Fan-out on Read

- Se adopta una estrategia de **fan-out on read**, en la cual el timeline del usuario se construye dinámicamente al momento de la consulta.
- Esta decisión simplifica el diseño inicial, evita replicación de datos innecesaria, y permite mantener consistencia eventual.
- En futuras iteraciones, se proyecta la posibilidad de incorporar una estrategia híbrida (fan-out on read + write) para usuarios de alta actividad o popularidad.

---

## 📊 Capacidad esperada

### Usuarios y relaciones proyectadas

| Métrica                           | Valor estimado                     |
|----------------------------------|-------------------------------------|
| Usuarios activos                 | Hasta 5.000.000                     |
| Seguimientos por usuario (máx.) | 7.500 (como en Instagram)           |
| Seguimientos promedio            | Entre 300 y 1.000                   |

> 📌 El sistema impone un límite máximo de 7.500 cuentas seguidas por usuario, como medida de escalabilidad, control de abuso y protección de la performance del timeline.

---

### Carga esperada (por día)

| Métrica                          | Valor estimado                     |
|----------------------------------|-------------------------------------|
| Tweets por usuario por día       | 5                                   |
| Tweets diarios totales           | 25.000.000                          |
| Escrituras promedio por segundo  | ~290 ops/seg (25M / 24h)           |
| Lecturas de timeline por día     | 10.000.000 (2 por usuario)         |
| Lecturas promedio por segundo    | ~115 ops/seg (pico estimado > 2.000)|

---

## ⚙️ Consideraciones arquitectónicas

- **OpenSearch** se utiliza para ejecutar búsquedas eficientes por múltiples `userId` (hasta 7.500), con orden global por `timestamp`, algo que no escala bien en bases relacionales tradicionales.
- **Redis** actúa como capa de cache de timeline para mejorar la latencia en accesos repetidos y reducir la carga sobre los servicios backend.
- El `Timeline Service` actúa como **orquestador**, agregando tweets desde los usuarios seguidos utilizando fan-out on read puro.
- La decisión de no precalcular timelines (fan-out on write) en esta etapa reduce el costo de almacenamiento y la complejidad operativa.

---

## 🛣️ Roadmap a futuro

Esta arquitectura deja abierta la posibilidad de:

- Introducir fan-out on write para ciertos perfiles o escenarios de alto tráfico.
- Precalcular timelines por lotes asíncronos para usuarios activos.
- Incorporar capas de recomendación o contenido sugerido en el timeline.

---

> ⚠️ Todas las decisiones arquitectónicas y técnicas están justificadas en función de un MVP sólido, escalable y racional, priorizando un modelo de crecimiento orgánico del sistema.
