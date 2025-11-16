Welcome to the isup-bridge wiki!
<html>
<head>

</head>
<body>


<p class="p2"><span class="s3"><h1><span class="s1">🟦<span class="Apple-converted-space"> </span></span></h1><h1><span class="s1">README.md — ISUP/ISAPI BRIDGE for Hikvision + 1C (Full Production Integration)</span></h1></span></p>
<p class="p3"><span class="s1"></span><br></p>
<p class="p2"><span class="s3"><h1><span class="s1">ISUP/ISAPI Bridge</span></h1></span></p>
<p class="p3"><span class="s1"></span><br></p>
<p class="p2"><span class="s3"><h3><span class="s1">Полная интеграция Hikvision Access Control → 1С:УРВ</span></h3></span></p>
<p class="p3"><span class="s1"></span><br></p>
<p class="p1"><span class="s2">Поддерживает ISUP v5, ISAPI EventNotificationAlert, лицевые терминалы, турникеты, карты, QR-коды.</span></p>
<p class="p2"><span class="s3"><hr></span></p>
<p class="p2"><span class="s3"><h2><span class="s1">📌 Описание проекта</span></h2></span></p>
<p class="p3"><span class="s1"></span><br></p>
<p class="p1"><span class="s2">ISUP/ISAPI Bridge</span><span class="s1"> — это высоконадежный серверный модуль, который принимает данные с оборудования контроля доступа Hikvision (турникеты, терминалы распознавания лица, карточные считыватели), нормализует их и передает в </span><span class="s2">1С (Учет рабочего времени / ERP / УРВ / ЗУП)</span><span class="s1">.</span></p>
<p class="p3"><span class="s1"></span><br></p>
<p class="p1"><span class="s1">Проект поддерживает два протокола:</span></p>
<p class="p3"><span class="s1"></span><br></p>
<p class="p2"><span class="s3"><h3><span class="s1">🔵 ISUP v5 (бинарный протокол турникетов)</span></h3></span></p>
<p class="p2"><span class="s3"><ul><li>
<p class="p1"><span class="s1">Прямое TCP-подключение</span></p>
</li><li>
<p class="p1"><span class="s1">Парсинг бинарных пакетов</span></p>
</li><li>
<p class="p1"><span class="s1">Корректная генерация ACK</span></p>
</li><li>
<p class="p1"><span class="s1">Направление IN/OUT</span></p>
</li><li>
<p class="p1"><span class="s1">Карты, пин-коды, QR, комбинированные методы</span></p>
</li></ul></span></p>
<p class="p3"><span class="s1"></span><br></p>
<p class="p2"><span class="s3"><h3><span class="s1">🔵 ISAPI (HTTP Webhook, EventNotificationAlert)</span></h3></span></p>
<p class="p2"><span class="s3"><ul><li>
<p class="p1"><span class="s1">Терминалы FACE / CARD / MIXED</span></p>
</li><li>
<p class="p1"><span class="s1">Поддержка multipart (XML + JPEG snaphost)</span></p>
</li><li>
<p class="p1"><span class="s1">Извлечение cardNo, employeeNo, door, reader</span></p>
</li><li>
<p class="p1"><span class="s1">Автоматическое определение направления (IN/OUT)</span></p>
</li></ul></span></p>
<p class="p2"><span class="s3"><hr></span></p>
<p class="p2"><span class="s3"><h1><span class="s1">⚙️ Архитектура проекта</span></h1></span></p>


<pre><code>isup_bridge/
│── main.py                # Точка входа
│── tcp_server.py          # ISUP TCP сервер
│── isup_protocol.py       # Парсер ISUP v5 + генерация ACK
│── isapi_server.py        # HTTP сервер ISAPI Webhook
│── isapi_client.py        # ISAPI Event parser + терминалы
│── tenant_manager.py      # Управление объектами/1С
│── event_processor.py     # Унификация событий и отправка в 1С
│── storage.py             # Локальное хранилище pending-событий
│── metrics.py             # Метрики
│── config.yaml            # Конфигурация объектов, устройств, 1С
└── storage/               # Очередь неотправленных событий</code></pre>


<p class="p1"><span class="s1"><hr></span></p>
<p class="p1"><span class="s1"><h1><span class="s1">🚀 Основные возможности</span></h1></span></p>
<p class="p2"><span class="s2"></span><br></p>
<p class="p1"><span class="s1"><h3><span class="s1">🔒 1. Поддержка всех типов Hikvision устройств</span></h3></span></p>
<p class="p1"><span class="s1"><ul><li>
<p class="p1"><span class="s1">Турникеты</span></p>
</li><li>
<p class="p1"><span class="s1">Контроллеры по ISUP</span></p>
</li><li>
<p class="p1"><span class="s1">Лицевые терминалы</span></p>
</li><li>
<p class="p1"><span class="s1">гибридные face+card устройства</span></p>
</li></ul></span></p>
<p class="p2"><span class="s2"></span><br></p>
<p class="p1"><span class="s1"><h3><span class="s1">🔁 2. Унификация событий</span></h3></span></p>
<p class="p2"><span class="s2"></span><br></p>
<p class="p3"><span class="s2">ISUP и ISAPI события приводятся к единому формату:</span></p>


