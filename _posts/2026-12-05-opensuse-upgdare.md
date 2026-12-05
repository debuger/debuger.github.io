---
title: 'Обновление opensuse до leap 16.1'
tags: 
    - 'opensuse'
    - 'SELinux'
categories:
    - 'linux'
sources:
    - 'https://habr.com/ru/companies/otus/articles/460387/'
    - 'https://en.opensuse.org/Portal:SELinux/Setup'
    - 'https://zenn.dev/nexryai/articles/afb828d7dda6b7?locale=en'
---
### Subject
В процессе обновления возникла проблемма, `zypper` не смог установить пакеты из-за ограниченного доступа. Решилось все с помощью добавления в `/etc/default/grub` строки с отключением selinux
```
selinux=0
```

После перезагрузки все пакеты установились. Далее необходимо произвести базовую настройку согласно (инструкции)[https://en.opensuse.org/Portal:SELinux/Setup] :

* изменить содержимое файла `/etc/selinux/config` 
```
SELINUX=permissive
SELINUXTYPE=targeted
```

* принудительно проиндексировать файлы при перезагрузки, путем создания пустого файла
```
# touch /.autorelabel
```

* изменить параметры загрузчика в `/etc/default/grub`
```
security=selinux selinux=1
```

* обновить загрузчик
```
# update-bootloader
```

* пересобрать initrd
```
# dracut --regenerate-all --force
```

* перезагрузиться - возможно будт долго из-за индексации файлов для selinux

### SELinux

Предварительно необходимо установить пакет для работы docker
```
zypper in -f container-selinux
```

Для коррекстной работы системы и docker необходимо будет так же можифицировать строки запуска (или же docker-compose.yaml).
Изначально необходимо разрешить монтирование директорий к подам
```
setsebool -P container_manage_cgroup on
```

Если что то идет не так - можно посмотреть в журнале записи при помощи `journalctl -f`. Возможно необходимо будет создать полиси для запуска контейнера:
```
docker inspect <container_name> | udica -j - <container_name>_policy
semodule -i <container_name>_policy.cil /usr/share/udica/templates/{base_container.cil,net_container.cil}
```

Если ошибки будут и дальше насыпать в лог и некорректно работать контейнер - необходимо обновить полиси
```
ausearch -m avc -ts recent | audit2allow --cil > <container_name>_append.cil
semodule -i <container_name>_policy.cil container_name>_append.cil /usr/share/udica/templates/{base_container.cil,net_container.cil}
```
