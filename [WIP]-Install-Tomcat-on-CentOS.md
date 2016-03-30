Para esse artigo será usado o Tomcat 8.

Install Java 8
--
Verifique a versão do Java na máquina com o comando
```
java -version
```
A versão deve ser >= 8. 
Caso não tenha o Java instalado, execute:
```
sudo yum install java
```
Após instalar, verifique novamente a versão.


Install Tomcat 8
--

###Criar um usuário `tomcat`
- Crie um grupo:
```
sudo groupadd tomcat
```
- Agora, crie o usuário `tomcat`. Esse usuário vai pertencer ao grupo `tomcat`, terá a _home_ definida em `/opt/tomcat` (onde será instalado o Tomcat), e com shell definido como `/bin/false` (ninguém poderá fazer login com essa conta):
```
sudo useradd -M -s /bin/nologin -g tomcat -d /opt/tomcat tomcat
```
- Agora precisamos criar o diretório `/opt/tomcat` e dar as permissões adequadas:
```
sudo mkdir /opt/tomcat
```

###Instalação
Encontre a versão mais atual do Tomcat 8 na [página oficial](http://tomcat.apache.org/download-80.cgi), copie o link de download e instale usando `wget`.  
Exemplo:
```
cd /opt/tomcat
sudo wget http://ftp.unicamp.br/pub/apache/tomcat/tomcat-8/v8.0.33/bin/apache-tomcat-8.0.33.tar.gz
```
Extraia o arquivo e dê as permissões adequadas para o usuário `tomcat` no diretório `conf`
```
sudo tar xvf apache-tomcat-8*tar.gz --strip-components=1
sudo chgrp -R tomcat conf
sudo chmod g+rwx conf
sudo chmod g+r conf/*
```
Torne o usuário `tomcat` _owner_ dos diretórios `webapps`, `work`, `temp` e `logs`:
```
sudo chown -R tomcat webapps/ work/ temp/ logs/
```

init.d
--
- Para executar o Tomcat como _service_, é necessário criar o arquivo `/etc/init.d/tomcat8`:
```
sudo vi /etc/init.d/tomcat8
```
- Copie e cole o código abaixo:
```
#!/bin/bash
#
# tomcat8
#
# chkconfig: - 80 20
#
### BEGIN INIT INFO
# Provides: tomcat8
# Required-Start: $network $syslog
# Required-Stop: $network $syslog
# Default-Start:
# Default-Stop:
# Description: Tomcat 8
# Short-Description: start and stop tomcat
### END INIT INFO

## Source function library.
#. /etc/rc.d/init.d/functions
export JAVA_HOME=/usr/java/default
export JAVA_OPTS="-Dfile.encoding=UTF-8 \
  -Dnet.sf.ehcache.skipUpdateCheck=true \
  -XX:+UseConcMarkSweepGC \
  -XX:+CMSClassUnloadingEnabled \
  -XX:+UseParNewGC \
  -XX:MaxPermSize=128m \
  -Xms512m -Xmx512m"
export PATH=$JAVA_HOME/bin:$PATH
TOMCAT_HOME=/opt/tomcat
TOMCAT_USER=tomcat
SHUTDOWN_WAIT=20

tomcat_pid() {
  echo `ps aux | grep org.apache.catalina.startup.Bootstrap | grep -v grep | awk '{ print $2 }'`
}

start() {
  pid=$(tomcat_pid)
  if [ -n "$pid" ] 
  then
    echo "Tomcat is already running (pid: $pid)"
  else
    # Start tomcat
    echo "Starting tomcat"
    ulimit -n 100000
    umask 007
    /bin/su -p -s /bin/sh $TOMCAT_USER $TOMCAT_HOME/bin/startup.sh
  fi


  return 0
}

stop() {
  pid=$(tomcat_pid)
  if [ -n "$pid" ]
  then
    echo "Stoping Tomcat"
    /bin/su -p -s /bin/sh $TOMCAT_USER $TOMCAT_HOME/bin/shutdown.sh

    let kwait=$SHUTDOWN_WAIT
    count=0;
    until [ `ps -p $pid | grep -c $pid` = '0' ] || [ $count -gt $kwait ]
    do
      echo -n -e "\nwaiting for processes to exit";
      sleep 1
      let count=$count+1;
    done

    if [ $count -gt $kwait ]; then
      echo -n -e "\nkilling processes which didn't stop after $SHUTDOWN_WAIT seconds"
      kill -9 $pid
    fi
  else
    echo "Tomcat is not running"
  fi
 
  return 0
}

case $1 in
start)
  start
;; 
stop)   
  stop
;; 
restart)
  stop
  start
;;
status)
  pid=$(tomcat_pid)
  if [ -n "$pid" ]
  then
    echo "Tomcat is running with pid: $pid"
  else
    echo "Tomcat is not running"
  fi
;; 
esac    
exit 0
```
- Torne o arquivo executável:
```
sudo chmod +x /etc/init.d/tomcat8
```
- Configure o Tomcat para inicializar com o sistema:
```
sudo chkconfig tomcat8 on
```
- Inicialize o Tomcat com:
```
sudo service tomcat8 start
```


Configurar interface de gerenciamento Web
--


--
### Referências
- https://www.digitalocean.com/community/tutorials/how-to-install-apache-tomcat-8-on-centos-7
- https://www.rosehosting.com/blog/how-to-install-tomcat-8-on-a-centos-6-vps/