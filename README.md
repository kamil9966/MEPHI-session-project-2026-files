# 

Номер: M265240. РЕД ОС 8.

1. DHCP, имя хоста mephi-2026.domain.local. Ping 8.8.8.8 работает.
2. Пакеты обновлены. Установлены nginx и libcap-ng-utils. Tcpdump скачан в /tmp через dnf download и установлен через rpm.
3. Второй диск: один раздел ext4, метка MEPHI\_WEB. Монтируется в /mephi-web через fstab по метке.
4. Nginx включён в автозагрузку и отдаёт страницу из /mephi-web.
5. User1/user2/user3 имеют UID 5501/5502/5503 и группу developers. Группа curators имеет GID 4444. ACL дают разработчикам запись, кураторам чтение, остальным доступ запрещён. Настроены ACL по умолчанию.
6. У кураторов оболочка /sbin/nologin. Максимальный срок пароля 90 дней, минимальная длина 12 символов.
7. У tcpdump убран set-UID и установлены cap\_net\_admin,cap\_net\_raw=ep. Запуск от user1 проверен.
8. SELinux работает в Enforcing. Для /mephi-web задан постоянный контекст httpd\_sys\_content\_t.

После перезапуска проверены автомонтирование, nginx, capabilities и SELinux. Страница возвращает Hello from Student: M265240.



