## ДЗ-44 MySQL Replication  
##### Цель:  
+ Поработать с реаликацией MySQL.  

##### Задачи:  
+ Базу развернуть на мастере и настроить так, чтобы реплицировались таблицы:  
```
| bookmaker          |
| competition        |
 market              |
| odds               |
| outcome
```
+ Настроить GTID репликацию 

#### 1. Развертывание стенда  
+ Лог работы vagrant  
<details>  

```
D:\VBox\29_DHCP_PXE>vagrant destroy
    pxeclient: Are you sure you want to destroy the 'pxeclient' VM? [y/N] y
==> pxeclient: Destroying VM and associated drives...
    pxeserver: Are you sure you want to destroy the 'pxeserver' VM? [y/N] y
==> pxeserver: Destroying VM and associated drives...
    ansible: Are you sure you want to destroy the 'ansible' VM? [y/N] y
==> ansible: Destroying VM and associated drives...

D:\VBox\29_DHCP_PXE>dir
 Том в устройстве D имеет метку Data
 Серийный номер тома: D451-8A01

 Содержимое папки D:\VBox\29_DHCP_PXE

19.12.2025  08:43    <DIR>          .
19.12.2025  08:43    <DIR>          ..
10.12.2025  10:36    <DIR>          ansible
09.12.2025  18:43    <DIR>          http
09.12.2025  18:43               846 hw-29_structure.ps1
09.12.2025  16:57             1 404 README.md
11.12.2025  12:48             2 841 Vagrantfile
09.12.2025  15:59             3 455 Vagrantfile.default
10.12.2025  11:07               888 Vagrantfile.NN
10.12.2025  11:15             1 302 Vagrantfile.noname
19.12.2025  08:43             2 580 Ошибки_PXE.txt
               7 файлов         13 316 байт
               4 папок  62 869 291 008 байт свободно

D:\VBox\29_DHCP_PXE>cd ..\35_VPN

D:\VBox\35_VPN>vagrant destroy
==> ansible: VM not created. Moving on...
==> client: This machine used to live in D:/VBox/29_DHCP_PXE but it's now at D:/VBox/35_VPN.
==> client: Depending on your current provider you may need to change the name of
==> client: the machine to run it as a different machine.
    client: Are you sure you want to destroy the 'client' VM? [y/N] y
==> client: Destroying VM and associated drives...
==> server: This machine used to live in D:/VBox/35_VPN_server_1764760299538_12183 but it's now at D:/VBox/35_VPN.
==> server: Depending on your current provider you may need to change the name of
==> server: the machine to run it as a different machine.
    server: Are you sure you want to destroy the 'server' VM? [y/N] y
==> server: Destroying VM and associated drives...

D:\VBox\35_VPN>cd ..\44_MySQL_Replication

D:\VBox\44_MySQL_Replication>vagrant up
Bringing machine 'mysql1' up with 'virtualbox' provider...
Bringing machine 'mysql2' up with 'virtualbox' provider...
==> mysql1: Importing base box 'bento/ubuntu-22.04'...
==> mysql1: Matching MAC address for NAT networking...
==> mysql1: Checking if box 'bento/ubuntu-22.04' version '202510.26.0' is up to date...
==> mysql1: Setting the name of the VM: mysql1
==> mysql1: Clearing any previously set network interfaces...
==> mysql1: Preparing network interfaces based on configuration...
    mysql1: Adapter 1: nat
    mysql1: Adapter 2: hostonly
==> mysql1: Forwarding ports...
    mysql1: 22 (guest) => 2222 (host) (adapter 1)
==> mysql1: Running 'pre-boot' VM customizations...
==> mysql1: Booting VM...
==> mysql1: Waiting for machine to boot. This may take a few minutes...
    mysql1: SSH address: 127.0.0.1:2222
    mysql1: SSH username: vagrant
    mysql1: SSH auth method: private key
    mysql1: Warning: Connection reset. Retrying...
    mysql1: Warning: Remote connection disconnect. Retrying...
    mysql1:
    mysql1: Vagrant insecure key detected. Vagrant will automatically replace
    mysql1: this with a newly generated keypair for better security.
    mysql1:
    mysql1: Inserting generated public key within guest...
    mysql1: Removing insecure key from the guest if it's present...
    mysql1: Key inserted! Disconnecting and reconnecting using new SSH key...
==> mysql1: Machine booted and ready!
==> mysql1: Checking for guest additions in VM...
==> mysql1: Setting hostname...
==> mysql1: Configuring and enabling network interfaces...
==> mysql2: Importing base box 'bento/ubuntu-22.04'...
==> mysql2: Matching MAC address for NAT networking...
==> mysql2: Checking if box 'bento/ubuntu-22.04' version '202510.26.0' is up to date...
==> mysql2: Setting the name of the VM: mysql2
==> mysql2: Fixed port collision for 22 => 2222. Now on port 2200.
==> mysql2: Clearing any previously set network interfaces...
==> mysql2: Preparing network interfaces based on configuration...
    mysql2: Adapter 1: nat
    mysql2: Adapter 2: hostonly
==> mysql2: Forwarding ports...
    mysql2: 22 (guest) => 2200 (host) (adapter 1)
==> mysql2: Running 'pre-boot' VM customizations...
==> mysql2: Booting VM...
==> mysql2: Waiting for machine to boot. This may take a few minutes...
    mysql2: SSH address: 127.0.0.1:2200
    mysql2: SSH username: vagrant
    mysql2: SSH auth method: private key
    mysql2: Warning: Connection reset. Retrying...
    mysql2:
    mysql2: Vagrant insecure key detected. Vagrant will automatically replace
    mysql2: this with a newly generated keypair for better security.
    mysql2:
    mysql2: Inserting generated public key within guest...
    mysql2: Removing insecure key from the guest if it's present...
    mysql2: Key inserted! Disconnecting and reconnecting using new SSH key...
==> mysql2: Machine booted and ready!
==> mysql2: Checking for guest additions in VM...
==> mysql2: Setting hostname...
==> mysql2: Configuring and enabling network interfaces...

D:\VBox\44_MySQL_Replication>vagrant ssh mysql1
Welcome to Ubuntu 22.04.5 LTS (GNU/Linux 5.15.0-160-generic x86_64)

 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/pro

 System information as of Thu Dec 25 08:34:52 AM UTC 2025

  System load:           0.08
  Usage of /:            15.3% of 30.34GB
  Memory usage:          24%
  Swap usage:            0%
  Processes:             140
  Users logged in:       0
  IPv4 address for eth0: 10.0.2.15
  IPv6 address for eth0: fd17:625c:f037:2:a00:27ff:fe16:ddef


This system is built by the Bento project by Chef Software
More information can be found at https://github.com/chef/bento

Use of this system is acceptance of the OS vendor EULA and License Agreements.
vagrant@mysql1:~$ ping ya.ru
PING ya.ru (77.88.55.242) 56(84) bytes of data.

64 bytes from ya.ru (77.88.55.242): icmp_seq=1 ttl=255 time=35.7 ms
64 bytes from ya.ru (77.88.55.242): icmp_seq=2 ttl=255 time=33.7 ms
^C
--- ya.ru ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 1002ms
rtt min/avg/max/mdev = 33.682/34.701/35.721/1.019 ms
vagrant@mysql1:~$ sudo passwd root
New password:
Retype new password:
passwd: password updated successfully
vagrant@mysql1:~$ ls -l
total 0
vagrant@mysql1:~$ sudo apt install ansible
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
The following additional packages will be installed:
  ieee-data python3-argcomplete python3-dnspython python3-jmespath python3-kerberos python3-libcloud python3-lockfile python3-netaddr python3-ntlm-auth
  python3-pycryptodome python3-requests-kerberos python3-requests-ntlm python3-requests-toolbelt python3-selinux python3-simplejson python3-winrm python3-xmltodict
Suggested packages:
  cowsay sshpass python3-sniffio python3-trio python-lockfile-doc ipython3 python-netaddr-docs
The following NEW packages will be installed:
  ansible ieee-data python3-argcomplete python3-dnspython python3-jmespath python3-kerberos python3-libcloud python3-lockfile python3-netaddr python3-ntlm-auth
  python3-pycryptodome python3-requests-kerberos python3-requests-ntlm python3-requests-toolbelt python3-selinux python3-simplejson python3-winrm python3-xmltodict
0 upgraded, 18 newly installed, 0 to remove and 2 not upgraded.
Need to get 22.8 MB of archives.
After this operation, 243 MB of additional disk space will be used.
Do you want to continue? [Y/n] y
Get:1 http://us.archive.ubuntu.com/ubuntu jammy-updates/main amd64 python3-pycryptodome amd64 3.11.0+dfsg1-3ubuntu0.1 [1,029 kB]
Get:2 http://us.archive.ubuntu.com/ubuntu jammy/main amd64 python3-dnspython all 2.1.0-1ubuntu1 [123 kB]
Get:3 http://us.archive.ubuntu.com/ubuntu jammy/main amd64 ieee-data all 20210605.1 [1,887 kB]
Get:4 http://us.archive.ubuntu.com/ubuntu jammy/main amd64 python3-netaddr all 0.8.0-2 [309 kB]
Get:5 http://us.archive.ubuntu.com/ubuntu jammy/universe amd64 ansible all 2.10.7+merged+base+2.10.8+dfsg-1 [17.5 MB]
Get:6 http://us.archive.ubuntu.com/ubuntu jammy/universe amd64 python3-argcomplete all 1.8.1-1.5 [27.2 kB]
Get:7 http://us.archive.ubuntu.com/ubuntu jammy/main amd64 python3-jmespath all 0.10.0-1 [21.7 kB]
Get:8 http://us.archive.ubuntu.com/ubuntu jammy/universe amd64 python3-kerberos amd64 1.1.14-3.1build5 [23.0 kB]
Get:9 http://us.archive.ubuntu.com/ubuntu jammy/main amd64 python3-lockfile all 1:0.12.2-2.2 [14.6 kB]
Get:10 http://us.archive.ubuntu.com/ubuntu jammy/main amd64 python3-simplejson amd64 3.17.6-1build1 [54.7 kB]
Get:11 http://us.archive.ubuntu.com/ubuntu jammy/universe amd64 python3-libcloud all 3.2.0-2 [1,554 kB]
Get:12 http://us.archive.ubuntu.com/ubuntu jammy/universe amd64 python3-ntlm-auth all 1.4.0-1 [20.4 kB]
Get:13 http://us.archive.ubuntu.com/ubuntu jammy/universe amd64 python3-requests-kerberos all 0.12.0-2 [11.9 kB]
Get:14 http://us.archive.ubuntu.com/ubuntu jammy/universe amd64 python3-requests-ntlm all 1.1.0-1.1 [6,160 B]
Get:15 http://us.archive.ubuntu.com/ubuntu jammy/main amd64 python3-requests-toolbelt all 0.9.1-1 [38.0 kB]
Get:16 http://us.archive.ubuntu.com/ubuntu jammy/universe amd64 python3-selinux amd64 3.3-1build2 [159 kB]
Get:17 http://us.archive.ubuntu.com/ubuntu jammy/universe amd64 python3-xmltodict all 0.12.0-2 [12.6 kB]
Get:18 http://us.archive.ubuntu.com/ubuntu jammy/universe amd64 python3-winrm all 0.3.0-2 [21.7 kB]
Fetched 22.8 MB in 9s (2,446 kB/s)
Selecting previously unselected package python3-pycryptodome.
(Reading database ... 45823 files and directories currently installed.)
Preparing to unpack .../00-python3-pycryptodome_3.11.0+dfsg1-3ubuntu0.1_amd64.deb ...
Unpacking python3-pycryptodome (3.11.0+dfsg1-3ubuntu0.1) ...
Selecting previously unselected package python3-dnspython.
Preparing to unpack .../01-python3-dnspython_2.1.0-1ubuntu1_all.deb ...
Unpacking python3-dnspython (2.1.0-1ubuntu1) ...
Selecting previously unselected package ieee-data.
Preparing to unpack .../02-ieee-data_20210605.1_all.deb ...
Unpacking ieee-data (20210605.1) ...
Selecting previously unselected package python3-netaddr.
Preparing to unpack .../03-python3-netaddr_0.8.0-2_all.deb ...
Unpacking python3-netaddr (0.8.0-2) ...
Selecting previously unselected package ansible.
Preparing to unpack .../04-ansible_2.10.7+merged+base+2.10.8+dfsg-1_all.deb ...
Unpacking ansible (2.10.7+merged+base+2.10.8+dfsg-1) ...
Selecting previously unselected package python3-argcomplete.
Preparing to unpack .../05-python3-argcomplete_1.8.1-1.5_all.deb ........................................................................................................]
Unpacking python3-argcomplete (1.8.1-1.5) ...............................................................................................................................]
Selecting previously unselected package python3-jmespath.................................................................................................................]
Preparing to unpack .../06-python3-jmespath_0.10.0-1_all.deb ...
Unpacking python3-jmespath (0.10.0-1) ...###.............................................................................................................................]
Selecting previously unselected package python3-kerberos.................................................................................................................]
Preparing to unpack .../07-python3-kerberos_1.1.14-3.1build5_amd64.deb ...
Unpacking python3-kerberos (1.1.14-3.1build5) ...........................................................................................................................]
Selecting previously unselected package python3-lockfile.................................................................................................................]
Preparing to unpack .../08-python3-lockfile_1%3a0.12.2-2.2_all.deb ...
Unpacking python3-lockfile (1:0.12.2-2.2) ...########....................................................................................................................]
Selecting previously unselected package python3-simplejson...............................................................................................................]
Preparing to unpack .../09-python3-simplejson_3.17.6-1build1_amd64.deb ...
Unpacking python3-simplejson (3.17.6-1build1) ...########................................................................................................................]
Selecting previously unselected package python3-libcloud.##..............................................................................................................]
Preparing to unpack .../10-python3-libcloud_3.2.0-2_all.deb ...
Unpacking python3-libcloud (3.2.0-2) ...#####################............................................................................................................]
Selecting previously unselected package python3-ntlm-auth.#####..........................................................................................................]
Preparing to unpack .../11-python3-ntlm-auth_1.4.0-1_all.deb ...
Unpacking python3-ntlm-auth (1.4.0-1) ...########################........................................................................................................]
Selecting previously unselected package python3-requests-kerberos.#......................................................................................................]
Preparing to unpack .../12-python3-requests-kerberos_0.12.0-2_all.deb ...
Unpacking python3-requests-kerberos (0.12.0-2) ...###################....................................................................................................]
Selecting previously unselected package python3-requests-ntlm.#########..................................................................................................]
Preparing to unpack .../13-python3-requests-ntlm_1.1.0-1.1_all.deb ...
Unpacking python3-requests-ntlm (1.1.0-1.1) ...##########################................................................................................................]
Selecting previously unselected package python3-requests-toolbelt.#########..............................................................................................]
Preparing to unpack .../14-python3-requests-toolbelt_0.9.1-1_all.deb ...
Unpacking python3-requests-toolbelt (0.9.1-1) ...############################............................................................................................]
Selecting previously unselected package python3-selinux.########################.........................................................................................]
Preparing to unpack .../15-python3-selinux_3.3-1build2_amd64.deb ...
Unpacking python3-selinux (3.3-1build2) ...#######################################.......................................................................................]
Selecting previously unselected package python3-xmltodict.##########################.....................................................................................]
Preparing to unpack .../16-python3-xmltodict_0.12.0-2_all.deb ...
Unpacking python3-xmltodict (0.12.0-2) ...############################################...................................................................................]
Selecting previously unselected package python3-winrm.##################################.................................................................................]
Preparing to unpack .../17-python3-winrm_0.3.0-2_all.deb ...
Unpacking python3-winrm (0.3.0-2) ...#####################################################...............................................................................]
Setting up python3-lockfile (1:0.12.2-2.2) ...##############################################.............................................................................]
Setting up python3-requests-toolbelt (0.9.1-1) ...##############################################.........................................................................]
Setting up python3-ntlm-auth (1.4.0-1) ...##########################################################.....................................................................]
Setting up python3-pycryptodome (3.11.0+dfsg1-3ubuntu0.1) ...###########################################.................................................................]
Setting up python3-kerberos (1.1.14-3.1build5) ...###########################################################............................................................]
Setting up python3-simplejson (3.17.6-1build1) ...###############################################################........................................................]
Setting up python3-xmltodict (0.12.0-2) ...##########################################################################....................................................]
Setting up python3-jmespath (0.10.0-1) ...###############################################################################................................................]
Setting up python3-requests-kerberos (0.12.0-2) ...##########################################################################............................................]
Setting up ieee-data (20210605.1) ...############################################################################################........................................]
Setting up python3-dnspython (2.1.0-1ubuntu1) ...####################################################################################....................................]
Setting up python3-selinux (3.3-1build2) ...#############################################################################################................................]
Setting up python3-argcomplete (1.8.1-1.5) ...################################################################################################...........................]
Setting up python3-requests-ntlm (1.1.0-1.1) ...##################################################################################################.......................]
Setting up python3-libcloud (3.2.0-2) ...#############################################################################################################...................]
Setting up python3-netaddr (0.8.0-2) ...##################################################################################################################...............]
Setting up python3-winrm (0.3.0-2) ...########################################################################################################################...........]
Setting up ansible (2.10.7+merged+base+2.10.8+dfsg-1) ...#########################################################################################################.......]
Scanning processes...
Scanning linux images...

Running kernel seems to be up-to-date.

No services need to be restarted.

No containers need to be restarted.

No user sessions are running outdated binaries.

No VM guests are running outdated hypervisor (qemu) binaries on this host.
vagrant@mysql1:~$ ip -br addr
lo               UNKNOWN        127.0.0.1/8 ::1/128
eth0             UP             10.0.2.15/24 metric 100 fd17:625c:f037:2:a00:27ff:fe16:ddef/64 fe80::a00:27ff:fe16:ddef/64
eth1             UP             10.0.26.101/24 fe80::a00:27ff:feb5:a6b6/64
vagrant@mysql1:~$
```  
</details>  

