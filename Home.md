Welcome to the X-wave wiki!

Потом когда-нибудь я распишу установку, самому бы не забыть

### история команд .ash_history

opkg install xray_25.8.3_mips32le.ipk 

mv /opt/etc/xwave/example.json /opt/etc/xwave/settings.json

далее Ошибка Политику Xwave нужно создать 

### обновить geosite geoip базу  database=>data

/opt/etc/init.d/S98xray refresh

### запустить крон по обновлению 

/opt/etc/init.d/S98xray cron add

### я добавил lockFile там храниться номер PID, нужно для другого проекта поэтому в случае некорректного завершения программы из-за некорректного конфига xray,  запускать 

/opt/etc/init.d/S98xray restart

### если уверен в своих силах можно, 

/opt/etc/init.d/S98xray fast_restart

команда перезапустить только xray, и не нужно удалять создавать маршрутизацию
