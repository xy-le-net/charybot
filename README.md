# charybot
[русское описание](#russian)

charybot is an aggregator of **horizontal charity** implemented as a bot for the Telegram messenger.

**horizontal charity** (that is, the direct transfer of items from one private individual to another without formal institutions) underlies the concept, which goes back to the idea of the «free market» (frimarket),— a territory of free exchange where things find new owners without a monetary equivalent.

the goal of the project is to expand the capabilities of such venues by linking posts to geographic coordinates: by sending the bot a photograph of an item and a location, the user makes the information available to people within a given radius, which simplifies the search for needed things and reduces logistics costs.

architecturally, the application is written in Go using the telebot library for interacting with the Telegram Bot API and the PostgreSQL DBMS for data storage. configuration parameters (bot token, database connection credentials, message texts) are moved into external files, which allows the system to be adapted without recompilation; in particular, the file msg.json contains Russian-language response templates, and charybot.go contains the command-processing logic, including geolocation and search-radius management (by default, a radius of thirty kilometers is set).

**privacy**: by default, users have no direct contact and see only photographs and the distance to the object. upon a request, the author receives a contact request from the bot, and only then can respond directly to the requesting user.

the available **commands** are few: /start initiates the dialogue, /list displays nearby posts, /my and /all display one’s own and all records respectively, /geo and /geoset serve to configure coordinates, /georad sets the radius, and /info and /donate contain information about the project and donation details.

the project, which is a credit assignment upon completion of a GoLang course in 2022, was developed **entirely by hand**, without the use of neural-network tools, which in current circumstances can be considered a rarity rather than the rule. the source code is available in a public repository, and the author invites interested parties to collaborate. further steps will apparently be connected with designing the missing functions and defining practical use scenarios, which at present remain at the stage of consideration.

---

<a id="russian">ШэриБот</a> представляет собой агрегатор горизонтальной благотворительности, реализованный в виде бота для мессенджера Telegram.

**горизонтальная благотворительность** (сиречь непосредственная передача предметов от одного частного лица другому минуя формальные институции) положена в основу замысла, восходящего к идее фримаркета,— территории свободного обмена, где вещи обретают новых хозяев без денежного эквивалента.

целью проекта является расширение возможностей подобных площадок за счёт привязки публикаций к географическим координатам: отправив боту фотографию предмета и местоположение, пользователь делает информацию доступной для людей, находящихся в заданном радиусе, что упрощает поиск нужных вещей и снижает издержки на логистику.

архитектурно приложение исполнено на языке Go с использованием библиотеки telebot для взаимодействия с Telegram Bot API и СУБД PostgreSQL для хранения данных. конфигурационные параметры (токен бота, реквизиты подключения к базе данных, тексты сообщений) вынесены во внешние файлы, что позволяет адаптировать систему без перекомпиляции; в частности, файл msg.json содержит шаблоны ответов на русском языке, а charybot.go,— логику обработки команд, включая управление геопозицией и радиусом поиска (по умолчанию установлен радиус в тридцать километров).

**приватность**: по умолчанию пользователи не имеют прямой связи, видя только фотографии и расстояние до объекта. по обращению автор получает запрос на контакт от бота, и уже тогда может ответить непосредтвенно запросившему пользователю.

доступные **команды** немногочисленны: /start инициирует диалог, /list выводит публикации поблизости, /my и /all отображают соответственно собственные и все записи, /geo и /geoset служат для настройки координат, /georad задаёт радиус, а /info и /donate содержат сведения о проекте и реквизиты для поддержки.

проект, являющийся зачётной работой по завершении курса GoLang в 2022 году, разработан **полностью вручную**, без применения нейросетевых инструментов, что в нынешних обстоятельствах можно считать скорее редкостью, нежели правилом. исходный код доступен в публичном репозитории, и автор приглашает к сотрудничеству заинтересованных. дальнейшие шаги, по всей видимости, будут связаны с проектированием недостающих функций и определением сценариев практического применения, которые на текущий момент остаются в стадии осмысления.
