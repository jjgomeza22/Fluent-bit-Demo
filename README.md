# 🚀 Demo de Pipeline de Logs con Fluent Bit en Docker

Este directorio contiene la configuración necesaria para levantar un pipeline de observabilidad local utilizando **Fluent Bit**. El objetivo de este proyecto es demostrar cómo capturar, transformar y redirigir logs desde múltiples fuentes hacia múltiples destinos en tiempo real.

## ⚙️ ¿Qué hace este archivo de configuración?

El archivo `fluent-bit.conf` implementa la siguiente tubería (pipeline) de datos:

### 📥 1. Entradas (Inputs)
- **Random (`datos.random`):** Genera datos numéricos aleatorios cada 5 segundos. Sirve para simular una aplicación que está constantemente emitiendo logs.
- **Servidor HTTP (`app.logs`):** Levanta un servidor web interno en el puerto `9880`. Permite recibir peticiones HTTP externas (por ejemplo, desde Postman o una aplicación real) con logs estructurados en JSON.

### 🗃️ 2. Filtros (Filters)
- **Record Modifier:** Intercepta todos los logs recolectados (usando el Match `*`) y les inyecta un nuevo campo estático llamado `"appName"` con el valor `"Fluent bit"`. Esto demuestra cómo enriquecer los logs antes de enviarlos a su destino final.

### 📤 3. Salidas (Outputs)
- **Consola (`stdout`):** Imprime todos los logs procesados directamente en la terminal para depurar y ver qué está pasando en tiempo real.
- **Webhook HTTP (`http`):** Envía los logs procesados a un destino en la nube (en este caso, `webhook.site` con el identificador `2c35764e-175e-47cd-9b86-7374ea2c9532`) mediante una petición POST encriptada (TLS).

---

## 🛠️ Requisitos Previos

1. **Docker** instalado y ejecutándose en tu máquina (o en la WSL).
2. **Postman** (o cURL) para enviar logs de prueba.

---

## 🚀 Cómo ejecutar el proyecto

Asegúrate de estar en la misma carpeta donde se encuentra tu archivo `fluent-bit.conf` y ejecuta el siguiente comando en tu terminal:

```bash
docker run --rm --name fluent-bit-demo \
  -p 9880:9880 \
  -v $(pwd)/fluent-bit.conf:/fluent-bit/etc/fluent-bit.conf:ro \
  fluent/fluent-bit:latest