### Описание взаимодействия с сервером по протоколу STOMP

##### Application
Приложение для работы с БД; хранит в себе структуру БД и ее ERModel, управляет всей работой с БД: создание [пула соединений](#aconnectionpool) с БД, создание пользовательской [сессии](https://github.com/gsbelarus/gdmn-back/wiki/%D0%A1%D0%B5%D1%81%D1%81%D0%B8%D0%B8), выполнение команд. Приложение подключается к БД при подключении к нему пользователя. После закрытия последней [сессии](https://github.com/gsbelarus/gdmn-back/wiki/%D0%A1%D0%B5%D1%81%D1%81%D0%B8%D0%B8), приложение отключается от БД.

##### MainApplication
Основное приложение, наследуется от [Application](#application); хранит в себе список всех [пользовательских приложений](#gdmnapplication) и данные для авторизации пользователей. При подключении к этому приложению становятся доступны дополнительные команды.

##### GDMNApplication
Пользовательское приложение, наследуется от [Application](#application);

##### AConnectionPool
Пул соединений с БД; управляет созданием/уничтожением соединений и их кэшированием.

#### Пример

1. Клиент подключается к [приложению](#application)  
`>>> CONNECT`  
Определяем пользователя (по данным из [MainApplication](#mainapplication)), находим приложение. 
Если оно не подключено к БД, то подключаем. Если клиент хочет восстановить [сессию](https://github.com/gsbelarus/gdmn-back/wiki/%D0%A1%D0%B5%D1%81%D1%81%D0%B8%D0%B8), 
то восстанавливаем, иначе для приложения создаем новую.

2. Клиент подписывается на уведомления  
(Опционально) `>>> SUBSCRIBE` `/task` - получение результатов [задач](https://github.com/gsbelarus/gdmn-back/wiki/%D0%97%D0%B0%D0%B4%D0%B0%D1%87%D0%B8)   
(Опционально) `>>> SUBSCRIBE` `/task/status` - изменение состояний [задач](https://github.com/gsbelarus/gdmn-back/wiki/%D0%97%D0%B0%D0%B4%D0%B0%D1%87%D0%B8)  
(Опционально) `>>> SUBSCRIBE` `/task/progress` - изменение прогресса [задач](https://github.com/gsbelarus/gdmn-back/wiki/%D0%97%D0%B0%D0%B4%D0%B0%D1%87%D0%B8)

3. Сервер уведомляет клиента о существующих [задачах](https://github.com/gsbelarus/gdmn-back/wiki/%D0%97%D0%B0%D0%B4%D0%B0%D1%87%D0%B8) (одна задача - одно сообщение)  
`<<< MESSAGE` `/task` (желательно наличие подтверждающего сообщения `>>> ACK`)  
`<<< MESSAGE` `/task/status`  
`<<< MESSAGE` `/task/progress`  
Если при создании или восстановлении [сессии](https://github.com/gsbelarus/gdmn-back/wiki/%D0%A1%D0%B5%D1%81%D1%81%D0%B8%D0%B8) в ней есть [задачи](https://github.com/gsbelarus/gdmn-back/wiki/%D0%97%D0%B0%D0%B4%D0%B0%D1%87%D0%B8) (ее собственные или полученные из других [сессий](https://github.com/gsbelarus/gdmn-back/wiki/%D0%A1%D0%B5%D1%81%D1%81%D0%B8%D0%B8)), то отправляем их результаты, статусы и прогресс.

4. Клиент создает [задачу](https://github.com/gsbelarus/gdmn-back/wiki/%D0%97%D0%B0%D0%B4%D0%B0%D1%87%D0%B8)  
`>>> SEND` `/task`  
[Задача](https://github.com/gsbelarus/gdmn-back/wiki/%D0%97%D0%B0%D0%B4%D0%B0%D1%87%D0%B8) помещается в очередь для текущей [сессии](https://github.com/gsbelarus/gdmn-back/wiki/%D0%A1%D0%B5%D1%81%D1%81%D0%B8%D0%B8) и выполняется. Исходя из уровня задачи, для уведомления других клиентов о ходе ее выполнения, она также может попасть в другие [сессии](https://github.com/gsbelarus/gdmn-back/wiki/%D0%A1%D0%B5%D1%81%D1%81%D0%B8%D0%B8).

5. Сервер уведомляет клиента о ходе выполнения [задачи](https://github.com/gsbelarus/gdmn-back/wiki/%D0%97%D0%B0%D0%B4%D0%B0%D1%87%D0%B8)  
`<<< MESSAGE` `/task` (желательно наличие подтверждающего сообщения `>>> ACK`)  
`<<< MESSAGE` `/task/status`  
`<<< MESSAGE` `/task/progress`

6. Клиент отписывается от уведомлений  
(Опционально) `>>> UNSUBSCRIBE` `/task`  
(Опционально) `>>> UNSUBSCRIBE` `/task/status`  
(Опционально) `>>> UNSUBSCRIBE` `/task/progress`

7. Клиент отключается от [приложения](#application)  
`>>> DISCONNECT`
Закрываем [сессию](https://github.com/gsbelarus/gdmn-back/wiki/%D0%A1%D0%B5%D1%81%D1%81%D0%B8%D0%B8) без возможности восстановления

Для подтверждения доставки и обработки сообщений на каждое серверное сообщение `<<< MESSAGE`
клиент отправляет `>>> ACK`. Пока сервер не получит подтверждение, сообщение считается не доставленным и 
будет повторно отправлено при восстановлении сессии.
