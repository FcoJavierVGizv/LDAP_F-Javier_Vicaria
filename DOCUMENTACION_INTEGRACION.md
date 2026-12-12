# Integración de Apache con LDAP

## Funcionamiento

1. El usuario pide `http://192.168.57.7/privado/` e introduce usuario y contraseña.
2. Apache se conecta al servidor LDAP con la cuenta de consulta y busca el DN del usuario.
3. Apache intenta un bind con ese DN y la contraseña introducida.
4. Si es correcta, comprueba que el usuario pertenece al grupo `webusers`.

## URL LDAP

```
ldap://192.168.57.8:389/ou=Usuarios,dc=javier,dc=test?uid?sub?(objectClass=inetOrgPerson)
```

| Parte | Significado |
|---|---|
| `192.168.57.8:389` | Servidor LDAP y puerto (se usa la IP, sin depender del DNS) |
| `ou=Usuarios,dc=javier,dc=test` | Base de búsqueda |
| `uid` | Atributo que se compara con el nombre de usuario |
| `sub` | Busca en la base y en todos sus niveles inferiores |
| `(objectClass=inetOrgPerson)` | Filtro: solo entradas de personas |

## Cuenta de consulta

`cn=ldap-reader,dc=javier,dc=test`, configurada con `AuthLDAPBindDN` y `AuthLDAPBindPassword`. Se usa en lugar del administrador y no tiene permisos de escritura. Se han mantenido las ACL predeterminadas de Debian, que no limitan la lectura solo a esta cuenta, por lo que no es una configuración de mínimo privilegio para producción.

## Autorización por grupo

| Directiva | Función |
|---|---|
| `Require ldap-group cn=webusers,ou=Grupos,dc=javier,dc=test` | Solo acceden los miembros de `webusers` |
| `AuthLDAPGroupAttribute memberUid` | Atributo del grupo que contiene los miembros |
| `AuthLDAPGroupAttributeIsDN off` | El miembro se compara por nombre de usuario, no por DN |

## Seguridad

El archivo `/etc/apache2/conf-available/ldap-auth.conf` contiene la contraseña de consulta en texto claro: tiene permisos `600` y no se sube al repositorio. La práctica usa HTTP y LDAP sin TLS, algo que no debe hacerse en producción.