Настройка NFS
=========

> [!TIP]
> Самостоятельный запуск _nfs-kernel-server_ должен быть отключён, так как за запуск и остановку службы отвечает _Pacemaker_. Выполнено в роли _nfs.apt_.

> [!NOTE]
> Проверка OCF-агентов: \
> `pcs resource describe ocf:heartbeat:Filesystem` \
> `pcs resource describe ocf:heartbeat:nfsserver` \
> `pcs resource describe ocf:heartbeat:exportfs` \
> `pcs resource describe ocf:heartbeat:IPaddr2`

Данная роль выполняет следующие действия:
  - [x] создаёт ресурс _Filesystem_;
  - [x] создаёт ресурс _NFS Server_;
  - [x] создаёт ресурс _NFS Export_;
  - [x] создаёт ресурс _Virtual IP_;
  - [x] объединяет созданные ресурсы в группу

> [!IMPORTANT]
> Важен порядок добавления ресурсов в группу! При этом, порядок их создания не имеет значения.

При этом порядок запуска будет следующим:
1. DRBD Primary :arrow_lower_left:
2. Filesystem :arrow_lower_left:
3. NFS Server :arrow_lower_left:
4. NFS Export :arrow_lower_left:
5. Virtual IP :arrows_counterclockwise:

При остановке роли - порядок будет обратным.

Следующими шагами выполняются действия:
  - [x] создается _Colocation_ (constraint colocation add) - это заставляет все _NFS_-ресурсы находиться на ноде с _DRBD_ в роли _Promoted_;
  - [x] настраивается _Order_ (constraint order) - здесь _DRBD_ должен стать _Primary_ прежде чем _Pacemaker_ запустит _NFS_;
  - [x] настраивается предпочтительный узел (constraint location) - в качестве _Leader_ предпочитается _nfs1_;
  - [x] настраивается _stickiness_ (resource defaults update) - вес ресурса;
  - [x] запуск ресурсов (maintenance-mode=false).


Dependencies
------------

_nfs.pcs-maintenance-on_

