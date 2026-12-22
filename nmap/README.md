# Reconocimiento con Nmap

Laboratorio en Docker con una red aislada (172.28.0.0/24) para practicar cómo se identifica lo que hay en una red. El entorno fue entregado en clase.

## Pasos

| Objetivo | Comando |
|---|---|
| Encontrar equipos activos | `nmap -sn 172.28.0.0/24` |
| Ver puertos abiertos | `nmap -sS 172.28.0.30` |
| Comparar con conexión completa | `nmap -sT 172.28.0.21` |
| Identificar servicios y versiones | `nmap -sV 172.28.0.30` |
| Revisar un puerto UDP | `nmap -sU -p 5300 172.28.0.40` |

## Resultado del equipo con más servicios

```
PORT     STATE    SERVICE     VERSION
21/tcp   open     ftp         vsftpd 3.0.3
22/tcp   open     ssh         OpenSSH 9.2p1 Debian 2+deb12u10 (protocol 2.0)
23/tcp   open     telnet?
80/tcp   open     http        nginx 1.22.1
2000/tcp open     cisco-sccp?
5555/tcp filtered freeciv
8291/tcp open     unknown
```

El puerto 8291 respondió como MikroTik WinBox (simulado), por lo que parece un equipo de red.

## Qué se concluye

- FTP y Telnet envían las claves sin cifrar. Lo correcto es cerrarlos y dejar solo SSH.
- Dos servidores con el puerto 80 abierto usaban programas distintos (Apache y nginx). El número de puerto no basta para saber qué hay detrás.
- Un puerto `filtered` indica que algo, normalmente un firewall, bloquea la respuesta.