<pre><code>{
  &quot;timestamp&quot;: &quot;2025-01-21T10:23:41&quot;,
  &quot;device_id&quot;: &quot;343831383733390D&quot;,
  &quot;event_type&quot;: &quot;ACCESS&quot;,
  &quot;direction&quot;: &quot;IN&quot;,
  &quot;card_number&quot;: &quot;1234567890&quot;,
  &quot;employee_number&quot;: &quot;10078&quot;,
  &quot;success&quot;: true
}</code></pre>


<p class="p1"><span class="s1"><h3><span class="s1">📨 3. Передача в 1С (HTTP Integration)</span></h3></span></p>
<p class="p1"><span class="s1"><ul><li>
<p class="p1"><span class="s1">HTTPS / HTTP</span></p>
</li><li>
<p class="p1"><span class="s1">Basic Auth</span></p>
</li><li>
<p class="p1"><span class="s1">retry логика (повторные попытки)</span></p>
</li><li>
<p class="p1"><span class="s1">configurable endpoint</span></p>
</li><li>
<p class="p1"><span class="s1">tenant-аутентификация</span></p>
</li><li>
<p class="p1"><span class="s1">поддержка нескольких объектов / филиалов</span></p>
</li></ul></span></p>
<p class="p2"><span class="s2"></span><br></p>
<p class="p1"><span class="s1"><h3><span class="s1">📦 4. Хранилище непереданных событий</span></h3></span></p>
<p class="p1"><span class="s1"><ul><li>
<p class="p1"><span class="s1">Каждый event сохраняется в storage/</span></p>
</li><li>
<p class="p1"><span class="s1">JSON формат</span></p>
</li><li>
<p class="p1"><span class="s1">Автоматическое удаление старых событий</span></p>
</li><li>
<p class="p1"><span class="s1">Постоянный авто-ретрай</span></p>
</li></ul></span></p>
<p class="p2"><span class="s2"></span><br></p>
<p class="p1"><span class="s1"><h3><span class="s1">📊 5. HTTP API для мониторинга</span></h3></span></p>


<pre><code>/health
/metrics
/tenants</code></pre>


<p class="p1"><span class="s1"><h3><span class="s1">🛡 6. Ограничение по IP (белый список)</span></h3></span></p>
<p class="p2"><span class="s2"></span><br></p>
<p class="p3"><span class="s2">ISUP/ISAPI принимаются только от разрешённых IP.</span></p>
<p class="p1"><span class="s1"><hr></span></p>
<p class="p1"><span class="s1"><h1><span class="s1">🧱 Требования</span></h1></span></p>
<p class="p1"><span class="s1"><ul><li>
<p class="p1"><span class="s1">Python 3.10+</span></p>
</li><li>
<p class="p1"><span class="s1">aiohttp</span></p>
</li><li>
<p class="p1"><span class="s1">pyyaml</span></p>
</li></ul></span></p>
<p class="p2"><span class="s2"></span><br></p>
<p class="p3"><span class="s2">Install:</span></p>


<pre><code>pip install -r requirements.txt</code></pre>


<p class="p1"><span class="s1"><hr></span></p>
<p class="p1"><span class="s1"><h1><span class="s1">🚀 Запуск приложения</span></h1></span></p>


<pre><code>python3 main.py</code></pre>


<p class="p1"><span class="s1">Bridge запускает:</span></p>



Компонента | Порт | Описание
-- | -- | --
ISUP TCP сервер | :8001 | Прием бинарных событий
ISAPI Webhook | :8002 | XML + фото события
HTTP API | :8081 | /health /metrics




<p class="p1"><span class="s1"><hr></span></p>
<p class="p1"><span class="s1"><h1><span class="s1">📡 Настройка терминала Hikvision</span></h1></span></p>
<p class="p2"><span class="s2"></span><br></p>
<p class="p3"><span class="s2">В терминале:</span></p>


<pre><code>Configuration → Event → Upload Events via HTTP → Enable</code></pre>


<p class="p1"><span class="s1">URL:</span></p>


<pre><code>http://YOUR_SERVER_IP:8002/ISAPI/Event/notification/alert</code></pre>


<p class="p1"><span class="s1">Тип события:</span></p>
<p class="p2"><span class="s2"><ul><li>
<p class="p1"><span class="s1">AccessControlEvent</span></p>
</li><li>
<p class="p1"><span class="s1">FaceMatchEvent</span></p>
</li><li>
<p class="p1"><span class="s1">CardEvent</span></p>
</li></ul></span></p>
<p class="p2"><span class="s2"><hr></span></p>
<p class="p2"><span class="s2"><h1><span class="s1">🔧 Настройка ISUP контроллера</span></h1></span></p>
<p class="p3"><span class="s1"></span><br></p>
<p class="p1"><span class="s1">В Web UI:</span></p>


