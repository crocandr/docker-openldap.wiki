# OpenLDAP with Webmin

## System requirements

  - RAM: min. 100 Mbyte of Free ram

If you have not minimum sys. req. the LDAP container drops some weird errors.

## Usage

`docker-compose.yml`:
```
version: '3'

services:
  ldap:
    image: croc/openldap
    environment:
      DOMAIN: "mydomain.site"
      ADMINPASS: "MySecretPwd"
    volumes:
      - './ldap/data:/var/lib/ldap'
      - './ldap/extra:/etc/ldap/schema/extra'
      - '/etc/localtime:/etc/localtime:ro'
    ports:
      - '389:389'
    stdin_open: true
    tty: true
    command: /opt/start.sh
    restart: always
  ldap-webmin:
    image: croc/webmin
    depends_on:
      - ldap
    ports:
      - '15000:10000'
    stdin_open: true
    tty: true
    command: /opt/start.sh
    restart: always
```

```
docker-compose up -d
```

LDAP:
  - port: 389/TCP
  - admin DN: `cn=admin,dc=mydomain,dc=site`
  - admin password: `MySecretPwd`

Webmin:
  - https://< your docker host >:15000
  - Login: `root` / `SuperSecret`

## Config

You have to setup Webmin for manage LDAP installation. See the source for more informations.

## Source

  - https://github.com/crocandr/docker-openldap
  - https://github.com/crocandr/docker-webmin-ldap

