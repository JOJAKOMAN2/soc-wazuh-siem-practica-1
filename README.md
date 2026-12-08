# SOC con Wazuh SIEM — Práctica 1

Laboratorio defensivo Blue Team para practicar el trabajo de un analista SOC: despliegue de Wazuh, conexión de un agente, detección de un fallo de autenticación, triage y mapeo a MITRE ATT&CK.

## Arquitectura

- Wazuh 4.14.11 en Docker, despliegue single-node: manager, indexer y dashboard.
- Datos en almacenamiento local dedicado del equipo anfitrión.
- Agente KALI en una red host-only de laboratorio, estado active, agente v4.14.11, Kali GNU/Linux 2026.3.
- Contraseña admin por defecto cambiada y login verificado. No se publican credenciales, hashes, certificados ni llaves.

![Dashboard antes de conectar agentes](img/01-dashboard-sin-agentes.png)

## Agente conectado

El primer agente quedó registrado como KALI y en estado active. La evaluación CIS reportó un score de 46%.

![Agente KALI active](img/02-agente-kali-active.png)

![Detalle del agente y CIS](img/03-detalle-cis.png)

## Línea base y prueba controlada

Antes de la prueba, Threat Hunting mostraba 196 eventos, Authentication failure en 0 y Authentication success en 1.

![Línea base](img/04-linea-base.png)

La prueba consistió en un único intento fallido de cambio a root con `su -c whoami` y una contraseña incorrecta, dentro del laboratorio.

![Prueba en terminal](img/05-prueba-terminal.png)

## Detección

Authentication failure pasó de 0 a 3. Wazuh generó tres alertas de nivel 5 a las 15:11 AST del 2026-12-08:

| Regla | Descripción |
| --- | --- |
| 5557 | unix_chkpwd: Password check failed |
| 5503 | PAM: User login failed |
| 5301 | User missed the password to change UID |

![Contadores tras la detección](img/06-deteccion-contadores.png)

![Eventos y reglas](img/07-eventos-reglas.png)

![Detalle del log](img/08-detalle-log.png)

Log clave, con el usuario redactado: `FAILED SU (to root) [usuario redactado] on pts/0`.

## Triage y MITRE ATT&CK

Conclusión: actividad benigna de laboratorio. Fue un intento único, controlado y sin éxito posterior, por lo que no se clasifica como incidente. Si el patrón se repitiera, se investigaría como posible T1110.001 Password Guessing, táctica Credential Access. La vista MITRE también mostró Valid Accounts y Sudo and Sudo Caching.

![MITRE ATT&CK](img/09-mitre-attack.png)

## Entregable visual

- [PDF de la práctica](practica-1-wazuh-siem.pdf)

## Privacidad

Las capturas fueron redactadas antes de publicar: identificadores de API, direcciones de red, usuario local, hostname y otros identificadores de sesión están tapados. Solo quedan visibles los datos seguros de la práctica.
