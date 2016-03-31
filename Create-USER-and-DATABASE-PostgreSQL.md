Primeiro, conecte-se ao shell:
```
sudo su - postgres
psql
```

Agora crie o usuário substituindo o `<username>` e `<password>`:
```
CREATE USER <username> PASSWORD '<password>';
```

Agora Crie o banco de dados trocando `<dbname>` pelo nome do banco de dados e `<owner>`pelo _username_ do _owner_:
```
CREATE DATABASE <dbname> OWNER '<owner>';