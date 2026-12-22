# Monitoreo con Wazuh y Suricata

Laboratorio de un centro de monitoreo: un servidor recibe los eventos de varios equipos, detecta ataques y avisa por correo.

## Arquitectura

| Equipo | Función |
|---|---|
| Ubuntu 24.04 | Servidor Wazuh: Manager, Indexer y Dashboard |
| Windows 10 | Agente Wazuh con Suricata |
| Windows Server 2022 | Agente Wazuh |
| Kali Linux | Agente Wazuh |
| Ubuntu | Equipo atacante |

## Qué se configuró

- Instalación del servidor Wazuh y de los tres agentes
- Suricata en Ubuntu y en Windows, con las reglas de Emerging Threats
- Envío de las alertas de Suricata a Wazuh desde `ossec.conf`
- Alertas por correo con Postfix. El puerto 587 falló y se resolvió usando el 465.

![Panel de Wazuh](img/panel-wazuh.png)

## Ataques simulados

| Objetivo | Prueba | Detección |
|---|---|---|
| Windows 10 | Acceso SSH con credenciales falsas | Logon Failure |
| Windows 10 | Escaneo de puertos con Nmap | Alerta ET SCAN de Suricata |
| Windows 10 | Descarga de prueba de testmyids.com | GPL ATTACK_RESPONSE |
| Windows 10 | Ping con paquetes de 65500 bytes | GPL ICMP PING |
| Windows 10 | Conexión a recursos SMB | Eventos de inicio de sesión remoto |
| Windows Server | Fuerza bruta a RDP, manual y con Hydra | Multiple Windows Logon Failures |
| Windows Server | Escaneo de puertos con Netcat | ET SCAN Potential SSH Scan |
| Windows Server | Acceso FTP no autorizado | Logon Failure |
| Windows Server | Consulta SNMP con comunidad pública | GPL SNMP public access |
| Kali Linux | Fuerza bruta a SSH con Hydra | Intentos con usuario inexistente |

Acceso SSH fallido en Windows 10:

![Alerta de SSH](img/alerta-ssh.png)

Escaneo con Nmap detectado por Suricata:

![Alerta de Nmap](img/alerta-nmap.png)

Fuerza bruta a RDP en Windows Server:

![Alerta de RDP](img/alerta-rdp.png)

Ataque con Hydra al SSH de Kali:

![Alerta de Hydra](img/alerta-hydra-ssh.png)

## Autores

Trabajo en grupo de Marlon Benavides, Cesar Garnica y Jose Villavicencio.
