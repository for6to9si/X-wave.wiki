Welcome to the X-wave wiki!
Потом когда-нибудь я распишу установку, самому бы не забыть
история команд .ash_history
opkg install xray_25.8.3_mips32le.ipk 

mv /opt/etc/xwave/example.json /opt/etc/xwave/settings.json

/opt/etc/init.d/S98xray refresh обновить geosite geoip базу  database=>data

/opt/etc/init.d/S98xray cron add запустить крон по обновлению 

я добавил lockFile там храниться номер PID, нужно для другого проекта
