# lesson_8
Загрузка системы.

# Домашнее задание
Работа с загрузчиком.

# Исполнитель
Павел Смирнов

# Цель
научиться попадать в систему без пароля;
устанавливать систему с LVM и переименовывать в VG;

# Среда выполнения
  VM VirtualBox 7.0.10, OS Ubuntu 24.04.03, srv1, 192.168.0.111, фс на LVM

# Команды и описание действий

root@srv1:/etc/default# nano /etc/default/grub

-- используем редактор чтобы отключить параметр GRUB_TIMEOUT_STYLE=hidden и задать GRUB_TIMEOUT

root@srv1:/etc/default# grep -i GRUB_TIMEOUT /etc/default/grub

-- смотрим что получилось

root@srv1:/etc/default# update-grub

-- обновим конфигурацию grub (фактически пересобирается /boot/grub/grub.cfg)

root@srv1:/etc/default# reboot

-- перезагрузка

<img width="511" height="393" alt="image" src="https://github.com/user-attachments/assets/fca0fd0e-2668-4ea8-b09f-b221149545ea" />

-- теперь наблюдаем меню grub, для того чтобы попасть в систему без пароля изменим параметры текущей загрузки, жмем "e" и проваливаемся в редактор, где в конец строки начинающейся на linux добавим init=/bin/bash и нажмем Ctrl+X для загрузки с нашими изменениями

<img width="511" height="444" alt="image" src="https://github.com/user-attachments/assets/bcf0e744-7a44-4f6b-9967-d356e2a74f83" />

-- для того, чтобы можно было что-то сделать (например сменить пароль) перемонтируем рутовую фс в rw

<img width="511" height="414" alt="image" src="https://github.com/user-attachments/assets/8ccea434-19b5-4d14-9f0a-75544012d284" />

-- успешно сменил пароль для root
-- теперь рассмотрим дополнительные опции загрузки

<img width="511" height="389" alt="image" src="https://github.com/user-attachments/assets/74c4653d-14de-4458-a708-af0464b12b9a" />

-- выбираем свое ядро и recovery mode и попадаем в меню с инструментарием

<img width="511" height="391" alt="image" src="https://github.com/user-attachments/assets/418712ab-3329-46e5-a038-4a2ccd7c7863" />
<img width="511" height="334" alt="image" src="https://github.com/user-attachments/assets/49b3a014-951e-49e8-a716-7e35c6287a19" />

-- далее выбираем Network для монтирования фс в rw и затем root, попадаем в консоль с root, единственно придется вводит пароль если он установлен.

<img width="514" height="337" alt="image" src="https://github.com/user-attachments/assets/24758242-7245-4f1b-a1a3-c7372038de8d" />
<img width="513" height="341" alt="image" src="https://github.com/user-attachments/assets/1b961631-3f3f-4288-9da3-0a76c5326287" />
<img width="511" height="345" alt="image" src="https://github.com/user-attachments/assets/fd00ce0c-5c6e-4cad-adae-501576db4141" />
<img width="513" height="336" alt="image" src="https://github.com/user-attachments/assets/87d417fe-4886-4d1d-804a-b840d7365ade" />

-- теперь переименуем группу LVM и внесем изменения в grub.cfg

root@srv1:~# vgs

-- смотрим группы LVM и фс, рутовая расположена на ubuntu-vg

root@srv1:~# vgrename ubuntu-vg ubuntu-otus

-- переименовываем нашу группу, в момент выполнения команды все терминалы отвалились, но далее пере подключение было выполнено успешно.

<img width="522" height="526" alt="image" src="https://github.com/user-attachments/assets/ba44eaa0-a3d8-41be-a54b-f069cba8880d" />


root@srv1:~# cp /boot/grub/grub.cfg /root

-- на всякий случай копируем grub.cfg

