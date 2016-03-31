# How-to install PostgreSQL on CentOS
> Para essa página é usado o PostgreSQL 9.5 e CentOS 6.7. Quando for instalar, verifique se existe uma versão mais recente. 



Configurar repositorio YUM
--
Localize e edite o arquivo `/etc/yum.repos.d/CentOS-Base.repo`, seções [base] e [updates].  
Nas seções indicadas, é necessário acrescentar a seguinte linha (caso contrário as dependências podem não ser encontrados pelo repositório [base]):
```
exclude=postgresql*
```



Instalar _PGDG RPM file_
--
O _PGDG file_ varia para cada combinação de distribuição/arquitetura/versão do banco de dados.  
Busque em [http://yum.postgresql.org](http://yum.postgresql.org) a versão correta. Por exemplo, para instalar PostgreSQL 9.5 no CentOS 6 64-bit:  
```
yum localinstall https://download.postgresql.org/pub/repos/yum/9.5/redhat/rhel-6-x86_64/pgdg-centos95-9.5-2.noarch.rpm
```



Instalar o PostgreSQL
--
Para listar os pacotes disponíveis:  
```
yum list postgres*
``` 
Por exemplo, para instalar o _PostgreSQL 9.5 server_:  
```
yum install postgresql95-server
``` 



Configuração inicial
--
O primeiro comando (precisa ser executado somente uma vez) é inicializar o banco de dados _PGDATA_. 
```service postgresql-9.5 initdb```



Executar
--
Para iniciar o banco de dados, use:
```
sudo service postgresql-9.5 start
```
Outros comandos disponíveis são: `start`, `stop`, `restart`, `reload`



Liberar acesso remoto
--
- Editar `/etc/sysconfig/iptables` 
  - Insira a seguinte regra no local adequado: `-A INPUT -m state --state NEW -m tcp -p tcp --dport 5432 -j ACCEPT` 
- Recarregue as regras: `sudo service iptables restart` 
- Entre com o usuário `postgres`: `sudo su - postgres` 
- No arquivo `/var/lib/pgsql/9.5/data/postgresql.conf` adicione no local adequado a linha `listen_addresses = '*'` (Se necessário, troque o '*' pelos ips que terão acesso) 
- No arquivo `/var/lib/pgsql/9.5/data/pg_hba.conf` adicione no local adequado a linha `host    all             all             0.0.0.0/0               md5`
- Reinicie o PostgreSQL: `sudo service postgresql-9.5 restart` 

> Se o servidor de aplicação (por ex. Tomcat) estiver instalado na mesma máquina, o acesso será por `localhost`, então será necessário também trocar o método de autenticação para `md5` (o _default_ é `ident`).  
Ex.: Trocar `host    all             all             127.0.0.1/32            ident` por `host    all             all             127.0.0.1/32            md5`



Inicialização automática
--
Para iniciar o PostgreSQL automaticamente quando o OS inicia:  
```
chkconfig postgresql-9.5 on
```



--
## Referências
- https://wiki.postgresql.org/wiki/YUM_Installation
- http://www.cyberciti.biz/tips/postgres-allow-remote-access-tcp-connection.html