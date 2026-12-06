# aosu-desktop (nombre provisional)

[![Patrocinar en GitHub](https://img.shields.io/badge/%E2%9D%A4%20Patrocinar%20en%20GitHub-EA4AAA?style=for-the-badge&logo=githubsponsors&logoColor=white)](https://github.com/sponsors/Ebenhoeh80)
[![Donar por PayPal](https://img.shields.io/badge/%E2%9D%A4%20Donar-PayPal-00457C.svg?style=for-the-badge&logo=paypal&logoColor=white)](https://www.paypal.com/pool/9p84qTHCFr?sr=wccr)
[![Buy Me a Coffee](https://img.shields.io/badge/%E2%98%95%20Buy%20me%20a%20coffee-FFDD00.svg?style=for-the-badge&logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/daneben)

**Idioma:** [English](README.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · **Español**



Proyecto independiente de código abierto (licencia MIT) para un cliente de escritorio en Linux y Windows destinado a ecosistemas de cámaras basados en Tuya. Aosu es el primer ecosistema compatible, pero no el único posible. No está afiliado a Aosu/Glazero. No se utiliza código fuente, gráficos ni marcas de la aplicación original.

## Estado: interfaz de producto completa, rutas de datos reales para inventario y eventos; medios solo con un adaptador autorizado

**Versión v0.1.1 (2 de diciembre de 2026):** versión de mantenimiento con dependencias actualizadas; sin cambios funcionales. Detalles en [RELEASE_NOTES.md](RELEASE_NOTES.md) y [CHANGELOG.md](CHANGELOG.md); versiones en alemán en [RELEASE_NOTES.de.md](RELEASE_NOTES.de.md) y [CHANGELOG.de.md](CHANGELOG.de.md).

La aplicación es **totalmente utilizable sin ninguna cámara real, sin cuenta en la nube y sin un `local_key` resuelto** — es intencionado: el inventario de dispositivos, el historial de eventos, el centro de notificaciones, el centro de diagnóstico y los ajustes funcionan completamente con dispositivos simulados. Además, existen rutas reales de solo lectura: inventario en la nube y firmware, el flujo de eventos de la nube (`/v1/event/getImageList`; `errno=0` verificado en directo, actualmente sin filas en la cuenta de prueba), así como `push-log`. La vista en directo, la comunicación bidireccional (talk), las grabaciones, el PTZ y los comandos son operables en la interfaz, pero solo surten efecto con un transporte con licencia y verificado. El adaptador oficial de Tuya está implementado y probado con tests unitarios, pero todavía **no verificado en directo**. Por qué la autenticación real tardó tanto: `docs/adr-0001-client-strategy.md`, `docs/adr-0002-path-reassessment.md`.

### Qué puede hacer un usuario nuevo (sin hardware)

1. Iniciar la aplicación → la introducción explica qué es real y qué está simulado.
2. Explorar el **inventario de dispositivos**, filtrar (fabricante/estado), ordenar, agrupado por fabricante — incluido un segundo fabricante deliberadamente ficticio («Kestrel Labs») para comprobar la arquitectura.
3. **Entrar en un dispositivo**: resumen, **Medios y control**, diagnóstico, transporte, eventos, notificaciones, metadatos. La pestaña de medios muestra solo respuestas reales del transporte activo; las funciones no compatibles aparecen como errores, nunca como un flujo o un comando inventado.
4. **Historial de eventos** con línea temporal, filtro de gravedad y búsqueda.
5. **Centro de notificaciones**: marcar como leídas, filtrar por gravedad.
6. **Centro de diagnóstico**: informe de capacidades, escaneo de puertos de red, exportación como JSON.
7. **Ajustes**: cambiar entre los transportes registrados (`mock`, `kestrel-mock`, `local`, `cloud`, `push-log`, `tuya-cloud`). `push-log` lee grabaciones push reales de un archivo JSONL y deriva de ellas eventos, actividad de dispositivos, analíticas y exportaciones. Para `cloud` y `tuya-cloud`, la contraseña y el secreto de cliente de Tuya permanecen respectivamente solo en RAM durante esta sesión.

## Lo que funciona hoy

| Área | Ruta | Estado (comprobado 2026-11-26) |
|---|---|---|
| Núcleo en Rust (trait `Transport`, modelo de capacidades, diagnóstico, registro, almacén de eventos) | `crates/aosu-core` | 89/89 tests en verde, 5 sondas en directo ignoradas deliberadamente (1 E2E con una grabación real) |
| Inicio de sesión real en la nube, lista de dispositivos, consulta de firmware y flujo de eventos | `crates/aosu-core/src/transports/cloud` | verificado en directo: HTTP 200, `errno=0`, 5 dispositivos, 5 versiones de firmware; `/v1/event/getImageList` responde con `errno=0` y campos observados (cuenta de prueba: 0 filas). Credenciales solo en RAM, URL e identificadores de imágenes descartados |
| Adaptador oficial de la nube de Tuya (proyecto IoT propio, «Link App Account») | `crates/aosu-core/src/transports/tuya_cloud.rs` | compila y tiene tests unitarios; live, talk, comandos DP, cargas PTZ y reproducción en la nube están conectados, pero **no verificados en directo**. Sin secretos de APK; configuración, token y URL de streams solo en el proceso |
| Protocolo LAN de Tuya reutilizable | `crates/tuya-lan-protocol` | 5/5 tests en verde, independiente de la marca |
| Aplicación de escritorio (Tauri + React), interfaz de producto completa incluida la pestaña de medios | `app/` | 58/58 Vitest, 7/7 Playwright; el respaldo sin conexión conoce los 6 transportes del registro; DTO sin respaldo de mock para live, talk, grabaciones y comandos |
| Integración con Home Assistant (modelo + puente de notificaciones) | `homeassistant/custom_components/aosu` | 12/12 tests en verde |
| Puente push, pipeline de eventos y almacén | `tools/notification_bridge.py`, `tools/event_pipeline.py`, `tools/event_store.py` | 44/44 tests en verde (14 puente, 16 pipeline, 10 almacén, 4 sonda LAN) |
| Diagnóstico LAN pasivo | `tools/lan_probe.py` | accesible desde la interfaz |

Consulte el `README.md` correspondiente en `app/` y `homeassistant/` para los comandos de desarrollo, `docs/ROADMAP.md` para el progreso y `docs/ecosystem-integration.md` para la arquitectura de la plataforma.

## Colaborar: compruebe su propia estación base por LAN

Si tiene una H1L en su propia red, una prueba pasiva ayuda (solo lectura y comprobación de puertos, sin inicio de sesión, sin nube):

```
python tools/lan_probe.py --listen 120
python tools/lan_probe.py --host <IP of the H1L>
```

Publique los resultados como issue, sin números de serie, direcciones MAC ni datos de cuenta.

## Límites

Sin extracción de claves de aplicaciones OEM, sin eludir mecanismos de protección, sin acceso a cuentas o dispositivos ajenos. El adaptador de Tuya usa únicamente un proyecto IoT propio y el enlace OAuth documentado «Link App Account»; `client_secret`, tokens, URL de streams y datos de sesión permanecen en RAM y nunca se registran ni se almacenan. Los medios en directo siguen bloqueados mientras no exista una ruta comprobada y conforme a la licencia: la comunicación bidireccional necesita go2rtc local, las grabaciones en la nube una URL de callback HTTPS accesible públicamente, y el PTZ una prueba STOP exitosa. Consulte [SECURITY.md](SECURITY.md).

## ❤️ Apoya este proyecto

<div align="center">

**Desarrollo y mantengo este proyecto en mi tiempo libre y pago yo mismo los costes: mi tiempo, la electricidad, las herramientas y el equipo informático.**

El patrocinio es voluntario y no da derecho a soporte, funciones ni tiempos de respuesta. Cada aportación, por pequeña que sea, ayuda. ¡Gracias! 🙏

  <img src="https://img.shields.io/badge/%E2%9D%A4%20Patrocinar%20en%20GitHub-EA4AAA?style=for-the-badge&logo=githubsponsors&logoColor=white" alt="Patrocinar en GitHub" height="42">
</a>
  <img src="https://img.shields.io/badge/%E2%9D%A4%20Donar-PayPal-00457C?style=for-the-badge&logo=paypal&logoColor=white" alt="Donar por PayPal" height="42">
</a>
  <img src="https://img.shields.io/badge/%E2%98%95%20Buy%20me%20a%20coffee-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=black" alt="Buy Me a Coffee" height="42">
</a>

</div>

## Licencia

MIT, véase [LICENSE](LICENSE). Todos los hallazgos, documentos y scripts propios de este proyecto están cubiertos por esta licencia. Los proyectos de terceros (p. ej. `smart-aosu-cloud`, PolyForm Strict) solo se enlazan y se evalúan; su código no se incorpora.
