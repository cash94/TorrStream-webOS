**1.0.7:** вместо TorrServer приложение ставит на телевизор **MonoServer** — лёгкий сервер с тем же API, порт 8099. Настройки → TorrServer → «Использовать TorrServer, установленный на этом устройстве» → «Установить MonoServer». Нужен Homebrew Channel; без него поставьте [MonoServer-webOS.ipk](https://github.com/cash94/MonoServer/releases/latest/download/MonoServer-webOS.ipk) с компьютера через webOS Dev Manager — приложение найдёт его само.

- MonoServer может запускаться вместе с телевизором: снимите «Выключать MonoServer при выходе из приложения».
- Если на телевизоре уже работает другой TorrServer (порт 8090), он остаётся: перейти на MonoServer можно кнопкой.
- TorrServer, который приложение скачивало раньше, продолжит работать, пока вы не перейдёте на MonoServer, и затем удалится. Список раздач прежнего TorrServer в MonoServer не переносится.

Установка и запуск MonoServer проверены на стенде, на живом телевизоре LG — ещё нет.

Установка приложения: webOS Dev Manager (Developer Mode или root), поверх прежней версии.