+ Лог выполнения ansible-playbook  
<details> 

```  
vagrant@mysql1:~/ansible44/provision$ ansible-playbook playbooks/environment.yml

PLAY [all] ***************************************************************************************************************************

TASK [Gathering Facts] ***************************************************************************************************************
ok: [mysql1]
ok: [mysql2]

TASK [mysql : include_tasks] *********************************************************************************************************
included: /home/vagrant/ansible44/provision/playbooks/roles/mysql/tasks/check-settings.yml for mysql1, mysql2

TASK [mysql : Check if percona-server is installed] **********************************************************************************
ok: [mysql2]
ok: [mysql1]

TASK [mysql : Check for innodb_log_file_size setting (Ubuntu)] ***********************************************************************
ok: [mysql1]
ok: [mysql2]

TASK [mysql : Abort when innodb_log_file_size changes] *******************************************************************************
skipping: [mysql1]
skipping: [mysql2]

TASK [mysql : include_tasks] *********************************************************************************************************
skipping: [mysql1]
skipping: [mysql2]

TASK [mysql : include_tasks] *********************************************************************************************************
included: /home/vagrant/ansible44/provision/playbooks/roles/mysql/tasks/install.yml for mysql1, mysql2

TASK [mysql : Install gnupg] *********************************************************************************************************
changed: [mysql1]
changed: [mysql2]

TASK [mysql : Install percona-release package] ***************************************************************************************
changed: [mysql2]
changed: [mysql1]

TASK [mysql : Update apt cache] ******************************************************************************************************
ok: [mysql2]
ok: [mysql1]

TASK [mysql : Enable Percona repository (Percona version >= 8)] **********************************************************************
ok: [mysql2]
ok: [mysql1]

TASK [mysql : Install python-is-python3 (Ubuntu >= Focal/20.04)] *********************************************************************
changed: [mysql2]
changed: [mysql1]

TASK [mysql : debug] *****************************************************************************************************************
ok: [mysql2] => {
    "msg": "ansible_python_interpreter major version: 3"
}
ok: [mysql1] => {
    "msg": "ansible_python_interpreter major version: 3"
}

TASK [mysql : Install package dependencies for ansible MySQL modules (python 2)] *****************************************************
skipping: [mysql1]
skipping: [mysql2]

TASK [mysql : Install package dependencies for ansible MySQL modules (python 3)] *****************************************************
changed: [mysql1]
changed: [mysql2]

TASK [mysql : Install percona packages and dependencies on Ubuntu (Percona version < 8)] *********************************************
skipping: [mysql1]
skipping: [mysql2]

TASK [mysql : Install | configure debconf for version 8.0 (Use Legacy Authentication Method)] ****************************************
skipping: [mysql1]
skipping: [mysql2]

TASK [mysql : Install percona packages and dependencies on Ubuntu (Percona version >= 8)] ********************************************
changed: [mysql1]
changed: [mysql2]

TASK [mysql : Install mc, percona-toolkit and Percona Xtrabackup] ********************************************************************
changed: [mysql2]
changed: [mysql1]

TASK [mysql : Adjust permissions of datadir] *****************************************************************************************
changed: [mysql2]
changed: [mysql1]

TASK [mysql : include_tasks] *********************************************************************************************************
skipping: [mysql1]
skipping: [mysql2]

TASK [mysql : include_tasks] *********************************************************************************************************
included: /home/vagrant/ansible44/provision/playbooks/roles/mysql/tasks/configure.yml for mysql1, mysql2

TASK [mysql : Update the my.cnf] *****************************************************************************************************
changed: [mysql1]
changed: [mysql2]

TASK [mysql : Ensure that percona is running and enabled] ****************************************************************************
ok: [mysql2]
ok: [mysql1]

TASK [mysql : Restart mysql to apply changes done in my.cnf file] ********************************************************************
changed: [mysql2]
changed: [mysql1]

TASK [mysql : include_tasks] *********************************************************************************************************
skipping: [mysql2]
skipping: [mysql1]

TASK [mysql : include_tasks] *********************************************************************************************************
included: /home/vagrant/ansible44/provision/playbooks/roles/mysql/tasks/secure.yml for mysql1, mysql2

TASK [mysql : Check if /root/.my.cnf file exists if installing >= 5.7 on Red Hat (to determine if new install)] **********************
skipping: [mysql1]
skipping: [mysql2]

TASK [mysql : Parse temporary password from mysql log, getting last one] *************************************************************
skipping: [mysql1]
skipping: [mysql2]

TASK [mysql : Set root password (using temp password to log in)] *********************************************************************
skipping: [mysql1]
skipping: [mysql2]

TASK [mysql : Red Hat: Copy .my.cnf file into the root home folder after initial root password changed] ******************************
skipping: [mysql1]
skipping: [mysql2]

TASK [mysql : Set the root password] *************************************************************************************************
changed: [mysql1] => (item=mysql1)
changed: [mysql1] => (item=127.0.0.1)
changed: [mysql1] => (item=::1)
changed: [mysql1] => (item=localhost)
changed: [mysql2] => (item=mysql2)
changed: [mysql2] => (item=127.0.0.1)
changed: [mysql2] => (item=::1)
changed: [mysql2] => (item=localhost)

TASK [mysql : Copy .my.cnf file into the root home folder] ***************************************************************************
changed: [mysql1]
changed: [mysql2]

TASK [mysql : Ensure anonymous users are not in the database] ************************************************************************
ok: [mysql1] => (item=mysql1)
ok: [mysql2] => (item=mysql2)
ok: [mysql1] => (item=localhost)
ok: [mysql2] => (item=localhost)

TASK [mysql : Remove the test database] **********************************************************************************************
ok: [mysql2]
ok: [mysql1]

TASK [mysql : include_tasks] *********************************************************************************************************
included: /home/vagrant/ansible44/provision/playbooks/roles/mysql/tasks/databases.yml for mysql1, mysql2

TASK [mysql : Make sure the MySQL databases are present] *****************************************************************************

TASK [mysql : Load timezone database into MySQL] *************************************************************************************
skipping: [mysql1]
skipping: [mysql2]

TASK [mysql : include_tasks] *********************************************************************************************************
included: /home/vagrant/ansible44/provision/playbooks/roles/mysql/tasks/users.yml for mysql1, mysql2

TASK [mysql : Make sure the MySQL users are present] *********************************************************************************

RUNNING HANDLER [mysql : Restart percona] ********************************************************************************************
changed: [mysql2]
changed: [mysql1]

PLAY RECAP ***************************************************************************************************************************
mysql1                     : ok=27   changed=12   unreachable=0    failed=0    skipped=14   rescued=0    ignored=0
mysql2                     : ok=27   changed=12   unreachable=0    failed=0    skipped=14   rescued=0    ignored=0

vagrant@mysql1:~/ansible44/provision$
```  
</details>  

