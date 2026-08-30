# Переход на HAOS

**HAOS для umdu k1** - это адаптированная версия официальной Home Assistant Operating System, специально оптимизированная для работы на устройствах umdu k1. Данная версия доступна с августа 2025 года.

::: tip Примечание
Согласно [официальному объявлению Home Assistant](https://www.home-assistant.io/blog/2025/05/22/deprecating-core-and-supervised-installation-methods-and-32-bit-systems/), метод установки **Home Assistant Supervised** будет прекращен с выходом версии 2025.12. Это означает, что пользователи Supervised больше не будут получать поддержку и обновления от команды Home Assistant.
:::


## Понадобится

- Сервер umdu k1
- Карта памяти microSD
- Адаптер карты памяти
- Образ HAOS – [скачать](https://github.com/umduru/umdu-haos-updater/releases/download/17.0/haos_umdu-k1-17.0.img.xz)
- ПО balenaEtcher для создания загрузочного диска – [скачать](https://www.balena.io/etcher)
- Резервная копия Home Assistant и ключ шифрования (если включено)

## Подготовка 
Перед переходом на HAOS рекомендуется:

1. Создать полную резервную копию текущей системы
2. Сохранить резервную копию на другое устройство
3. Сохранить ключ шифрования резервной копии

::: danger Важно
**Сохраните ключ шифрования резервной копии!** Без этого ключа восстановление из резервной копии будет невозможно.
:::

## Процесс перехода

### Загрузка образа на карту памяти

1. Отключите устройство от сети и извлеките microSD
2. Вставьте microSD карту в компьютер, используя адаптер при необходимости
3. Откройте balenaEtcher
4. Нажмите **Flash from file** и выберите скачанный образ
5. Нажмите **Select target** и выберите вашу карту памяти
6. Нажмите **Flash** и дождитесь окончания загрузки

### Подключение и подготовка к использованию

1. Вставьте microSD карту с загруженной системой в umdu k1
2. Подключите umdu k1 к питанию
3. Зайдите на веб интерфейс устройства и дождитесь загрузки системы 

<DocImage class="image" src="/images/haos-loading.png" webp-src="/images/haos-loading.webp" alt="Загрузка HAOS" />

::: tip Примечание
Доступ к веб-интерфейсу Home Assistant по адресу [umdu.local](http://umdu.local)
:::
::: warning Внимание
Начиная с Home Assistant 2026.8 новые установки Home Assistant OS используют порт `80`; раньше использовался порт `8123`.

Запуск веб интерфейса занимает около 5 мин

Полная установка системы занимает около 20 мин
:::

4. Дождитесь полной установки и нажмите **Загрузка резервной копии**

<DocImage class="image" src="/images/haos-restore.png" webp-src="/images/haos-restore.webp" alt="Восстановление из резервной копии" />

5. **Выберите файл резервной копии**,  дождитесь загрузки и выберите что нужно восстановить

<DocImage class="image" src="/images/haos-backup-select.png" webp-src="/images/haos-backup-select.webp" alt="Выбор резервной копии" />

6. Дождитесь восстановления из резервной копии

<DocImage class="image" src="/images/haos-backup-restore.png" webp-src="/images/haos-backup-restore.webp" alt="Восстановление резервной копии" />


::: warning Внимание
Процесс восстановления из резервной копии может занять продолжительное время. Не перезагружайте устройство и дождитесь завершения операции.
:::


## Система готова ко входу

<DocImage class="image" src="/images/haos-ready.png" webp-src="/images/haos-ready.webp" alt="Система готова" />

## Если дополнения, использующие MQTT, не работают

Для корректной работы дополнений, которые используют MQTT, может потребоваться переустановка Mosquitto broker:

1. Перейдите в «Настройки» → «Дополнения».
2. Откройте «Mosquitto broker» и нажмите «Удалить».
3. Активируйте переключатель «Также навсегда удалить данные этого дополнения» и подтвердите удаление.
4. Заново установите «Mosquitto broker» из Магазина дополнений.
5. Запустите дополнение.

<DocImage class="image" src="/images/mosquitto-reinstall.png" webp-src="/images/mosquitto-reinstall.webp" alt="Переустановка Mosquitto broker" />

## Система готова к использованию

::: tip Примечание
HAOS для umdu k1 поддерживает обновление через предустановленное дополнение (Add-on) [Umdu Home Assistant OS Updater](https://github.com/umduru/umdu-haos-updater)
:::
