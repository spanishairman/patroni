## High-availability PostgreSQL cluster using Patroni and NFS for WAL storage

Автоматизированная установка отказоустойчивого кластера баз данных _PostgreSQL_, управляемого _Patroni_ и хранящего журналы потоковой репликации на high-availability кластере сетевой файловогой системы (_NFS_).
В данном случае, для обеспечения высокой доступности _NFS_ используется классическая схема с DRBD, Corosync и Pacemaker.

Логическая схема стенда:

```
                               [ 1. Клиент PostgreSQL ]
                                          │
                                          ▼ (Единый IP: VIP, порт 5432)
                         ┌────────────────┴────────────────┐
                         │  Уровень балансировки (VRRP)    │
                         │                                 │
                ┌────────┴────────┐               ┌────────┴────────┐
                │ 2. HAProxy #1   │◄──Keepalived─►│ 3. HAProxy #2   │
                │  (MASTER VIP)   │   (Heartbeat) │  (BACKUP VIP)   │
                └────────┬────────┘               └────────┬────────┘
                         │                                 │
                         └────────────────┬────────────────┘
                                          │ (Проверка ролей через Patroni API: 8008)
                                          │ (Порт 5432 -> только текущий Primary)
                         ┌────────────────┴────────────────┐
                         │  Уровень СУБД (Patroni)         │
                         │                                 │
                ┌────────┴────────┐               ┌────────┴────────┐
                │ 4. PostgreSQL #1│═══Потоковая══►│ 5. PostgreSQL #2│
                │ (Primary :5432) │   репликация  │ (Standby :5432) │
                └────────┬────────┘               └────────┬────────┘
                         │                                 │
                         ├────────────────┬────────────────┤
                         │ (Консенсус)    │                │ (Архивация WAL / Бэкапы)
                         ▼                │                ▼
        ┌─────────────────────────────────┴────┐   ┌───────┴───────────┐
        │     Уровень DCS (Кворум: 2 из 3)     │   │  Уровень хранения │
        │                                      │   │  (Pacemaker /     │
        │ ┌──────────┐┌──────────┐┌──────────┐ │   │   DRBD + NFS)     │
        │ │ 6. etcd1 ││ 7. etcd2 ││ 8. etcd3 │ │   │                   │
        │ └──────────┘└──────────┘└──────────┘ │   │ ┌──────┐┌───────┐ │
        └──────────────────────────────────────┘   │ │9.NFS1││10.NFS2│ │
                                                   │ └───┬──┘└───┬───┘ │
                                                   │     └───┬───┘     │
                                                   │         ▼         │
                                                   │  ┌────────────┐   │
                                                   │  │11. QDevice │   │
                                                   │  │ (Арбитр)   │   │
                                                   │  └────────────┘   │
                                                   └───────────────────┘
  
```

Стенд, на котором будет развернут комплекс, представляет собой хост-машину, где в качестве гипервизора установлено ПО виртуализации _KVM_ и среда разработки - _Vagrant_.
Все узлы - это _QEMU_-образы виртуальных машин, которые разворачиваются с помощью средств автоматизации _Vagrant_ и _Ansible_.

### Установка и предварительная настройка виртуальных машин с помощью _Vagrant_

