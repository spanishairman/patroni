Настройка Stonith в Pacemaker
=========

Подключаем ранее установленный _fence\_virsh_ к Pacemaker.

> [!TIP]
> Просмотр параметров агента _fence\_virsh_: `pcs stonith describe fence\_virsh`

В данной роли выполняем следующие действия:
  - [x] На нодах _nfs1_, _nfs2_ создаются ресурсы для их выключения (stonith create);
  - [x] Запрещаем выполнять _fencing VM_ с самой _VM_ (constraint location);
  - [x] Включаем защиту от _split brain_ и устанавливаем таймаут (property set);

> [!TIP]
> Проверка созданной конфигурации: `pcs property config`
