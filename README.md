# Práctica: Servidor LDAP

Despliegue de una infraestructura con DNS, servidor LDAP (OpenLDAP) y servidor web (Apache) con autenticación LDAP.

![Elementos principales de LDAP](img/diagrama-ldap.png)

## Parámetros de red

| Máquina | Nombre | IP |
|---|---|---|
| DNS | dns.javier.test | 192.168.57.5 |
| Web | negocio.javier.test | 192.168.57.7 |
| LDAP | ldap.javier.test | 192.168.57.8 |

## 1. Infraestructura con Vagrant

Se definen tres máquinas Debian Bookworm (dns, negocio y ldap) en el `Vagrantfile` y se levantan con `vagrant up`.

![Estado de las máquinas](img/01-vagrant-status.png)

## 2. Instalación y configuración base de OpenLDAP

En la máquina `ldap` se instalan `slapd` y `ldap-utils`, y con `dpkg-reconfigure slapd` se configura el dominio `javier.test` (base `dc=javier,dc=test`).

![Estructura base del directorio](img/02-ldapsearch-base.png)