# Установка HACS в Home Assistant

Сначала проверьте версию **Home Assistant Core** (не версию Home Assistant OS) в [сведениях о системе](https://www.home-assistant.io/more-info/system-information/).

::: tip Home Assistant Core 2026.11 и новее
HACS уже встроен в Home Assistant как **Marketplace**. Под учётной записью администратора откройте **Настройки → Marketplace**. Отдельно устанавливать HACS не нужно. Если HACS был установлен до обновления, ранее установленные материалы и добавленные репозитории переносятся автоматически. Подробнее в [документации Marketplace](https://www.home-assistant.io/integrations/marketplace/).
:::

Шаги ниже предназначены для **Home Assistant Core 2026.10 и более ранних версий** на umdu k1 с HAOS или на существующей установке Home Assistant Supervised.

## Установка HACS

1. Откройте Home Assistant и перейдите в раздел **Настройки > Дополнения**.
2. Добавьте репозиторий HACS одним из способов:
   - Быстро: используйте [эту ссылку](https://my.home-assistant.io/redirect/supervisor_addon/?addon=cb646a50_get&repository_url=https%3A%2F%2Fgithub.com%2Fhacs%2Faddons).

<DocImage class="image" src="/images/hacs_url.png" webp-src="/images/hacs_url.webp" alt="Hacs ссылка" />

   - **Или вручную:**
     1. Перейдите в **Настройки > Дополнения > Магазин дополнений**.
     2. Нажмите на три точки в правом верхнем углу и выберите **Репозитории**.     
     3. Вставьте ссылку на репозиторий: `https://github.com/hacs/addons` и нажмите **Добавить**.

<DocImage class="image" src="/images/hacs_github_repo.png" webp-src="/images/hacs_github_repo.webp" alt="Hacs ссылка" />



3. В появившемся окне подтвердите добавление репозитория (если использовали быстрый способ).
4. Найдите **Get HACS** в списке дополнений и установите его.

<DocImage class="image" src="/images/hacs_get.png" webp-src="/images/hacs_get.webp" alt="Hacs установка" />

5. Запустите установленное дополнение.
6. Перейдите к логам дополнения и следуйте инструкциям.


::: tip Примечание
В логе установки HACS вы увидите подробные сообщения о ходе загрузки и распаковки файлов. Если установка завершилась успешно, появится сообщение:
**INFO: Installation complete.**
:::
::: warning Обязательно
После этого **обязательно перезагрузите Home Assistant** перед дальнейшей настройкой HACS — иначе интеграция не появится в списке доступных.
:::

## Первичная настройка HACS


1. После перезапуска Home Assistant перейдите в **Настройки > Устройства и службы**.
2. Очистите кэш браузера (иначе HACS может не появиться в списке интеграций).
3. Нажмите **+ Добавить интеграцию**.
4. Введите "HACS" в поиске и выберите интеграцию HACS.

<DocImage class="image" src="/images/hacs_search.png" webp-src="/images/hacs_search.webp" alt="Hacs поиск" />

5. Примите условия и нажмите **Отправить**.
6. Начнётся процесс аутентификации через GitHub:
   - Скопируйте предоставленный код устройства и перейдите по ссылке [https://github.com/login/device](https://github.com/login/device).
   - Войдите в свой аккаунт GitHub (если не вошли).
   - Вставьте код устройства и подтвердите авторизацию.
   - После подтверждения закройте вкладку и вернитесь в Home Assistant.

<DocImage class="image" src="/images/hacs_github.png" webp-src="/images/hacs_github.webp" alt="Hacs github" />

7. Назначьте HACS область (если требуется) и завершите настройку.

## Готово!
Поздравляем! HACS установлен и готов к использованию. Теперь вы можете устанавливать пользовательские интеграции, темы и многое другое через HACS.

<DocImage class="image" src="/images/hacs.png" webp-src="/images/hacs.webp" alt="Hacs" />


## Дополнительно
- Ознакомьтесь с [опциями конфигурации HACS](https://www.hacs.xyz/docs/use/configuration/options/).
- Не забудьте настроить [резервное копирование](https://www.hacs.xyz/docs/use/data/).

---

**Документ подготовлен на основе официальной [документации HACS](https://www.hacs.xyz/docs/use/).**
