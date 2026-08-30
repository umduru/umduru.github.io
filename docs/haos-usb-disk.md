# Запуск с внешнего USB диска

Для загрузки Home Assistant с внешнего USB‑диска необходимо обновить загрузчик U‑Boot в SPI‑памяти устройства. Для этого используется дополнение (Add‑on) «Umdu SPI U‑Boot Flasher».

## Понадобится

- Сервер umdu k1
- Любой накопитель, подключаемый по USB (SSD/HDD/флешка)
- Переходник/корпус USB–SATA для SSD/HDD (при необходимости)
 - Компьютер для записи образа
 - Образ HAOS – [скачать](https://github.com/umduru/umdu-haos-updater/releases/download/17.0/haos_umdu-k1-17.0.img.xz)
 - ПО balenaEtcher – [скачать](https://www.balena.io/etcher)
- Резервная копия Home Assistant и ключ шифрования (если включено)

## Установка дополнения

Добавьте этот репозиторий в Home Assistant Supervisor:

[![Добавить репозиторий](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Fumduru%2Fumdu-k1-uboot)

Или добавьте репозиторий вручную:

1. В Home Assistant перейдите в **Настройки > Дополнения > Магазин дополнений**.
2. Нажмите на три точки в правом верхнем углу и выберите **Репозитории**.
3. Добавьте URL репозитория: `https://github.com/umduru/umdu-k1-uboot` и подтвердите.
4. Найдите в списке и установите дополнение **Umdu SPI U‑Boot Flasher**.

## Прошивка U‑Boot в SPI

1. Запустите установленное дополнение.
2. Откройте веб‑интерфейс дополнения.
3. Нажмите кнопку **Перезаписать U‑Boot в SPI**.

::: warning Внимание
Во время выполнения операции:
- Не выключайте устройство
- Не перезагружайте систему
:::

<DocImage class="image" src="/images/umdu-spi-uboot-flasher.png" webp-src="/images/umdu-spi-uboot-flasher.webp" alt="UMDU SPI U-Boot Flasher" />

4. Дождитесь завершения процесса прошивки. По завершении появится сообщение: **«Перезапись U‑Boot завершена успешно!»**

<DocImage class="image" src="/images/umdu-spi-uboot-flasher-success.png" webp-src="/images/umdu-spi-uboot-flasher-success.webp" alt="Перезапись U-Boot завершена успешно" />

## Запись HAOS на USB‑диск

1. Подключите USB‑накопитель к компьютеру.
2. Откройте balenaEtcher.
3. Нажмите **Flash from file** и выберите скачанный образ.
4. Нажмите **Select target** и выберите ваш USB‑накопитель.
5. Нажмите **Flash** и дождитесь завершения записи.

## Первый запуск и восстановление

1. Подключите подготовленный USB‑диск к umdu k1. Если в устройстве была microSD, извлеките её.
2. Подайте питание и дождитесь запуска установщика Home Assistant OS.

<DocImage class="image" src="/images/haos-loading.png" webp-src="/images/haos-loading.webp" alt="Загрузка HAOS" />

::: tip Примечание
Доступ к веб‑интерфейсу: [umdu.local](http://umdu.local)
:::
::: warning Внимание
Начиная с Home Assistant 2026.8 новые установки Home Assistant OS используют порт `80`; раньше использовался порт `8123`.

Запуск веб‑интерфейса занимает около 5 минут. Полная установка — до 20 минут.
:::

3. В интерфейсе HAOS нажмите **Загрузка резервной копии**.

<DocImage class="image" src="/images/haos-restore.png" webp-src="/images/haos-restore.webp" alt="Восстановление из резервной копии" />

4. Выберите файл резервной копии и укажите, что восстанавливать.

<DocImage class="image" src="/images/haos-backup-select.png" webp-src="/images/haos-backup-select.webp" alt="Выбор резервной копии" />

5. Дождитесь завершения восстановления.

<DocImage class="image" src="/images/haos-backup-restore.png" webp-src="/images/haos-backup-restore.webp" alt="Восстановление резервной копии" />

::: warning Внимание
Во время восстановления не перезагружайте устройство и не отключайте питание.
:::

## Система готова

После завершения восстановления войдите в Home Assistant.

<DocImage class="image" src="/images/haos-ready.png" webp-src="/images/haos-ready.webp" alt="Система готова" />
