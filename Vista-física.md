
![deployment_diagram drawio](https://github.com/user-attachments/assets/0a934183-f8b5-40d3-a380-aab20448eed1)

_3 replicas para integraciones externas_

- En rosado, Base de datos en infraestructura de nube
- En amarillo, Bus de eventos

🔹 Infraestructura con Kubernetes y Docker

Contenedores con Docker.
Kubernetes para autoescalado y alta disponibilidad.
Kafka en clúster para tolerancia a fallos.
🔹 Optimización del rendimiento

"La arquitectura soporta hasta 500 pedidos simultáneos, escalando automáticamente con Kubernetes cuando la carga supera el 70% de CPU."

🔹 Alta disponibilidad con replicas

"Cada servicio tiene al menos tres réplicas. Si una instancia falla, Kubernetes redirige el tráfico sin afectar al usuario."
