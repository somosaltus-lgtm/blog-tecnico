# Post-Mortem Constructivo: Resolución del Incidente en la API de Pagos (Checkout V1)

## 1. Contexto
El incidente ocurrió en el microservicio de Checkout de nuestra plataforma de comercio electrónico durante el despliegue de la versión 1.4.2. El entorno afectado fue producción, impactando directamente de forma asrincrónica a los usuarios que intentaban realizar pagos con tarjetas de crédito internacionales. El stack tecnológico involucrado incluye Node.js, Express y la integración externa con la pasarela de pagos Stripe.

## 2. Problema (El Desafío Técnico)
Tras el despliegue automatizado, el sistema comenzó a registrar un pico del 45% en errores de tipo `502 Bad Gateway` en el módulo de autenticación del pago. Los usuarios experimentaban una carga indefinida en la pantalla de confirmación, lo que provocó la parálisis total de las compras internacionales durante un lapso de 35 minutos. 

El diagnóstico sistemático inicial mediante la revisión de logs de producción reveló que un parche rápido implementado anteriormente (deuda técnica acumulada) generaba un bucle infinito al no recibir respuesta inmediata del servidor externo de Stripe, provocando un colapso por *timeout* en nuestro servidor.

## 3. Acciones (Enfoque Post-Mortem Blameless)
Siguiendo una cultura orientada al aprendizaje y la seguridad psicológica, aislamos el problema separando a las personas del error técnico:

* **Aislamiento en Rama Temática (*Hotfix*):** De manera inmediata ante la presión, el equipo aplicó técnicas de autorregulación emocional para evitar decisiones impulsivas. Se creó la rama específica `hotfix/checkout-timeout-issue` aislada del flujo principal para trabajar en la solución de manera segura y transparente.
* **Análisis de Causa Raíz (Técnica de los 5 Porqués):**
  1. *¿Por qué falló el checkout?* Porque el servidor no respondía (Timeout).
  2. *¿Por qué dio timeout?* Porque se quedó atrapado en un bucle de reintentos con la API de Stripe.
  3. *¿Por qué reintentaba indefinidamente?* Porque el código de la deuda técnica anterior no tenía un límite máximo de intentos configurado.
  4. *¿Por qué no tenía límite?* Porque se aplicó un parche rápido bajo presión de tiempo en el último sprint.
  5. *¿Por qué se priorizó el parche rápido?* Porque no se documentó la complejidad del cambio de stack externo en su momento, priorizando la velocidad operativa sobre la arquitectura sostenible.
* **Implementación y Validación:** Se reescribió el módulo aplicando un patrón de *Circuit Breaker* para limitar los reintentos a un máximo de 3. Se abrió un Pull Request Informativo detallando el problema con evidencias de logs. El cambio fue validado en el entorno de testing, aprobado por revisión de pares y fusionado a la rama principal (*main*) para mitigar el incidente de inmediato.

## 4. Aprendizajes e Impacto Operativo
Gracias a la documentación clara y al análisis basado en datos objetivos, transformamos este error de infraestructura en un activo de mejora continua para la organización:
* **Reducción del MTTR (Mean Time To Repair):** Al registrar este incidente en nuestras plantillas estándar, ante futuros fallos similares en la API externa, el equipo podrá identificar y aislar el problema en menos de 10 minutos.
* **Mitigación de Deuda Técnica:** Se estableció en Jira un checklist obligatorio que prohíbe el uso de parches de reintentos sin límites de *timeout* configurados.
* **Cultura Resiliente:** El equipo reforzó su confianza mutua al comprobar que los incidentes críticos se gestionan bajo transparencia colaborativa y feedback sincero, erradicando por completo el miedo a equivocarse o a reportar fallas a tiempo.

---

## Reflexión sobre la aplicación de Sinceridad Radical (*Radical Candor*)
Durante la resolución de este incidente, el equipo de desarrollo aplicó el modelo de *Radical Candor* (Sinceridad Radical) combinando el desafío directo con el cuidado personal. Al detectar que la causa raíz residía en un parche defectuoso subido por un compañero en el sprint anterior, la comunicación por canales de Slack evitó totalmente los juicios personales o las búsquedas de culpabilidad. 

En su lugar, mediante revisiones de código sinceras y empáticas, nos enfocamos en el problema de la deuda técnica acumulada, ofreciendo apoyo profesional mutuo para resolver la falla en conjunto. Esto demostró que se puede ser extremadamente directo y honesto sobre los errores del código sin dañar la seguridad psicológica ni las relaciones interpersonales del equipo técnico.
