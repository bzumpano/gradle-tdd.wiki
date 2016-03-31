Primeiro, conecte-se ao shell:
```
sudo su - postgres
psql
```

Agora crie o usuário substituindo o `<username>` e `<password>`:
```
CREATE USER <username> PASSWORD '<password>';
```

Agora Crie o banco de dados:
```
CREATE DATABASE <dbname> OWNER '<username>';