root@srv1:~# grep "ubuntu--vg" /boot/grub/grub.cfg
        linux   /vmlinuz-6.8.0-136-generic root=/dev/mapper/ubuntu--vg-ubuntu--lv ro
                linux   /vmlinuz-6.8.0-136-generic root=/dev/mapper/ubuntu--vg-ubuntu--lv ro
                linux   /vmlinuz-6.8.0-136-generic root=/dev/mapper/ubuntu--vg-ubuntu--lv ro recovery nomodeset dis_ucode_ldr
                linux   /vmlinuz-6.8.0-134-generic root=/dev/mapper/ubuntu--vg-ubuntu--lv ro
                linux   /vmlinuz-6.8.0-134-generic root=/dev/mapper/ubuntu--vg-ubuntu--lv ro recovery nomodeset dis_ucode_ldr

-- смотрим нужные нам записи в grub.cfg

root@srv1:~# sed -i 's/ubuntu--vg/ubuntu--otus/g' /boot/grub/grub.cfg

-- в файле grub.cfg заменяем все вхождения ubuntu--vg на ubuntu--otus

root@srv1:~# grep "ubuntu--otus" /boot/grub/grub.cfg

<img width="517" height="523" alt="image" src="https://github.com/user-attachments/assets/3122ea6d-ed83-41ab-88f6-d55a07de303f" />

-- контролируем результат замены и перезагружаемся.
-- перезагрузка была выполнена успешно и после подключения еще раз смотрим LVM группы

usr1@srv1:~$ sudo vgs

-- все теперь работает с группой ubuntu-otus

<img width="440" height="589" alt="image" src="https://github.com/user-attachments/assets/5287a48e-b89d-44ad-a23f-84e8aac9d6ce" />


# Протокол выполнения

# ------- включение меню grub -------
root@srv1:/etc/default# nano /etc/default/grub

root@srv1:/etc/default# grep -i GRUB_TIMEOUT /etc/default/grub

#GRUB_TIMEOUT_STYLE=hidden

GRUB_TIMEOUT=20

root@srv1:/etc/default# update-grub