На сервере master: 
+ Настраиваем параметры /etc/myscql/my.cnf  
``` 
### User settings [mysqld] 2025-12-25 ###
server_id = 1
gtid_mode = ON
enforce_gtid_consistency = ON

log-bin = mysql-bin
binlog-format = ROW
```  
+ Добавляем базу bet - она включает таблицы events_on_demand и  v_same_event
``` 
mysql> CREATE DATABASE IF NOT EXISTS bet;
mysql> GRANT ALL PRIVILEGES ON bet.* TO 'root'@'localhost';
mysql> FLUSH PRIVILEGES;
mysql> SHOW TABLES;
+------------------+
| Tables_in_bet    |
+------------------+
| bookmaker        |
| competition      |
| events_on_demand |
| market           |
| odds             |
| outcome          |
| v_same_event     |
+------------------+
7 rows in set (0.00 sec)

mysql>
```

+ Выгружаем дамп мастер-базы, исключая таблицы events_on_demand и  v_same_event
```
root@mysql1:~# mysqldump --databases bet --triggers --routines --source-data=2 \
  --ignore-table=bet.events_on_demand --ignore-table=bet.v_same_event \
  --set-gtid-purged=ON \
  -u root -p > master.sql
Enter password:
Warning: A partial dump from a server that has GTIDs will by default include the GTIDs of all transactions, even those that changed suppressed parts of the database. If you don't want to restore GTIDs, pass --set-gtid-purged=OFF. To make a complete dump, pass --all-databases --triggers --routines --events.
root@mysql1:~# ls -l master.sql
-rw-r--r-- 1 root root 110920 Dec 25 12:21 master.sql
root@mysql1:~#

```  
На этом настройка master закончена. Выгружаем master.sql на slave (mysql2)  
Проверяем, что база есть и она без лишних таблиц:  
```  
mysql> SOURCE master.sql
...
Query OK, 0 rows affected (0.01 sec)

mysql> SHOW DATABASES LIKE 'bet';
+----------------+
| Database (bet) |
+----------------+
| bet            |
+----------------+
1 row in set (0.13 sec)

mysql>  USE bet;
Database changed
mysql> SHOW TABLES;
+---------------+
| Tables_in_bet |
+---------------+
| bookmaker     |
| competition   |
| market        |
| odds          |
| outcome       |
+---------------+
5 rows in set (0.01 sec)

# видим, что таблиц v_same_event и events_on_demand нет
```
+ подключаем и запускаем слейв 
```
mysql> CHANGE MASTER TO MASTER_HOST = "10.0.26.101", MASTER_PORT = 3306,
    -> MASTER_USER = "repl", MASTER_PASSWORD = "!OtusLinux2018", MASTER_AUTO_POSITION = 1;
Query OK, 0 rows affected, 8 warnings (0.17 sec)

mysql> START SLAVE;
Query OK, 0 rows affected, 1 warning (0.63 sec)

mysql>

```  
+ проверяем статус:  
```
mysql> SHOW SLAVE STATUS\G
*************************** 1. row ***************************
               Slave_IO_State: Waiting for source to send event
                  Master_Host: 10.0.26.101
                  Master_User: repl
                  Master_Port: 3306
                Connect_Retry: 60
              Master_Log_File: mysql-bin.000001
          Read_Master_Log_Pos: 612
               Relay_Log_File: mysql2-relay-bin.000003
                Relay_Log_Pos: 460
        Relay_Master_Log_File: mysql-bin.000001
             Slave_IO_Running: Yes
            Slave_SQL_Running: Yes
              Replicate_Do_DB:
          Replicate_Ignore_DB:
           Replicate_Do_Table:
       Replicate_Ignore_Table:
      Replicate_Wild_Do_Table:
  Replicate_Wild_Ignore_Table:
                   Last_Errno: 0
                   Last_Error:
                 Skip_Counter: 0
          Exec_Master_Log_Pos: 612
              Relay_Log_Space: 1342
              Until_Condition: None
               Until_Log_File:
                Until_Log_Pos: 0
           Master_SSL_Allowed: No
           Master_SSL_CA_File:
           Master_SSL_CA_Path:
              Master_SSL_Cert:
            Master_SSL_Cipher:
               Master_SSL_Key:
        Seconds_Behind_Master: 0
Master_SSL_Verify_Server_Cert: No
                Last_IO_Errno: 0
                Last_IO_Error:
               Last_SQL_Errno: 0
               Last_SQL_Error:
  Replicate_Ignore_Server_Ids:
             Master_Server_Id: 1
                  Master_UUID: 9dab2323-e174-11f0-87f2-08002716ddef
             Master_Info_File: mysql.slave_master_info
                    SQL_Delay: 0
          SQL_Remaining_Delay: NULL
      Slave_SQL_Running_State: Replica has read all relay log; waiting for more updates
           Master_Retry_Count: 86400
                  Master_Bind:
      Last_IO_Error_Timestamp:
     Last_SQL_Error_Timestamp:
               Master_SSL_Crl:
           Master_SSL_Crlpath:
           Retrieved_Gtid_Set: 9dab2323-e174-11f0-87f2-08002716ddef:1-2
            Executed_Gtid_Set: 9dab2323-e174-11f0-87f2-08002716ddef:1-2
                Auto_Position: 1
         Replicate_Rewrite_DB:
                 Channel_Name:
           Master_TLS_Version:
       Master_public_key_path:
        Get_master_public_key: 0
            Network_Namespace:
1 row in set, 1 warning (0.02 sec)

mysql>
```  