> [!NOTE]
> Создание _Vagrant_-образов виртуальных машин рассматривается в данной [статье](https://github.com/spanishairman/vagrant).

### Кластер NFS
Для хранения архивных сегментов _WAL_ и доступа к ним в случае аварийного восстановления нод _Postgresql_, используется отказоустойчивый кластер _NFS_. 
На клиентских машинах, в данном примере это серверы _Postgresql_, выполняется автоматическое монтирование экспортируемого ресурса _share_ в локальный каталог _/mnt/nfs/data_. 
Для этих целей используется пакет _autofs_. 

Примонтируемый таким образом сетевой ресурс указывается в настройках _Postgresql_ как каталог для копирования архивных копий _WAL_, а так же как источник
для их извлечения в процессе восстановления реплики.

Логическая схема кластера:
```
                                  +-----------------------+
           
                                  |      NFS Client       |
                                  |   (монтирует по VIP)  |
                                  +-----------+-----------+
                                              |
                                              | NFSv4 / TCP (2049)
                                              v
                                 [ VIP: 192.168.1.100 (Floating IP) ]
                                              |
                    +-------------------------+-------------------------+
          
                    | (активный трафик)             (резерв при отказе) |
                    v                                                   |
    +---------------------------------------+     +---------------------------------------+
    
    |           Узел 1: nfs1                |     |           Узел 2: nfs2                |
    |        (Статус: Active / Master)      |     |       (Статус: Passive / Standby)     |
    |---+-----------------------------------|     |---+-----------------------------------|
    | * NFS Server (запущен)                |     | * NFS Server (остановлен)             |
    | * ФС 1: /srv/nfs/share   (смонтир.)   |     | * ФС 1: /srv/nfs/share   (отмонтир.)  |
    | * ФС 2: /srv/nfs/nfsinfo (смонтир.)   |     | * ФС 2: /srv/nfs/nfsinfo (отмонтир.)  |
    | * Pacemaker (управляет ресурсами)     |     | * Pacemaker (ожидает)                 |
    | * Corosync (член кластера, 1 голос)   |     | * Corosync (член кластера, 1 голос)   |
    | * DRBD: Primary (чтение/запись)       |     | * DRBD: Secondary (только репликация) |
    |   ├─ /dev/drbd0 (данные share)        |     |   ├─ /dev/drbd0 (данные share)        |
    |   └─ /dev/drbd1 (метаданные nfsinfo)  |     |   └─ /dev/drbd1 (метаданные nfsinfo)  |
    |   [Локальные диски / разделы]         |     |   [Локальные диски / разделы]         |
    +---+---------------+-------------------+     +---+---------------+-------------------+
    
           |            |                                             |            |
           |                +======== Синхронизация DRBD =======+                  |
           |                      (Блочная репликация данных)                      |
           |                                                                       |
           +-------------------- Corosync Heartbeat / Totem -----------------------+
    
           |                     (Проверка состояния узлов)                        |
           |                                                                       |
           +---------------------------------+   +---------------------------------+
                                             |   |
                                  Corosync QNetd (TCP 5403)
                               (Арбитраж для кворума, 1 голос)
    
                                             |   |
                                             v   v
                                   +-----------------------+
   
                                   |    Сервер: qdevice    |
                                   |   (Внешний арбитр)    |
                                   |-----------------------|
                                   | * corosync-qnetd      |
                                   |   (без Pacemaker/DRBD)|
                                   +-----------------------+


```

Имена хостов и IP-адреса виртуальных машин, используемых в данном примере:

| Имя хоста | Ip-address   |  Ip-Address (management) |
|-----------|--------------|--------------------------|
| nfs1      | 192.168.1.1  |   192.168.121.11         |
| nfs2      | 192.168.1.2  |   192.168.121.12         |
| qdevice   | 192.168.1.3  |   192.168.121.13         |
| psql1     | 192.168.1.4  |   192.168.121.14         |
| psql2     | 192.168.1.5  |   192.168.121.15         |
| etcd1     | 192.168.1.6  |   192.168.121.16         |
| etcd2     | 192.168.1.7  |   192.168.121.17         |
| etcd3     | 192.168.1.8  |   192.168.121.18         |
| haproxy1  | 192.168.1.9  |   192.168.121.19         |
| haproxy2  | 192.168.1.10 |   192.168.121.20         |

Последовательность шагов для настройки NFS кластера:
  - :white_check_mark: создание томов _LVM_, которые будут выступать в роли устройств _DRBD_:
    - :heavy_check_mark: создание физического тома __/dev/sda__;
    - :heavy_check_mark: создание группы томов _nfs_;
    - :heavy_check_mark: создание томов _share_ и _state_ - первый для экспорта общей папки, второй - для хранения служебной информации;
  - :white_check_mark: копирование закрытых ключей _ssh_ на управляемые машины _nfs1_ и _nfs2_ для обеспечения работы _Fencing_ через __KVM/libvirt__;
  - :white_check_mark: установка программного обеспечения;
  - :white_check_mark: задание пароля служебной учетной записи _hacluster_;
  - :white_check_mark: настройка _DRBD_:
    - :heavy_check_mark: создание конфигурации _DRBD_;
    - :heavy_check_mark: создание _DRBD metadata_;
    - :heavy_check_mark: синхронизация узлов;
    - :heavy_check_mark: создание файловой системы;
    - :heavy_check_mark: монтирование фс и установка разрешений;
  - :white_check_mark: настройка _Corosync_ и _Pacemaker_;
    - :heavy_check_mark: авторизация узлов;
    - :heavy_check_mark: создание кластера;
    - :heavy_check_mark: авторизация и добавление __QDevice__ в кластер;
  - :white_check_mark: настройка _Stonith_ для предотвращения _Split brain_;
  - :white_check_mark: создание ресурсов _Pacemaker_;
  - :white_check_mark: Тестирование отказоустойчивости.

#### Тесты
##### Тест Stonith

На _nfs1_:
```
pcs stonith fence nfs2
```
  - [x] _Pacemaker_ отправляет команду на KVM-хост для выключения ноды _nfs2_

На _nfs2_:
```
pcs stonith fence nfs1
```
  - [x] _Pacemaker_ отправляет команду на KVM-хост для выключения ноды _nfs1_

##### Тест. Нормальная работа

На _nfs1_ - `pcs status`:
<details>
<summary>Клик, чтобы показать код :arrow_down_small:</summary>

```
nfs1:~# pcs status 
Cluster name: nfs-ha
Status of pacemakerd: 'Pacemaker is running' (last updated 2026-12-04 23:10:28 +03:00)
Cluster Summary:
  * Stack: corosync
  * Current DC: nfs2 (version 2.1.5-a3f44794f94) - partition with quorum
  * Last updated: Fri Dec  4 23:10:29 2026
  * Last change:  Fri Dec  4 23:01:48 2026 by root via cibadmin on nfs1
  * 2 nodes configured
  * 9 resource instances configured

Node List:
  * Online: [ nfs1 nfs2 ]

Full List of Resources:
  * fence-nfs1  (stonith:fence_virsh):   Started nfs1
  * fence-nfs2  (stonith:fence_virsh):   Started nfs1
  * Clone Set: drbd_nfs-clone [drbd_nfs] (promotable):
    * Promoted: [ nfs1 ]
    * Unpromoted: [ nfs2 ]
  * Resource Group: nfs_group:
    * nfs_share_fs      (ocf:heartbeat:Filesystem):      Started nfs1
    * nfs_state_fs      (ocf:heartbeat:Filesystem):      Started nfs1
    * nfs_server        (ocf:heartbeat:nfsserver):       Started nfs1
    * nfs_export        (ocf:heartbeat:exportfs):        Started nfs1
    * nfs_vip   (ocf:heartbeat:IPaddr2):         Started nfs1

Failed Resource Actions:
  * fence-nfs1 60s-interval monitor on nfs1 returned 'not running' ('fence-nfs1' not active) at Fri Dec  4 23:01:24 2026

Daemon Status:
  corosync: active/enabled
  pacemaker: active/enabled
  pcsd: active/enabled

```
</details>

На _nfs1_ - `drbdadm status`:
<details>
<summary>Клик, чтобы показать код :arrow_down_small:</summary>

```
nfs1:~# drbdadm status
nfsdata role:Primary
  volume:0 disk:UpToDate
  volume:1 disk:UpToDate
  peer role:Secondary
    volume:0 replication:Established peer-disk:UpToDate
    volume:1 replication:Established peer-disk:UpToDate
```
</details>

##### Тест. Graceful Failover
На _nfs1_ - `pcs node standby nfs1`:
<details>
<summary>Клик, чтобы показать код :arrow_down_small:</summary>

```
nfs1:~# pcs node standby nfs1
nfs1:~# pcs status 
Cluster name: nfs-ha
Status of pacemakerd: 'Pacemaker is running' (last updated 2026-12-04 23:19:14 +03:00)
Cluster Summary:
  * Stack: corosync
  * Current DC: nfs2 (version 2.1.5-a3f44794f94) - partition with quorum
  * Last updated: Fri Dec  4 23:19:15 2026
  * Last change:  Fri Dec  4 23:19:09 2026 by root via cibadmin on nfs2
  * 2 nodes configured
  * 9 resource instances configured

Node List:
  * Node nfs1: standby
  * Online: [ nfs2 ]

Full List of Resources:
  * fence-nfs1  (stonith:fence_virsh):   Started nfs2
  * fence-nfs2  (stonith:fence_virsh):   Stopped
  * Clone Set: drbd_nfs-clone [drbd_nfs] (promotable):
    * Promoted: [ nfs2 ]
    * Stopped: [ nfs1 ]
  * Resource Group: nfs_group:
    * nfs_share_fs      (ocf:heartbeat:Filesystem):      Started nfs2
    * nfs_state_fs      (ocf:heartbeat:Filesystem):      Started nfs2
    * nfs_server        (ocf:heartbeat:nfsserver):       Started nfs2
    * nfs_export        (ocf:heartbeat:exportfs):        Started nfs2
    * nfs_vip   (ocf:heartbeat:IPaddr2):         Started nfs2

Failed Resource Actions:
  * fence-nfs1 60s-interval monitor on nfs1 returned 'not running' ('fence-nfs1' not active) at Fri Dec  4 23:01:24 2026

Daemon Status:
  corosync: active/enabled
  pacemaker: active/enabled
  pcsd: active/enabled
```
</details>

##### Тест. Восстановление _nfs1_
На _nfs1_ - `pcs node unstandby nfs1`:
<details>
<summary>Клик, чтобы показать код :arrow_down_small:</summary>

```
root@nfs1:~# pcs node unstandby nfs1
root@nfs1:~# pcs status 
Cluster name: nfs-ha
Status of pacemakerd: 'Pacemaker is running' (last updated 2026-12-04 23:22:54 +03:00)
Cluster Summary:
  * Stack: corosync
  * Current DC: nfs2 (version 2.1.5-a3f44794f94) - partition with quorum
  * Last updated: Fri Dec  4 23:22:54 2026
  * Last change:  Fri Dec  4 23:22:47 2026 by root via cibadmin on nfs2
  * 2 nodes configured
  * 9 resource instances configured

Node List:
  * Online: [ nfs1 nfs2 ]

Full List of Resources:
  * fence-nfs1  (stonith:fence_virsh):   Started nfs2
  * fence-nfs2  (stonith:fence_virsh):   Started nfs1
  * Clone Set: drbd_nfs-clone [drbd_nfs] (promotable):
    * Promoted: [ nfs2 ]
    * Unpromoted: [ nfs1 ]
  * Resource Group: nfs_group:
    * nfs_share_fs      (ocf:heartbeat:Filesystem):      Started nfs2
    * nfs_state_fs      (ocf:heartbeat:Filesystem):      Started nfs2
    * nfs_server        (ocf:heartbeat:nfsserver):       Started nfs2
    * nfs_export        (ocf:heartbeat:exportfs):        Started nfs2
    * nfs_vip   (ocf:heartbeat:IPaddr2):         Started nfs2

Failed Resource Actions:
  * fence-nfs1 60s-interval monitor on nfs1 returned 'not running' ('fence-nfs1' not active) at Fri Dec  4 23:01:24 2026

Daemon Status:
  corosync: active/enabled
  pacemaker: active/enabled
  pcsd: active/enabled

```
</details>

##### Тест. Аварийное выключение _nfs2_
На хосте виртуализации - `virsh -c qemu:///system destroy vagrant_nfs2`:
<details>
<summary>Клик, чтобы показать код :arrow_down_small:</summary>

```
thinkbook14g6irl:~/vagrant/ansible.patroni$ virsh -c qemu:///system destroy vagrant_nfs2
Domain 'vagrant_nfs2' destroyed

nfs1:~# pcs status --full
Cluster name: nfs-ha
Status of pacemakerd: 'Pacemaker is running' (last updated 2026-12-04 23:28:10 +03:00)
Cluster Summary:
  * Stack: corosync
  * Current DC: nfs1 (1) (version 2.1.5-a3f44794f94) - partition with quorum
  * Last updated: Fri Dec  4 23:28:11 2026
  * Last change:  Fri Dec  4 23:22:47 2026 by root via cibadmin on nfs2
  * 2 nodes configured
  * 9 resource instances configured

Node List:
  * Node nfs1 (1): online, feature set 3.16.1
  * Node nfs2 (2): UNCLEAN (offline)

Full List of Resources:
  * fence-nfs1  (stonith:fence_virsh):   Started nfs2 (UNCLEAN)
  * fence-nfs2  (stonith:fence_virsh):   Started nfs1
  * Clone Set: drbd_nfs-clone [drbd_nfs] (promotable):
    * drbd_nfs  (ocf:linbit:drbd):       Unpromoted nfs1
    * drbd_nfs  (ocf:linbit:drbd):       Promoted nfs2 (UNCLEAN)
  * Resource Group: nfs_group:
    * nfs_share_fs      (ocf:heartbeat:Filesystem):      Started nfs2 (UNCLEAN)
    * nfs_state_fs      (ocf:heartbeat:Filesystem):      Started nfs2 (UNCLEAN)
    * nfs_server        (ocf:heartbeat:nfsserver):       Started nfs2 (UNCLEAN)
    * nfs_export        (ocf:heartbeat:exportfs):        Started nfs2 (UNCLEAN)
    * nfs_vip   (ocf:heartbeat:IPaddr2):         Started nfs2 (UNCLEAN)

Node Attributes:
  * Node: nfs1 (1):
    * master-drbd_nfs                   : 10000     

Migration Summary:
  * Node: nfs1 (1):
    * fence-nfs1: migration-threshold=1000000 fail-count=1 last-failure='Fri Dec  4 23:01:24 2026'

Failed Resource Actions:
  * fence-nfs1_monitor_60000 on nfs1 'not running' (7): call=11, status='complete', exitreason=''fence-nfs1' not active', last-rc-change='Fri Dec  4 23:01:24 2026', queued=0ms, exec=0ms

Tickets:

PCSD Status:
  nfs1: Online
  nfs2: Online

Daemon Status:
  corosync: active/enabled
  pacemaker: active/enabled
  pcsd: active/enabled

```
</details>

Через некоторое время:
<details>
<summary>Клик, чтобы показать код :arrow_down_small:</summary>

```
nfs1:~# pcs status --full
Cluster name: nfs-ha
Status of pacemakerd: 'Pacemaker is running' (last updated 2026-12-04 23:29:56 +03:00)
Cluster Summary:
  * Stack: corosync
  * Current DC: nfs1 (1) (version 2.1.5-a3f44794f94) - partition with quorum
  * Last updated: Fri Dec  4 23:29:56 2026
  * Last change:  Fri Dec  4 23:28:43 2026 by root via cibadmin on nfs1
  * 2 nodes configured
  * 9 resource instances configured

Node List:
  * Node nfs1 (1): online, feature set 3.16.1
  * Node nfs2 (2): online, feature set 3.16.1

Full List of Resources:
  * fence-nfs1  (stonith:fence_virsh):   Started nfs1
  * fence-nfs2  (stonith:fence_virsh):   Started nfs1
  * Clone Set: drbd_nfs-clone [drbd_nfs] (promotable):
    * drbd_nfs  (ocf:linbit:drbd):       Promoted nfs1
    * drbd_nfs  (ocf:linbit:drbd):       Unpromoted nfs2
  * Resource Group: nfs_group:
    * nfs_share_fs      (ocf:heartbeat:Filesystem):      Started nfs1
    * nfs_state_fs      (ocf:heartbeat:Filesystem):      Started nfs1
    * nfs_server        (ocf:heartbeat:nfsserver):       Started nfs1
    * nfs_export        (ocf:heartbeat:exportfs):        Started nfs1
    * nfs_vip   (ocf:heartbeat:IPaddr2):         Started nfs1

Node Attributes:
  * Node: nfs1 (1):
    * master-drbd_nfs                   : 10000     
  * Node: nfs2 (2):
    * master-drbd_nfs                   : 10000     

Migration Summary:
  * Node: nfs1 (1):
    * fence-nfs1: migration-threshold=1000000 fail-count=1 last-failure='Fri Dec  4 23:01:24 2026'

Failed Resource Actions:
  * fence-nfs1_monitor_60000 on nfs1 'not running' (7): call=11, status='complete', exitreason=''fence-nfs1' not active', last-rc-change='Fri Dec  4 23:01:24 2026', queued=0ms, exec=0ms

Fencing History:
  * reboot of nfs2 successful: delegate=nfs1, client=pacemaker-controld.8195, origin=nfs1, completed='2026-12-04 23:28:15 +03:00'

Tickets:

PCSD Status:
  nfs1: Online
  nfs2: Online

Daemon Status:
  corosync: active/enabled
  pacemaker: active/enabled
  pcsd: active/enabled
```
</details>

