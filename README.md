# kafka_app_6

Краткое описание выполненных шагов
1. сервис Compute Cloud из списка (Дашборд каталога → Все сервисы → Compute Cloud), раздел Виртуальные машины - Создание виртуальной машины 
параметры

Идентификатор
fhmlfpa0j87a2qm1164j
Имя
compute-vm-2-2-18-ssd-1776019138990

Внутренний FQDN
compute-vm-2-2-18-ssd-1776019138990.ru-central1.internal
Зона доступности 
ru-central1-a
Доступ
Доступ по OS Login Выключен

Ресурсы
Платформа 
standard-v4a
Гарантированная доля vCPU 
100%
​vCPU
2
RAM
2 ГБ
Объём дискового пространства
18 ГБ

Ubuntu 24.04 LTS

Сеть
Сетевой интерфейс
Внутренний IPv4-адрес
10.128.0.11
Публичный IPv4-адрес
111.88.242.104
Тип публичного IPv4-адреса 
Динамический
Подсеть 
default-ru-central1-a
Группа безопасности
default-sg-enpbt821767g4a01lpqm
Резервное копирование
Выключено

2. Создание кластера Кафка 
Выберать сервис Managed Service for Kafka и нажмите Создать кластер
параметры

Имя
kafka696
Идентификатор
c9qhfb4abf7u6cup9j7f

Окружение
PRODUCTION
Версия
3.9.1
Реестр схем данных
Да
Kafka Rest API
Нет
Kafka UI 
Перейти
Доступность
Alive
Все хосты работают нормально, все запущенные операции были успешно выполнены.

Кластер отказоустойчив 
Да
Обслуживание

Ресурсы
KAFKA

Класс хоста
s3-c2-m8 (2 vCPU, 100% vCPU rate, 8 ГБ RAM)
Хранилище
66 ГБ network-hdd 
Автоматическое увеличение размера хранилища
До 72 ГБ 

KRAFT

Класс хоста
s3-c2-m8 (2 vCPU, 100% vCPU rate, 8 ГБ RAM)
Хранилище
10 ГБ network-ssd 
Сеть
Облачная сеть
default
Публичный доступ
Да
Группы безопасности
default-sg-enpbt821767g4a01lpqm

Сеть
Брокеры 3

3 подключение к ВМ ssh -i C:/Users/Tochka3344/kafka_study/yandex katyachel@111.88.242.104

4 создание schema-registry (тестово, так как в параметрах кластера задана уже шима регистри на кластере) по инструкции https://yandex.cloud/ru/docs/tutorials/dataplatform/confluent-schema-registry#configure-vm

(venv) katyachel@compute-vm-2-2-18-ssd-1776019138990:~$ curl -v http://localhost:8081/subjects
* Host localhost:8081 was resolved.
* IPv6: ::1
* IPv4: 127.0.0.1
*   Trying [::1]:8081...
* Connected to localhost (::1) port 8081
> GET /subjects HTTP/1.1
> Host: localhost:8081
> User-Agent: curl/8.5.0
> Accept: */*
>
< HTTP/1.1 200 OK
< Date: Sun, 12 Apr 2026 21:09:26 GMT
< Content-Type: application/vnd.schemaregistry.v1+json
< Vary: Accept-Encoding, User-Agent
< Content-Length: 2
<

5. создание consumer,producer (скрипт в файлах)

6. Отправка и чтение сообщений
source venv/bin/activate

(venv) katyachel@compute-vm-2-2-18-ssd-1776019138990:~$ python3 producer.py
/home/katyachel/producer.py:49: DeprecationWarning: AvroProducer has been deprecated. Use AvroSerializer instead.
  avroProducer = AvroProducer(
Message delivered to messages [0]

(venv) katyachel@compute-vm-2-2-18-ssd-1776019138990:~$ python3 consumer.py
/home/katyachel/consumer.py:4: DeprecationWarning: AvroConsumer has been deprecated. Use AvroDeserializer instead.
  c = AvroConsumer(
Waiting for messages...
Received message: {'name': 'Value'}

7. 
Инфа о кластере 
(venv) katyachel@compute-vm-2-2-18-ssd-1776019138990:~$ kcat -b rc1a-7ls79nv0iic140dc.mdb.yandexcloud.net:9091 \
>   -X security.protocol=SASL_SSL \
>   -X sasl.mechanisms=SCRAM-SHA-512 \
>   -X sasl.username=katyachel \
>   -X sasl.password=YandexKatya \
>   -X ssl.ca.location=/usr/local/share/ca-certificates/Yandex/YandexInternalRootCA.crt \
>   -L -t messages
Metadata for messages (from broker 2: sasl_ssl://rc1a-7ls79nv0iic140dc.mdb.yandexcloud.net:9091/2):
 9 brokers:
  broker 1 at rc1a-u2hpfc0hemf5427p.mdb.yandexcloud.net:9091
  broker 2 at rc1a-7ls79nv0iic140dc.mdb.yandexcloud.net:9091
  broker 3 at rc1a-niln2om41toblilf.mdb.yandexcloud.net:9091 (controller)
  broker 4 at rc1b-tc22rr0jm0jqrq2s.mdb.yandexcloud.net:9091
  broker 5 at rc1b-hgk7seaanbqtl1pi.mdb.yandexcloud.net:9091
  broker 6 at rc1b-klocpluet0g5pt8b.mdb.yandexcloud.net:9091
  broker 7 at rc1d-oiiiksmakopb18fm.mdb.yandexcloud.net:9091
  broker 8 at rc1d-mt7e79dcd438vnud.mdb.yandexcloud.net:9091
  broker 9 at rc1d-b6f9hapm9p707e2b.mdb.yandexcloud.net:9091
 1 topics:
  topic "messages" with 3 partitions:
    partition 0, leader 5, replicas: 5,7,3, isrs: 3,5,7
    partition 1, leader 8, replicas: 8,1,6, isrs: 1,6,8
    partition 2, leader 2, replicas: 2,4,9, isrs: 2,4,9
	
8. Инфа о схеме messages-value
katyachel@compute-vm-2-2-18-ssd-1776019138990:~$ curl -u katyachel:YandexKatya https://rc1a-7ls79nv0iic140dc.mdb.yandexcloud.net:443/subjects/messages-value/versions
[1]

katyachel@compute-vm-2-2-18-ssd-1776019138990:~$ curl -u katyachel:YandexKatya https://rc1a-7ls79nv0iic140dc.mdb.yandexcloud.net:443/subjects/messages-key/versions
[1]
