Здесь размещены исходники промежуточного сервера email.dcoin.club, который отвечает за отправку email с помощью сервиса sendpulse.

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