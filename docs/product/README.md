# Persephone — Diseño de producto

**Estado:** 📝 en revisión  
**Reconstruido:** 2026-08-08  
**Ámbito:** documento maestro previo a las specs.

> Derivado de README, arquitectura y código existentes. Las decisiones `D-*`
> son inferidas hasta aprobación explícita.

## 1. Producto

Persephone conecta una sesión de Claude Code con un canal de Discord o chat de
Telegram para enviar mensajes, notificaciones y archivos, recibir instrucciones
y transcribir audio localmente.

**Promesa propuesta:** *llevar el agente al canal donde ya trabaja el equipo sin
entregar secretos, privacidad ni control de la sesión.*

## 2. Usuarios

- desarrolladores que quieren controlar Claude Code desde chat;
- equipos que necesitan notificaciones y preguntas interactivas;
- operadores que usan voz o móvil para seguir una sesión.

## 3. Principios

| ID | Principio | Consecuencia |
|----|-----------|--------------|
| P1 | Secretos fuera del contenido | tokens nunca aparecen en respuestas o logs |
| P2 | Paridad de plataformas | las herramientas usan `MessagingClient` |
| P3 | Operaciones acotadas | tamaños, tiempos, buffer y opciones tienen límites |
| P4 | Espera cancelable | ningún listener puede bloquear indefinidamente |
| P5 | Privacidad local | audio se transcribe localmente por defecto |
| P6 | Errores no sensibles | MCP devuelve mensajes genéricos |
| P7 | Contrato estable | herramientas, skills y manifest evolucionan juntos |
| P8 | Fallar explícitamente | pérdida de conexión o límite excedido no simula éxito |

## 4. Decisiones inferidas

| ID | Decisión | Motivo observado | Revisar |
|----|----------|------------------|---------|
| D-01 | MCP sobre stdio | integración directa con Claude Code | soporte futuro de otros transportes |
| D-02 | Discord y Telegram comparten interfaz | evita lógica duplicada | matriz exacta de paridad |
| D-03 | buffer circular en memoria | simplicidad y baja latencia | pérdida al reiniciar y backpressure |
| D-04 | Whisper local/ONNX | privacidad y ausencia de API externa | consumo, descarga y modelos soportados |
| D-05 | una conexión activa por proceso | modelo de uso actual | multicanal y concurrencia |
| D-06 | errores públicos genéricos | evita fugas | estrategia de observabilidad interna |

## 5. Mapa inicial de features

- `F-platform-abstraction` — interfaz y adaptadores Discord/Telegram.
- `F-channel-lifecycle` — conexión y cambio de canal/chat.
- `F-message-tools` — envío, recepción, espera y notificaciones.
- `F-interactive-questions` — opciones y respuestas interactivas.
- `F-file-transfer` — validación y envío de archivos.
- `F-listening-skill` — bucle persistente de control.
- `F-audio-transcription` — descarga, decode, resample y Whisper.
- `F-configuration-secrets` — variables, tokens y validación.
- `F-plugin-packaging` — manifest, skills, instalación y release.
- `F-quality-coverage` — tests de plataformas, herramientas y audio.

## 6. Riesgos

| Riesgo | Impacto | Mitigación exigida |
|--------|---------|---------------------|
| fuga de token o error interno | crítico | redacción y tests adversariales |
| archivo/ruta maliciosa | alto | ruta absoluta, archivo regular y límites |
| bloqueo de sesión | alto | cancelación y timeout |
| divergencia Discord/Telegram | alto | contrato y matriz de paridad |
| audio consume memoria/CPU sin límite | alto | duración, tamaño y cancelación |
| mensajes perdidos por buffer | medio | comportamiento explícito y métricas |

## 7. Preguntas abiertas

- ¿Debe soportar varios canales simultáneos?
- ¿Qué garantías de entrega y orden ofrece cada herramienta?
- ¿Cómo se diagnostican fallos sin exponer detalles por MCP?
- ¿Qué política de descarga/cache tiene el modelo Whisper?
- ¿Qué parte de la paridad Discord/Telegram es contractual?
