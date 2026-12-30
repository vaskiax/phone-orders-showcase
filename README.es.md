# Pedidos por teléfono

[English](README.md) | Español

**Un agente de voz que toma pedidos de catering para que una persona los confirme.**

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/orders-es-dark.svg"><img src="assets/orders-es-light.svg" width="100%" alt="Un agente de voz que toma pedidos de catering para que una persona los confirme"></picture>

> El código es privado. Esta página explica el proyecto sin datos de clientes ni detalles de infraestructura.

Un negocio de catering recibe por teléfono pedidos largos, con cantidades, fechas y exenciones de impuestos en las que es fácil equivocarse. Este agente contesta en inglés, avisa que es un asistente de IA, consulta platos y disponibilidad, y deja un pedido en borrador. Una persona revisa y confirma cada uno.

El proyecto está en desarrollo.

## Cómo funciona

```mermaid
flowchart LR
    C["Quien llama"] <--> T["Línea telefónica"]
    T <-->|audio cifrado| B["Backend de voz"]
    B <--> M["Modelo de voz en tiempo real"]
    B --> O[("Pedidos, menú, impuestos")]
    O --> I["Pedido en borrador"]
    I --> R{"Revisión humana"}
    R --> F["Pedido confirmado"]
    B -->|"queja o petición"| P["Persona del equipo"]
```

## Qué lo hace interesante

- **El agente no puede confirmar un pedido.** Su trabajo siempre termina en un borrador y la confirmación se hace en el panel.
- **Cada llamada tiene presupuesto.** El costo se mide en vivo. Al llegar al límite de gasto o de tiempo, el agente se despide y cuelga.
- **Sabe cuándo apartarse.** Las quejas y los problemas de pago pasan a una persona del equipo.
- **Las transcripciones se limpian.** El pedido conserva los datos de contacto que necesita; en la transcripción se eliminan los datos personales.
- **Hecho para ser observado.** Métricas, registros y tableros cubren las llamadas, el consumo de tokens y la salud del servidor.

## Ingeniería

El repositorio contiene 484 pruebas y ejecuta controles de seguridad en cada cambio.

## Stack

TypeScript, Node.js, Express, Asterisk, Twilio, Gemini Live, PostgreSQL, Prisma, Next.js, Docker Compose, Prometheus, Grafana, Loki.

[Más proyectos de Andrey Gonzalez](https://github.com/vaskiax)
