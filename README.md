# PMR Линк 1.24.0

Шлюз радиостанции к серверу PMR Radio+ для Raspberry Pi, Orange Pi и другого компьютера с Linux:
симплекс, дуплексный и разнесённый ретранслятор, веб-страница на плате.

## Установка

```bash
sudo apt install unzip curl alsa-utils
curl -fLO https://raw.githubusercontent.com/bee-media/pmr-link/main/pmr-link.zip
unzip pmr-link.zip
sudo sh pmr-link-1.24.0/install.sh
```

Инструкция — `README.txt` в архиве (после установки `/usr/share/pmr-link/README.txt`).

## Обновление

```bash
sudo pmr-link update --check
sudo pmr-link update
```

Лицензии библиотек, входящих в программу (libopus, BearSSL, tinyalsa, musl), лежат в архиве в папке `licenses/`.
