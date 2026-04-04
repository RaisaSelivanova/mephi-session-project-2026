# MEPHI Session Project 2026
Студент: Селиванова Р.А.
Бухгалтерский шифр: 371278

## Описание проекта
Администрирование рабочей станции под управлением ОС GNU/Linux (использован дистрибутив РедОС).

История команд представлена в приложенном файле project_history.txt

## Выполненные задачи

### 1. Управление сетью 
- Статический IP: 192.168.1.100/24
- Шлюз: 192.168.1.1
- DNS: 8.8.8.8
- Имя хоста: mephi-2026.domain.local

Файлы, подтверждающие выполнение задания: network_check.txt

### 2. Управление ПО 
- Установлены: nginx, tcpdump, libcap-ng-utils
- Установка RPM-пакета tcpdump через `rpm -ivh`

Файлы, подтверждающие выполнение задания: tcpdump-4.99.5-1.red80.x86_64.rpm

### 3. Файловые системы и сервисы
- Создан раздел /dev/sdb1 с меткой MEPHI_DATA
- Монтирование в /data/mephi-web (автоматическое через /etc/fstab)
- nginx запущен и настроен на автозапуск

Файлы, подтверждающие выполнение задания: blkid_output.txt, lsblk_output.txt, fstab.txt, nginx_recent_logs.txt

### 4. Управление доступом
- Созданы: группа mephi-devs, пользователь mephi-admin
- Права 2775 на /data/mephi-web (setgid)
- SELinux: Enforcing, контекст httpd_sys_content_t
- Capabilities для tcpdump: cap_net_raw,cap_net_admin+ep

Файлы, подтверждающие выполнение задания: users_groups.txt, permissions.txt, selinux_status.txt, file_contexts.txt, tcpdump_capabilities.txt

### 5. Аутентификация и тестирование
- Root заблокирован через PAM (pam_listfile.so)
- Web-страница: Hello from Student: 371278
- Проверка: curl http://192.168.1.100

Файлы, подтверждающие выполнение задания: mephi-nginx-screenshot.png, index.html, curl_output.txt
