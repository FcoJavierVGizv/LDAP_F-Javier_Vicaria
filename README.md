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

## 3. Estructura del árbol de directorio (DIT)

Mediante archivos LDIF (en `files/ldif/`) se crean las unidades organizativas `Usuarios` y `Grupos`, y el grupo `webusers`, al que pertenecerá el usuario `jdoe`.

![Creación de las unidades organizativas](img/03-unidades-organizativas.png)

![Creación del grupo webusers](img/04-grupos.png)

## 4. Alta de usuarios y autenticación

Se genera el hash de la contraseña con `slappasswd`, se crea el usuario `jdoe` y se comprueba el LDAP Bind con `ldapwhoami`, tanto con la contraseña correcta como con una errónea.

![Generación del hash](img/05-slappasswd.png)

![Alta del usuario](img/06-usuario.png)

![Prueba de autenticación](img/07-ldapwhoami.png)

## 5. Integración de Apache con LDAP

### Cuenta de consulta

Se crea la cuenta `ldap-reader`, distinta del administrador, para que Apache pueda buscar usuarios y leer el grupo `webusers`.

![Alta de ldap-reader](img/08-ldap-reader.png)

![Consultas con ldap-reader](img/09-consultas-reader.png)

### Configuración de Apache

En `negocio` se crea el recurso `/privado` y la configuración `ldap-auth.conf`, que autentica contra LDAP y solo permite el acceso a los miembros de `webusers`. Ese archivo no se incluye en el repositorio porque contiene una contraseña.

![Activación de la configuración](img/10-apache-configtest.png)

## 6. Pruebas

### Acceso autorizado
![Acceso con contraseña correcta](img/11-acceso-correcto.png)

### Acceso denegado
![Acceso con contraseña incorrecta](img/12-acceso-denegado.png)

### Árbol completo del directorio
![Árbol completo](img/13a-arbol-completo.png)
![Árbol completo](img/13b-arbol-completo.png)