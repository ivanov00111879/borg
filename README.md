```
Тема: Резервное копирование 

Задание:
Что нужно сделать?

Настроить стенд Vagrant с двумя виртуальными машинами: backup_server и client.
Настроить удаленный бекап каталога /etc c сервера client при помощи borgbackup. Резервные копии должны соответствовать следующим критериям:

-директория для резервных копий /var/backup. Это должна быть отдельная точка монтирования. В данном случае для демонстрации размер не принципиален, достаточно будет и 2GB;
-репозиторий дле резервных копий должен быть зашифрован ключом или паролем - на ваше усмотрение;
-имя бекапа должно содержать информацию о времени снятия бекапа;
-глубина бекапа должна быть год, хранить можно по последней копии на конец месяца, кроме последних трех.
Последние три месяца должны содержать копии на каждый день. Т.е. должна быть правильно настроена политика удаления старых бэкапов;
-резервная копия снимается каждые 5 минут. Такой частый запуск в целях демонстрации;
-написан скрипт для снятия резервных копий. Скрипт запускается из соответствующей Cron джобы, либо systemd timer-а - на ваше усмотрение;
-настроено логирование процесса бекапа. Для упрощения можно весь вывод перенаправлять в logger с соответствующим тегом. Если настроите не в syslog, то обязательна ротация логов.

Решение:
Клонируем репозиторий: 
git clone https://github.com/ivanov00111879/borg

В систему импортирован box ubuntu-26:
ubuntu@HOST:~/borg$ vagrant box list
ubuntu-26   (virtualbox, 0, (amd64))

Запускаем стенд:
cd borg/
vagrant up
ansible-playbook -i inventory.ini playbook.yml

2. Оставляем стенд на 30 минут. За это время borg-backup.timer сработает 6 раз (при старте + каждые 5 минут).
3. Подключаемся к клиенту и проверяем список бэкапов и логи:
vagrant ssh client
vagrant@client:~$ sudo -i
root@client:~# export BORG_PASSPHRASE="OtusStrongPassword2026"

Проверка списка созданных архивов
root@client:~# borg list borg@192.168.11.160:/var/backup/client
etc-2026-12-05_18:50:16              Sat, 2026-12-05 18:50:21 [6e1ed39b17fbfa253bcda5923b644d6fc684cc60082467b35f3c1f6d300eb8a9]

Просмотр логов процесса резервного копирования
grep borg-backup /var/log/syslog
log_borg.log

Инструкция по аварийному восстановлению /etc:

Остановите таймер и сервис бэкапа на клиенте, чтобы во время восстановления не запустилось снятие пустого или битого каталога:
systemctl stop borg-backup.timer
systemctl stop borg-backup.service

Имитируйте аварию (переименуйте каталог /etc или удалите его содержимое; безопаснее переименовать, чтобы не потерять базовые системные утилиты и DNS до конца сессии):
mv /etc /etc.broken
mkdir /etc

Примечание: после перемещения /etc утилита ssh может перестать находить конфигурацию или хосты, поэтому для подключения к серверу бэкапов при восстановлении явно указывайте ключ и параметры).

Задайте переменные окружения и посмотрите имя последнего актуального архива:
export BORG_PASSPHRASE="OtusStrongPassword2026"
export BORG_RSH="ssh -i /root/.ssh/id_rsa -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null"

root@client:~# /usr/bin/borg list borg@192.168.11.160:/var/backup/client
Remote: Warning: Permanently added '192.168.11.160' (ED25519) to the list of known hosts.
etc-2026-12-05_18:04:31              Sat, 2026-12-05 18:04:36 [ed9cf43566b43d169c9d4a950444eef93330de029e74ce0fd26ae797d3fceba3]
etc-2026-12-05_18:55:16              Sat, 2026-12-05 18:55:21 [ddd41cdb0c085da30c2293a8c3f3c8b5af2aa7f291bdbcf8c7505ab2cf83d992]

Восстановите каталог /etc из последнего бэкапа. Утилита borg extract распаковывает файлы в текущую директорию с сохранением относительных путей (внутри архива путь хранится без начального слэша как etc/...), поэтому переходим в корень /:

root@client:~# cd /
root@client:/# /usr/bin/borg extract --list borg@192.168.11.160:/var/backup/client::etc-2026-12-05_18:55:16

Проверка
ls -la /etc/passwd /etc/fstab /etc/systemd/system/borg-backup*

root@client:/# ls -la /etc/passwd /etc/fstab /etc/systemd/system/borg-backup*
-rw-r--r-- 1 root root  927 Dec  5 17:40 /etc/fstab
-rw-r--r-- 1 root root 1832 Jun  1  2026 /etc/passwd
-rw-r--r-- 1 root root  159 Dec  5 17:53 /etc/systemd/system/borg-backup.service
-rw-r--r-- 1 root root  155 Dec  5 17:54 /etc/systemd/system/borg-backup.timer
```