+ Проверим репликаøиĀ в действии. На мастере:  
```
mysql> INSERT INTO bookmaker (id,bookmaker_name) VALUES(1,'1xbet');
Query OK, 1 row affected (0.10 sec)

mysql> SELECT * FROM bookmaker;
+----+----------------+
| id | bookmaker_name |
+----+----------------+
|  1 | 1xbet          |
|  4 | betway         |
|  5 | bwin           |
|  6 | ladbrokes      |
|  3 | unibet         |
+----+----------------+
5 rows in set (0.00 sec)

mysql>

```
+ На слейве:  
```  
mysql> SHOW WARNINGS;
+---------+------+-------------------------------------------------------------------------------------------------------+
| Level   | Code | Message                                                                                               |
+---------+------+-------------------------------------------------------------------------------------------------------+
| Warning | 1287 | 'START SLAVE' is deprecated and will be removed in a future release. Please use START REPLICA instead |
+---------+------+-------------------------------------------------------------------------------------------------------+
1 row in set (0.02 sec)

mysql> SELECT * FROM bookmaker;
+----+----------------+
| id | bookmaker_name |
+----+----------------+
|  1 | 1xbet          |
|  4 | betway         |
|  5 | bwin           |
|  6 | ladbrokes      |
|  3 | unibet         |
+----+----------------+
5 rows in set (0.03 sec)

mysql>

```  
+ Ну и контрольный INSERT- добавляем ещё одного букмейкера, 7xbet  
Проверяем на реплике:
```  
mysql> SELECT id,bookmaker_name FROM bookmaker ;
+----+----------------+
| id | bookmaker_name |
+----+----------------+
|  1 | 1xbet          |
|  7 | 7xbet          |
|  4 | betway         |
|  5 | bwin           |
|  6 | ladbrokes      |
|  3 | unibet         |
+----+----------------+
6 rows in set (0.01 sec)
```
![Скриншот master - replica](pics/01_replica_screen.PNG)  

### ДЗ-44 выполнено

