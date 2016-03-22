Здесь размещены исходники промежуточного сервера email.dcoin.club, который отвечает за отправку email с помощью сервиса **sendpulse**.

### Регистрация на sendpulse

1. Зарегистрируйтесь на https://sendpulse.com/ru/. В процессе регистрации необходимо будет подтвердить email и номер телефона. Рекомендуется указывать сразу тот email, который вы хотите ставить в поле From.
2. Необходимо зайти в настройки аккаунта https://login.sendpulse.com/settings/ отметить там пункт **Активировать REST API**. Значения полей **ID** и **Secret** необходимо запомнить. Они будут фигурировать у нас как *api_id* и *api_secret*.
![](https://raw.githubusercontent.com/wiki/democratic-coin/dcoin-go/images/settings.png)

3. sendpulse позволяет отправлять email только с верифицированных адресов. Поэтому если вы хотите использовать email в поле From отличный от email аккаунта, то зайдите на закладку **SMTP** - нажмите **Настройки SMTP** - **Трекинг** и добавьте туда нужный email.
![](https://raw.githubusercontent.com/wiki/democratic-coin/dcoin-go/images/smtp.png)

### Настройки сервера

Перед запуском сервера необходимо указать его настройки в файле settings.json, который должен быть расположен в той же директории. Вот пример такого файла настроек

``` json
{
	"port": 8200,
	"path": "/go",
	"api_id": "XXXXXXXXXXXXXXXX", 
	"api_secret": "XXXXXXXXXXXXXXXXX",
	"from_name": "Democratic Coin",
	"from_email": "info@dcoin.club"
}
```

**port** - укажите порт по которому следует обращаться к серверу. В данном случае, запросы следует отправлять по адресу *email.dcoin.club:8200*.

**path** - путь, где установлен сервер pool.dcoin.club. Там должна находиться база данных litedb.db и config.ini.

**api_id** - укажите тот ID, который был получен у sendpulse.

**api_secret** - укажите значение Secret, которое было получено у sendpulse.

**from_name** - имя которое будет подставляться у писем в поле From.

**from_email** - email который будет указываться у писем в поле From. Email должен быть в доверенных email адресах у sendpulse.

### Команды сервера

Общение с сервером осуществляется с помощью команд с параметрами в JSON формате. Список команд и реализация функции отправки команды *SendEmail* находятся в файле */packages/tils/email.go*. Каждая команда подписывается отправителем и проверяется сервером с помощью его публичного ключа. Команды ECMD_NEW и ECMD_TEST должны дополнительно отправлять публичный ключ, так новый пользователь может еще отсутствовать в соответствующей ноде. 

Все обращения к серверу и их результаты записываются в лог файл *email.log*. Кроме этого сервер имеет свою базу данных. В таблицу **log** в БД записываются все успешные отправления email. Если сервис *sendpulse* не смог отправить письмо, то данный email адрес сохраняется в таблице **stoplist** и дальнейшие попытки отправить на него письма будут игнорироваться.

Вот список доступных команд
* **ECMD_NEW** - вызывается при указании пользователем email для уведомлений. Отправляет тестовое сообщение.
* **ECMD_TEST** - отправляет тестовое сообщение
* **ECMD_ADMINMSG** - отправляет сообщение от администратора
* **ECMD_CASHREQ** - уведомление incoming_cash_requests
* **ECMD_CHANGESTAT** -   // Уведомление change_in_status
	ECMD_DCCAME      // Уведомление dc_came_from
	ECMD_DCSENT      // Уведомление dc_sent
	ECMD_UPDPRIMARY  // Уведомление update_primary_key
	ECMD_UPDEMAIL  // Уведомление update_email
	ECMD_UPDSMS    // Уведомление update_sms_request
	ECMD_VOTERES   // Уведомление voting_results
	ECMD_VOTETIME  // Уведомление voting_time
	ECMD_NEWVER    // Уведомление new_version
	ECMD_NODETIME  // Уведомление node_time
