# VR Lab 1.0 Alpha 10.66 · Online

https://vr-lab-pilot.packedcord512.chatgpt.site

## Русский

Чтобы задать вопрос локальной модели, VR Lab передаёт вопрос и сводку теста службе Ollama на этом ПК. Не вводи личные данные. Установка ADB, Ollama через WinGet и загрузка модели по твоему запросу могут обращаться к внешним серверам. При отправке на сервер пилота приложение передаёт ключ установки по HTTPS. По нему можно связать тесты, опрос и отзывы. В публичных обсуждениях GitHub любой увидит твой текст и вложения.

Передача добровольная. Нажми **Поделиться тестом**, проверь поля и подтверди отправку. Анкету и отзыв отправляешь отдельно вручную. Новая анкета заменяет предыдущую.

На обновлённом сервере первый подходящий тест сразу даёт один вклад в группу. Повторы добровольные. На один код установки в каждой группе учитывается одна медиана по последним тестам с разными ID, максимум по трём. Если из трёх нет ни одной близкой пары, вклад временно исключается. Сводка появится от 30 подходящих установок в одной группе. Старый сервер может подтвердить приём, но ждать трёх тестов перед учётом.

**Автоотправка выключена по умолчанию.** Если выберешь её при отправке, после подтверждения сервером и до выхода из VR Lab будут передаваться новые подходящие тесты той же распознанной игры с теми же шлемом, видеокартой, подключением, частотой, масштабом и длительностью. Если масштаб прежний, выбери «Повторить». При другом масштабе начни обычный тест.

Пилот рассчитан на 50 кодов установки. Случайный код на ПК защищён Windows DPAPI. Сервер видит сетевой адрес и хранит идентификатор на основе кода, время и переданные данные без автоматического удаления. Чтобы удалить данные сервера, до удаления кода на ПК открой **Ctrl+K → Приватность → Удалить мои данные с сервера**.

На ПК в `%LOCALAPPDATA%\ViveLab` остаются настройки и до 50 локальных отчётов. Сырые замеры остаются в памяти. Если настроен ADB, сохраняются путь к нему и контрольные суммы файла и идентификатора шлема. Удаление серверных данных и очистка местной истории выполняются отдельно.

В пакете теста есть случайный ID прогона, игра, шлем, видеокарта, подключение, частота, масштаб, длительность, округлённые FPS композитора и доля медленных замеров GPU. В анкете указываются шлем, видеокарта и по желанию процессор. Отзыв содержит тему, твой текст, версию программы, случайный ID и выбранные данные диагностики. Не включай личные данные, ключи или пути в текст.

VR Lab определяет игру по активной сцене SteamVR и сохраняет её название в памяти на время сеанса. Если SteamVR не вернул название, приложение проверит известные имена процессов. Библиотека Steam не сканируется. В «Поделиться тестом» подтягивается игра выбранного замера. Если распознать её не удалось, вручную можно выбрать игру из каталога сравнения для одной отправки. Игры вне каталога доступны для локального анализа. При отправке теста передаётся только название игры из каталога вместе с указанными в предпросмотре метриками. Идентификатор приложения Steam, исходное название из манифеста, имя файла и номер процесса в пакет не входят. Сохранение имени процесса в местной истории регулируется отдельной настройкой.

## English

When you use the optional local model, VR Lab sends your question and a test summary to Ollama on this PC. Leave personal information out. Installing ADB or Ollama via the setup tools and downloading a model can contact external providers. Pilot submissions send the installation key over HTTPS, so tests, surveys and feedback can be linked. Public GitHub issues expose your text and attachments to everyone.

Sharing is optional. Select **Share test**, review the fields and confirm. Surveys and feedback are separate manual submissions. A new survey replaces your previous one.

The updated server counts your first eligible test. Repeats are optional. Each installation key contributes once per group, using the median of up to three recent tests with distinct IDs. If no two of the three agree closely enough, the contribution is temporarily excluded. A summary appears once 30 installations qualify in the same group. An older server may acknowledge receipt but wait for three tests before counting your contribution.

**Automatic sharing is off by default.** If you opt in when sharing, it starts after server confirmation and ends when you exit VR Lab. Only new eligible tests of the same recognized game with matching headset, GPU, connection, refresh rate, scale and duration qualify. Choose Repeat if the scale still applies. Start a regular test if it changed.

The pilot supports 50 installation keys. Windows DPAPI protects your randomly generated key on this PC. The server sees your network address and keeps a key-derived identifier, timestamps and submitted data without automatic expiry. To delete submissions, use **Ctrl+K → Privacy → Delete my server data** before removing the local key.

Settings and up to 50 reports stay in `%LOCALAPPDATA%\ViveLab`. Raw readings stay in memory. ADB setup stores its path and hashes of the file and headset identifier. Deleting server submissions and clearing local history are separate actions.

