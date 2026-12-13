# TorrStream для webOS (LG)

Приложение TorrStream для телевизоров LG на webOS — `.ipk`.

Как и Android-приложение, оно открывает интерфейс с сервера TorrStream
(по умолчанию общий `http://torrstream.online`, адрес можно сменить), поэтому
обновляется без переустановки. Отличие от Android — только в плеере: на webOS
видео играет встроенный плеер TorrStream через `<video>` прямо с TorrServer.
Медиаконвейер телевизора сам открывает MKV, HEVC и многоканальный звук, без
ffmpeg и серверного HLS. Поэтому TorrServer может быть и в домашней сети, и на
сервере — телевизор ходит к нему напрямую.

Во фронтенде (`public/js` TorrStream) за это отвечают:
- `config.js: detectPlatform` — webOS только по `PalmSystem` / `webOSSystem` (их даёт
  среда приложений webOS; браузер телевизора считается обычным браузером);
- `app.js: setupCheckboxes` — на webOS всегда прямой режим (`transcodingFullOnOff`),
  настройки серверного транскодирования скрыты, как в Android-приложении;
- `player.js: initTranscodingOffPlayback` — сам прямой путь: `<ts>/stream?link=…&play`,
  дорожки звука из `video.audioTracks`.

## MonoServer на телевизоре

С 1.0.7 вместо официального TorrServer приложение ставит
[MonoServer](https://github.com/cash94/MonoServer) — TorrServer с тем же API, отдельным
пакетом `online.torrstream.monoserver`, порт 8099. Настройки → TorrServer →
«Использовать TorrServer, установленный на этом устройстве» → «Установить MonoServer»:

- установка — через Homebrew Channel (`luna://org.webosbrew.hbchannel.service/install`):
  он скачивает `MonoServer-webOS.ipk` из последнего релиза и сверяет SHA-256. Без
  Homebrew Channel пакет ставят с компьютера через webOS Dev Manager;
- запуск, остановка и автозапуск — служба самого MonoServer
  (`luna://online.torrstream.monoserver.service`: `status`, `start`, `stop`, `hold`);
- «Выключать MonoServer при выходе из приложения»: приложение держит подписку `hold`,
  оборвалась — служба через 30 секунд гасит сервер. Галка снята — MonoServer работает
  всегда и запускается вместе с телевизором;
- уже работающий TorrServer на 8090 (например, torrserv.matrix.app) не трогаем:
  пользуемся им, пока человек не нажмёт «Перейти на MonoServer»;
- TorrServer, который приложение скачивало само до 1.0.7
  (`/media/developer/torrstream-torrserver`), работает, пока не заработает MonoServer, —
  затем удаляется.

Код — во фронтенде, `torrents.js: WebOSTorrServer`, поэтому появляется и в уже
установленных версиях приложения.

## Названия дорожек (ffprobe)

С 1.0.4 в пакете служба `com.torrstream.app.service` (`service/`) со
статическим `ffprobe` под armhf (сборки johnvansickle.com, скачивает
`tools/build.py`). Плеер (`player.js: webosProbeStart`) спрашивает у неё потоки
файла и подписывает аудиодорожки и субтитры: название, язык, каналы, кодек,
«по умолчанию»/«принудительные». ffprobe запускается через `execFile` без
оболочки; ошибки отдаются без адреса (в нём бывают логин и пароль TorrServer).

## Трейлеры RuTube с телевизора

С 1.0.6 трейлер ищется и играет с телевизора, мимо сервера TorrStream (как в
Android-приложении). RuTube не отдаёт `Access-Control-Allow-Origin`, поэтому:
- API RuTube (поиск, `play/options`) страница спрашивает у службы
  `luna://com.torrstream.app.service/rutube` `{url}` — только
  `https://rutube.ru/api/…`. Старая Node.js на webOS не знает корня
  Let's Encrypt, которым подписан rutube.ru: тогда служба повторяет запрос со
  своими корнями ISRG (`service/ca/letsencrypt.pem`), проверка сертификата остаётся;
- видео (плейлисты и сегменты) играет плеер телевизора прямо с RuTube через
  `<video>` — медиаплеер CORS не проверяет.

Ipk без метода `rutube` — API через сервер; прямое видео не пошло — этот и
следующие ролики через прокси сервера. Логика — во фронтенде
(`catalog.js: rutubeVideoDirect, rutubeDeviceJson`).

## Что в пакете

`app/` — запускалка:
- `appinfo.json` — `disableBackHistoryAPI`: «Назад» приходит в приложение клавишей 461;
- `index.html` — при старте открывает сохранённый адрес сервера через 3 секунды;
  ОК во время отсчёта — форма смены адреса. Перед переходом проверяет
  `/api/version`: ответ должен быть версией TorrStream (иначе форма с ошибкой).

## Сборка

Тег `v*` → workflow `build.yml`: версия из тега → `ares-package` → релиз с
`TorrStream-webOS.ipk` (постоянное имя:
`releases/latest/download/TorrStream-webOS.ipk`).

Локально: `npx -p @webos-tools/cli ares-package app -o dist`.

## Установка на телевизор

**Developer Mode** (любой LG на webOS):
1. На ТВ: LG Content Store → приложение «Developer Mode», вход с учётной записью
   LG, включить Dev Mode Status и Key Server, перезагрузить ТВ.
2. На ПК: `npx -p @webos-tools/cli ares-setup-device` (IP телевизора, порт 9922,
   пользователь prisoner), затем `ares-novacom --device tv --getkey` с паролем
   (passphrase) из приложения на ТВ.
3. `ares-install --device tv TorrStream-webOS.ipk`.

Сессия Developer Mode истекает (по документации LG — через 50 часов), её
продлевает кнопка Extend в приложении на ТВ; иначе установленные так приложения
пропадают.

**Homebrew Channel** (webosbrew) — ставит ipk и обновляет их из репозиториев;
требует root или режим разработчика, зависит от модели и прошивки.