Sourcing file `/etc/default/grub'

Generating grub configuration file ...

Found linux image: /boot/vmlinuz-6.8.0-136-generic

Found initrd image: /boot/initrd.img-6.8.0-136-generic

Found linux image: /boot/vmlinuz-6.8.0-134-generic

Found initrd image: /boot/initrd.img-6.8.0-134-generic

Warning: os-prober will not be executed to detect other bootable partitions.

Systems on them will not be added to the GRUB boot configuration.

Check GRUB_DISABLE_OS_PROBER documentation entry.

Adding boot menu entry for UEFI Firmware Settings ...

done

root@srv1:/etc/default# reboot

# ----- часть задания попадания в систему без пароля в приложенных скринах экрана стр1-12

# ------- переименование группы LVM с последующей корректировкой в конфигурации загрузчика -------

usr1@srv1:~$ sudo -i

root@srv1:~# df -h

Filesystem                         Size  Used Avail Use% Mounted on

tmpfs                              392M  1.3M  391M   1% /run

/dev/mapper/ubuntu--vg-ubuntu--lv  7.8G  6.7G  713M  91% /

tmpfs                              2.0G     0  2.0G   0% /dev/shm

tmpfs                              5.0M     0  5.0M   0% /run/lock

/dev/mapper/ubuntu--vg-home--lv    2.0G   76M  1.8G   5% /home

/dev/mapper/vg_var-lv_var          1.1G  589M  390M  61% /var

/dev/sda2                          2.0G  200M  1.6G  11% /boot

otus                               347M  128K  347M   1% /otus

otus/hometask2                     349M  2.0M  347M   1% /otus/hometask2

test_pool3                         832M   11M  821M   2% /test_pool3

test_pool4                         832M   40M  793M   5% /test_pool4

otus/test                          350M  2.9M  347M   1% /otus/test

test_pool1                         832M   22M  811M   3% /test_pool1

test_pool2                         832M   18M  815M   3% /test_pool2

tmpfs                              392M   12K  392M   1% /run/user/1000

root@srv1:~# vgs

  VG        #PV #LV #SN Attr   VSize   VFree
  
  ubuntu-vg   1   2   0 wz--n- <28.00g <18.00g
  
  vg_var      2   1   0 wz--n-   3.99g  <1.84g

root@srv1:~# lvs

  LV        VG        Attr       LSize Pool Origin Data%  Meta%  Move Log Cpy%Sy                                                    nc Convert
  
  home-lv   ubuntu-vg -wi-ao---- 2.00g                                                                                              
  
  ubuntu-lv ubuntu-vg -wi-ao---- 8.00g                                                                                              
  
  lv_var    vg_var    rwi-aor--- 1.07g                                    100.00                                                    

root@srv1:~# grep ubuntu--vg /etc/fstab

root@srv1:~# grep "ubuntu--vg" /etc/fstab

root@srv1:~# mount | grep ubuntu--vg

/dev/mapper/ubuntu--vg-ubuntu--lv on / type ext4 (rw,relatime)

/dev/mapper/ubuntu--vg-home--lv on /home type ext4 (rw,relatime)

root@srv1:~#

root@srv1:~#

root@srv1:~# vgrename ubuntu-vg ubuntu-otus

login as: usr1

usr1@192.168.0.111's password:

Welcome to Ubuntu 24.04.3 LTS (GNU/Linux 6.8.0-136-generic x86_64)



 * Documentation:  https://help.ubuntu.com
  * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/pro

 System information as of Tue Jul 28 08:13:30 PM UTC 2026

  System load:    0.1              Processes:               356
  Usage of /home: 3.9% of 1.90GB   Users logged in:         1
  Memory usage:   8%               IPv4 address for enp0s3: 192.168.0.111
  Swap usage:     0%

  => / is using 85.7% of 7.78GB


Expanded Security Maintenance for Applications is not enabled.

54 updates can be applied immediately.
1 of these updates is a standard security update.
To see these additional updates run: apt list --upgradable

Enable ESM Apps to receive additional future security updates.
See https://ubuntu.com/esm or run: sudo pro status


Last login: Tue Jul 28 20:13:31 2026 from 192.168.0.106

usr1@srv1:~$ sudo -i

[sudo] password for usr1:

root@srv1:~#

root@srv1:~# ls -l /boot/grub/grub.cfg

-rw------- 1 root root 9277 Jul 28 19:14 /boot/grub/grub.cfg

root@srv1:~# cp /boot/grub/grub.cfg /root

root@srv1:~# ls -l /root

total 17468

-rw-r--r-- 1 root root 7275140 Dec  6  2023 archive.tar.gz

-rw------- 1 root root    9277 Jul 28 20:15 grub.cfg

-rw-r--r-- 1 root root 5432736 Dec  6  2023 otus_task2.file

-rw-r--r-- 1 root root     126 Jul 28 19:10 sed-file

-rw-r--r-- 1 root root     121 Jul 28 19:08 sed-file.2

drwxr-xr-x 3 root root    4096 Jul 25 21:30 wget

-rw-r--r-- 1 root root   68600 Jul 20 20:04 wget_1.21.4-1ubuntu4.4.debian.tar.xz

-rw-r--r-- 1 root root    2288 Jul 20 20:04 wget_1.21.4-1ubuntu4.4.dsc

-rw-r--r-- 1 root root 5059591 Oct 27  2023 wget_1.21.4.orig.tar.gz

-rw-r--r-- 1 root root     854 Oct 27  2023 wget_1.21.4.orig.tar.gz.asc

-rw-r--r-- 1 root root     942 Jul 18 20:00 wget-log

drwxr-xr-x 2 root root    4096 May 15  2020 zpoolexport

root@srv1:~# grep "ubuntu--vg" /boot/grub/grub.cfg

        linux   /vmlinuz-6.8.0-136-generic root=/dev/mapper/ubuntu--vg-ubuntu--lv ro
        
                linux   /vmlinuz-6.8.0-136-generic root=/dev/mapper/ubuntu--vg-ubuntu--lv ro
                
                linux   /vmlinuz-6.8.0-136-generic root=/dev/mapper/ubuntu--vg-ubuntu--lv ro recovery nomodeset dis_ucode_ldr
                
                linux   /vmlinuz-6.8.0-134-generic root=/dev/mapper/ubuntu--vg-ubuntu--lv ro
                
                linux   /vmlinuz-6.8.0-134-generic root=/dev/mapper/ubuntu--vg-ubuntu--lv ro recovery nomodeset dis_ucode_ldr

root@srv1:~# sed -i 's/ubuntu--vg/ubuntu--otus/g' /boot/grub/grub.cfg

root@srv1:~# grep "ubuntu--otus" /boot/grub/grub.cfg

        linux   /vmlinuz-6.8.0-136-generic root=/dev/mapper/ubuntu--otus-ubuntu--lv ro
        
                linux   /vmlinuz-6.8.0-136-generic root=/dev/mapper/ubuntu--otus-ubuntu--lv ro
                
                linux   /vmlinuz-6.8.0-136-generic root=/dev/mapper/ubuntu--otus-ubuntu--lv ro recovery nomodeset dis_ucode_ldr
                
                linux   /vmlinuz-6.8.0-134-generic root=/dev/mapper/ubuntu--otus-ubuntu--lv ro
                
                linux   /vmlinuz-6.8.0-134-generic root=/dev/mapper/ubuntu--otus-ubuntu--lv ro recovery nomodeset dis_ucode_ldr

root@srv1:~# reboot

Broadcast message from root@srv1 on pts/3 (Tue 2026-07-28 20:23:42 UTC):

The system will reboot now!

root@srv1:~#

login as: usr1

usr1@192.168.0.111's password:

Welcome to Ubuntu 24.04.3 LTS (GNU/Linux 6.8.0-136-generic x86_64)

 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/pro

 System information as of Tue Jul 28 08:13:30 PM UTC 2026

  System load:    0.1              Processes:               356
  Usage of /home: 3.9% of 1.90GB   Users logged in:         1
  Memory usage:   8%               IPv4 address for enp0s3: 192.168.0.111
  Swap usage:     0%

  => / is using 85.7% of 7.78GB


Expanded Security Maintenance for Applications is not enabled.

54 updates can be applied immediately.
1 of these updates is a standard security update.
To see these additional updates run: apt list --upgradable

Enable ESM Apps to receive additional future security updates.
See https://ubuntu.com/esm or run: sudo pro status


Last login: Tue Jul 28 20:13:50 2026 from 192.168.0.106

usr1@srv1:~$ df -h

Filesystem                           Size  Used Avail Use% Mounted on

tmpfs                                392M  1.3M  391M   1% /run

/dev/mapper/ubuntu--otus-ubuntu--lv  7.8G  6.7G  713M  91% /

tmpfs                                2.0G     0  2.0G   0% /dev/shm

tmpfs                                5.0M     0  5.0M   0% /run/lock

/dev/mapper/vg_var-lv_var            1.1G  591M  387M  61% /var

/dev/mapper/ubuntu--otus-home--lv    2.0G   76M  1.8G   5% /home

/dev/sda2                            2.0G  200M  1.6G  11% /boot

otus                                 347M  128K  347M   1% /otus

otus/test                            350M  2.9M  347M   1% /otus/test

test_pool4                           832M   40M  793M   5% /test_pool4

test_pool3                           832M   11M  821M   2% /test_pool3

otus/hometask2                       349M  2.0M  347M   1% /otus/hometask2

test_pool1                           832M   22M  811M   3% /test_pool1

test_pool2                           832M   18M  815M   3% /test_pool2

tmpfs                                392M   12K  392M   1% /run/user/1000

usr1@srv1:~$ vgs

  WARNING: Running as a non-root user. Functionality may be unavailable.
  
  /run/lock/lvm/P_global:aux: open failed: Permission denied

usr1@srv1:~$ sudo vgs

[sudo] password for usr1:

  VG          #PV #LV #SN Attr   VSize   VFree
  
  ubuntu-otus   1   2   0 wz--n- <28.00g <18.00g
  
  vg_var        2   1   0 wz--n-   3.99g  <1.84g

usr1@srv1:~$