A test includes a random run ID, game, headset, GPU, connection, refresh rate, scale, duration, rounded compositor FPS and percentage of slow GPU samples. A survey includes the headset, GPU and optional CPU. Feedback includes your topic, message, app version, a random ID and any diagnostics you selected. Keep personal information, keys and file paths out of your message.

VR Lab identifies the active SteamVR game and keeps the title in memory for this session. If no title is available, it checks for recognized process names. It does not scan your Steam library. Sharing uses the game from the selected test. If detection fails, you can choose a supported game manually for one submission. Games outside the comparison catalog are available for local analysis. The game field in a submission contains only the catalog label. Steam application IDs, raw manifest names, executable names and process IDs are excluded. Storing process names in local history is controlled separately.

## Deutsch

Wenn du das optionale lokale Modell nutzt, erhält Ollama auf diesem PC deine Frage und eine Zusammenfassung des Tests. Gib keine persönlichen Daten ein. Das Einrichten von ADB und Ollama sowie der Modelldownload können externe Dienste kontaktieren. Bei der Übermittlung an den Pilotserver wird der Installationsschlüssel per HTTPS mitgesendet. Damit lassen sich Tests, Umfragen und Rückmeldungen verknüpfen. Texte und Anhänge in öffentlichen GitHub-Issues sind für alle sichtbar.

Die Teilnahme ist freiwillig. Wähle **Test teilen**, prüfe die Felder und bestätige den Versand. Umfrage und Feedback sendest du getrennt von Hand. Eine neue Umfrage ersetzt deine vorherige Antwort.

Der aktualisierte Server zählt schon den ersten geeigneten Test. Wiederholungen sind freiwillig. Pro Installationsschlüssel und Gruppe zählt ein Beitrag, der Median aus bis zu drei der letzten Tests mit unterschiedlichen IDs. Liegen alle drei zu weit auseinander, entfällt der Beitrag vorläufig. Ab 30 passenden Installationen pro Gruppe erscheint eine Übersicht. Ein älterer Server kann den Empfang bestätigen, aber erst nach drei Tests einen Beitrag zählen.

**Der automatische Versand ist standardmäßig aus.** Wenn du ihn beim Teilen aktivierst, gilt er ab der Serverbestätigung bis zum Beenden von VR Lab. Er erfasst nur neue geeignete Tests desselben erkannten Spiels mit demselben Headset und derselben Grafikkarte, Verbindung, Bildfrequenz, Skalierung und Dauer. Wähle bei gleicher Skalierung „Wiederholen“. Starte bei einer anderen Skalierung einen normalen Test.

Der Pilot unterstützt 50 Installationsschlüssel. Windows DPAPI schützt den zufällig erzeugten Schlüssel auf deinem PC. Der Server sieht deine Netzwerkadresse und speichert eine vom Schlüssel abgeleitete Kennung, Zeitstempel und übermittelte Daten ohne automatische Löschfrist. Zum Löschen nutze **Strg+K → Datenschutz → Meine Serverdaten löschen**, bevor du den lokalen Schlüssel entfernst.

Einstellungen und bis zu 50 Berichte bleiben unter `%LOCALAPPDATA%\ViveLab` auf dem PC. Rohmesswerte bleiben im Arbeitsspeicher. Bei der ADB-Einrichtung werden der Pfad und die Prüfsummen der Datei und der Headset-Kennung gespeichert. Serverdaten und lokaler Verlauf lassen sich getrennt löschen.

Ein Test enthält eine zufällige Test-ID, Spiel, Headset, Grafikkarte, Verbindung, Bildfrequenz, Skalierung, Dauer, gerundete Kompositor-FPS und den Anteil langsamer GPU-Messungen. Die Umfrage umfasst Headset, Grafikkarte und optional die CPU. Das Feedback enthält Thema, Nachricht, Programmversion, eine zufällige ID und ausgewählte Diagnosedaten. Lasse persönliche Angaben, Schlüssel und Dateipfade aus dem Text weg.

VR Lab erkennt das aktive SteamVR-Spiel und behält den Titel für diese Sitzung im Arbeitsspeicher. Fehlt der Titel, prüft VR Lab bekannte Prozessnamen. Die Steam-Bibliothek wird nicht durchsucht. Beim Teilen zählt das Spiel des ausgewählten Tests. Falls die Erkennung fehlschlägt, kannst du für eine einzelne Übermittlung ein unterstütztes Spiel auswählen. Spiele außerhalb des Vergleichskatalogs lassen sich lokal auswerten. Das Spielfeld im übermittelten Datensatz enthält nur den Katalognamen. Steam-App-ID, Originaltitel aus dem Manifest, Dateiname und Prozess-ID werden nicht übermittelt. Für Prozessnamen im lokalen Verlauf gibt es eine eigene Einstellung.