<pre><code>Network → Advanced → ISUP</code></pre>


<p class="p1"><span class="s1">Указать:</span></p>
<p class="p2"><span class="s2"><ul><li>
<p class="p1"><span class="s1">протокол v5</span></p>
</li><li>
<p class="p1"><span class="s1">адрес сервера → ваш сервер :8001</span></p>
</li><li>
<p class="p1"><span class="s1">heartbeat включен</span></p>
</li><li>
<p class="p1"><span class="s1">ACK режим — обязателен</span></p>
</li></ul></span></p>
<p class="p2"><span class="s2"><hr></span></p>
<p class="p2"><span class="s2"><h1><span class="s1">🗂 Формат config.yaml</span></h1></span></p>
<p class="p3"><span class="s1"></span><br></p>
<p class="p2"><span class="s2"><h3><span class="s1">Объект включает:</span></h3></span></p>
<p class="p2"><span class="s2"><ul><li>
<p class="p1"><span class="s1">1С сервер</span></p>
</li><li>
<p class="p1"><span class="s1">ISUP контроллеры</span></p>
</li><li>
<p class="p1"><span class="s1">ISAPI терминалы</span></p>
</li><li>
<p class="p1"><span class="s1">настройки направления (entry/exit)</span></p>
</li></ul></span></p>
<p class="p3"><span class="s1"></span><br></p>
<p class="p2"><span class="s2"><h3><span class="s1">Пример:</span></h3></span></p>


<pre><code>objects:
  - object_id: &quot;moscow_hq&quot;
    name: &quot;Главный офис Москва&quot;
    c1:
      base_url: &quot;https://1c.company.ru&quot;
      endpoint: &quot;/hs/access/events&quot;
      username: &quot;bridge&quot;
      password: &quot;pass&quot;
    terminals:
      - terminal_id: &quot;hq_main_entrance&quot;
        ip_address: &quot;192.168.10.10&quot;
        direction: &quot;in&quot;</code></pre>


<p class="p1"><span class="s1"><hr></span></p>
<p class="p1"><span class="s1"><h1><span class="s1">📈 Метрики (/metrics)</span></h1></span></p>


<pre><code>{
  &quot;uptime_seconds&quot;: 3600,
  &quot;events&quot;: {
    &quot;received&quot;: 2048,
    &quot;ok&quot;: 2033,
    &quot;failed&quot;: 15,
    &quot;pending&quot;: 6,
    &quot;success_rate&quot;: 99.2
  }
}</code></pre>


<p class="p1"><span class="s1"><hr></span></p>
<p class="p1"><span class="s1"><h1><span class="s1">🧪 Тестирование</span></h1></span></p>
<p class="p2"><span class="s2"></span><br></p>
<p class="p3"><span class="s2">Можно отправить тестовые события:</span></p>
<p class="p2"><span class="s2"></span><br></p>
<p class="p1"><span class="s1"><h3><span class="s1">ISUP (через TCP):</span></h3></span></p>


<pre><code>nc YOUR_SERVER 8001 &lt; sample_isup_packet.bin</code></pre>


<p class="p1"><span class="s1"><h3><span class="s1">ISAPI:</span></h3></span></p>


<pre><code>curl -X POST -d &quot;@event.xml&quot; http://YOUR_SERVER:8002/ISAPI/Event/notification/alert</code></pre>


<p class="p1"><span class="s1"><hr></span></p>
<p class="p1"><span class="s1"><h1><span class="s1">🛠 Возможности расширения</span></h1></span></p>
<p class="p2"><span class="s2"></span><br></p>
<p class="p3"><span class="s2">Проект легко расширяется:</span></p>
<p class="p1"><span class="s1"><ul><li>
<p class="p1"><span class="s1">отправка в Kafka</span></p>
</li><li>
<p class="p1"><span class="s1">хранение истории в PostgreSQL</span></p>
</li><li>
<p class="p1"><span class="s1">поддержка ZKTeco</span></p>
</li><li>
<p class="p1"><span class="s1">поддержка Dahua</span></p>
</li><li>
<p class="p1"><span class="s1">отправка фотографий в S3</span></p>
</li></ul></span></p>
<p class="p1"><span class="s1"><hr></span></p>
<p class="p1"><span class="s1"><h1><span class="s1">👨‍💻 Автор @el4489 / Поддержка</span></h1></span></p>
<p class="p2"><span class="s2"></span><br></p>
<p class="p3"><span class="s2">Разработано по техническому заданию </span><span class="s3">частной охранной организации “СОВА”</span></p>
<p class="p3"><span class="s2">и адаптировано под федеральные объекты с несколькими филиалами.</span></p>
<p class="p2"><span class="s2"></span><br></p>

<p class="p1"><span class="s1">интеграцию с Graylog/Splunk?</span></p>
</li></ul></span></p>
<p class="p2"><span class="s2"></span><br></p>


</body>
</html>