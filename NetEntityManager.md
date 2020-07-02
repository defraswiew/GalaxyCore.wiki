### NetEntityManager

- менеджер работы с сетевыми сущностями в рамках текущего инстанса

***

### Свойства
`List<NetEntity> list` - список всех [NetEntity](https://github.com/defraswiew/GalaxyCore/wiki/NetEntity) в текущем инстансе  (read only)

`int Count` - количество  [NetEntity](https://github.com/defraswiew/GalaxyCore/wiki/NetEntity) в текущем инстансе(read only)
 
***

### Методы
[NetEntity](https://github.com/defraswiew/GalaxyCore/wiki/NetEntity) `GetById(int id)` - получить сущность по netId
* int id- netID сетевой сущности

`NetEntity[] GetNearby(GalaxyVector3 pos, float distance)` - Получить сущности по дистанции от указанной точки (эксперементальный функционал построенный на базе октодрева) 
* GalaxyVector3 pos - точка от которой идет поиск
* GalaxyVector3 distance - максимальная дистанция поиска

`void RemoveNetEntity(int netId)` - удаление сетевой сущности по netId
* int netId - уникальный идентификатор сущности

`void RemoveNetEntity(NetEntity entity)` - удаление сетевой сущности по ссылке
* NetEntity entity - ссылка на сущность которую следует удалить

`NetEntity GetById(int netId)` - получить ссылку на сетевую сущность по netId
* int netId - уникальный идентификатор сущности
***
Страница редактировалась при актуальной версии ядра 0.6.5
