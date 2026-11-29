# MEPHI-session-project-2026-files|


Номер: M265240. РЕД ОС 8.
DHCP, имя хоста mephi-2026.domain.local. Ping 8.8.8.8 работает.
Пакеты обновлены. Установлены nginx и libcap-ng-utils. Tcpdump скачан в /tmp через dnf download и установлен через rpm.
Второй диск: один раздел ext4, метка MEPHI_WEB. Монтируется в /mephi-web через fstab по метке.
Nginx включён в автозагрузку и отдаёт страницу из /mephi-web.
User1/user2/user3 имеют UID 5501/5502/5503 и группу developers. Группа curators имеет GID 4444. ACL дают разработчикам запись, кураторам чтение, остальным доступ запрещён. Настроены ACL по умолчанию.
У кураторов оболочка /sbin/nologin. Максимальный срок пароля 90 дней, минимальная длина 12 символов.
У tcpdump убран set-UID и установлены cap_net_admin,cap_net_raw=ep. Запуск от user1 проверен.
SELinux работает в Enforcing. Для /mephi-web задан постоянный контекст httpd_sys_content_t.
После перезапуска проверены автомонтирование, nginx, capabilities и SELinux. Страница возвращает Hello from Student: M265240.
