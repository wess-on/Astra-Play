<div align="center">

# Astra Play · Community

**Genshin Impact на REDMAGIC Astra 2 · Генерация кадров и мониторинг FPS**

![Version](https://img.shields.io/badge/Community-2.0.5-9575db) ![Android](https://img.shields.io/badge/Android-16-3b9479) ![Device](https://img.shields.io/badge/REDMAGIC-NP06J-514789) ![Root](https://img.shields.io/badge/Root-не_нужен-397ca3)

[![VirusTotal 0/61 · 2.0.5](https://img.shields.io/badge/VirusTotal-0%2F61-24845c)](https://www.virustotal.com/gui/file/15250004ba0cd31fafa71aea031b82e7c223fcf8dd7dd235034d709a0476618d)

**[Скачать APK · 2.0.5](https://github.com/wess-on/Astra-Play/releases/download/v2.0.5/AstraPlay-Community-2.0.5.apk)** &nbsp; · &nbsp; [Все выпуски](https://github.com/wess-on/Astra-Play/releases) &nbsp; · &nbsp; [Discord разработчика](https://discord.com/users/1378771734273982554)

by wess,creator wess_on

</div>

**Astra Play** — лаунчер Genshin Impact для Android 16. Выберите профиль, разрешение и режим производительности, чтобы запустить игру с генерацией кадров без root. Во время игры можно следить за FPS, температурой и зарядом, а после сеанса — посмотреть графики расхода батареи.

[Настройка по Wi-Fi](#подключение-без-компьютера) · [Подключение по USB](#подключение-через-usb) · [Технологии](#технологии) · [English quick start](#english-quick-start)

> [!IMPORTANT]
> Поддерживается только **REDMAGIC NP06J** с прошивкой `RedMagicOS11.5.18MR1_NP06J_GB`, Android 16, ARM64, основной пользователь. Нужна международная версия Genshin Impact (`com.miHoYo.GenshinImpact`). На других прошивках применение профилей заблокировано.

![Девять игровых профилей и выбор разрешения в Astra Play Community](docs/profiles.png)

## С какого профиля начать

| Цель | Генерация | Когда выбрать |
| --- | --- | --- |
| 60 FPS | Выключена | Для экономии заряда или сравнения с исходным изображением |
| 120 FPS | ×2 | Для плавного движения с возможностью сохранить родное разрешение |
| 144 FPS | ×3 | Проверенный повседневный режим |
| **165 FPS** | **×3** | **Высокая плавность без мерцания, в том числе на родном разрешении** |
| **174 / 180 FPS** | **×3** | **Максимум плавности на 185 Гц: `58 натив` (174 FPS) без мерцания меню или `60 натив` (180 FPS, возможно краткое эхо закрытия меню)** |

Фактическая частота зависит от игры, выбранного режима производительности и прошивки.

## Новое в 2.0.5

- **Исправлено мерцание в открытом мире и при поворотах камеры** в режимах выше 144 FPS: **165 FPS** и **174 FPS (`58 натив`)** работают чисто, в том числе на родном разрешении `2400 × 1504`.
- **Выбор лимита нативных кадров (`58 натив` / `60 натив`)** на карточках «180 Баланс» и «180 Детали»: по умолчанию выбран чистый режим `58 натив` (174 FPS), при желании в одно нажатие можно переключиться на `60 натив` (180 FPS).
- **Выбор режима производительности на каждой карточке:** `Режим 100` (Эко), `Режим 200` (Баланс), `Режим 300` (Высокий) и `Diablo 400` с раздельным сохранением для каждого профиля.
- **7 языков интерфейса:** Русский, English, Deutsch, Français, Español, Chinese и Japanese (автоопределение по системе или выбор вручную в «Настройках»).

### Скоро

В ближайших обновлениях планируется добавить поддержку других игр — в первую очередь **Honkai: Star Rail** и других игр серии Honkai.

## Установка и обновление

Скачайте **AstraPlay-Community-2.0.5.apk** и [проверьте подпись](#проверка-до-установки). Перед обновлением завершите игровой сеанс.

Установите APK и разрешите уведомления. Чтобы Astra Play работала во время игры, откройте настройки приложения и выберите «Работа в фоне» → «Разрешено». Для монитора разрешите отображение поверх окон. Добавьте игру в Game Space и включите высокую частоту кадров.

**Выберите один способ запуска помощника** — [на планшете по Wi-Fi](#подключение-без-компьютера) или [с компьютера по USB](#подключение-через-usb). После обновления приложения или перезагрузки планшета запустите помощника заново любым из этих способов.

## Подключение без компьютера

1. Завершите игровой сеанс. Подключитесь к доверенной сети Wi-Fi и включите параметры разработчика.
2. Откройте «Настройка без ПК» → «Сопряжение через уведомление». В параметрах разработчика выберите «Беспроводная отладка» и сопряжение по коду.
3. **Оставьте окно с кодом открытым.** Опустите шторку, разверните уведомление Astra Play, нажмите «Ввести код» и отправьте шесть цифр. Если порт не найден, введите порт из окна сопряжения и код через пробел. Уведомление активно три минуты.
4. Дождитесь подтверждения запуска помощника. Теперь можно выключить беспроводную отладку.

После перезагрузки включите беспроводную отладку и нажмите «Запустить помощника». Если Android забыл ключ, повторите сопряжение. В разделе «Другие способы подключения» можно ввести код в режиме разделённого экрана или указать порты вручную. Порт подключения находится на основной странице отладки и отличается от порта сопряжения.

## Подключение через USB

Для **Community 2.0.5** (`dev.wesson.astraplay`) можно запустить того же помощника с компьютера. Wi-Fi и код сопряжения для этого способа не нужны.

1. Скачайте [Android SDK Platform-Tools](https://developer.android.com/tools/releases/platform-tools) и распакуйте архив. Откройте терминал в папке `platform-tools`.
2. В параметрах разработчика планшета включите **отладку по USB**. Подключите один планшет кабелем с передачей данных и разблокируйте экран.
3. Выполните первую команду для своей системы. Подтвердите доступ только для доверенного компьютера. Если видите `unauthorized`, подтвердите запрос на планшете и повторите первую команду.
4. Когда рядом с серийным номером появится `device`, выполните вторую команду. Она запускает установщик из уже установленного APK, выдаёт приложению `WRITE_SECURE_SETTINGS` и `DUMP` и запускает помощника.

**Windows · PowerShell**

```powershell
.\adb.exe devices
.\adb.exe -d shell 'unzip -p $(pm path dev.wesson.astraplay | head -1 | cut -d: -f2-) assets/setup.sh | sh'
```

**Linux и macOS · Bash или Zsh**

```bash
./adb devices
./adb -d shell 'unzip -p $(pm path dev.wesson.astraplay | head -1 | cut -d: -f2-) assets/setup.sh | sh'
```

Сохраните одинарные кавычки при копировании. Дождитесь сообщения **«Astra Play 2.0.5 готова»**. После этого можно отключить кабель и выключить отладку по USB. Откройте Astra Play и проверьте связь с помощником на вкладке «Настройки».

Если команда не находит APK, проверьте, что Community установлена у основного пользователя. Если помощник просит завершить сеанс, нажмите «Завершить сеанс» в Astra Play и повторите запуск.

## Во время игры

- Верхняя кнопка запускает последний выбранный профиль. На каждой карточке можно отдельно выбрать разрешение, режим производительности (`100 / 200 / 300 / Diablo 400`), а для профилей 180 FPS — нативный лимит (`58` или `60`). Изменения вступают в силу при следующем запуске профиля.
- Для режимов 165 / 174 / 180 FPS рекомендуем `Режим 200` (Баланс) или `Режим 300` (Высокий). `Режим 100` (Эко) заметно снижает расход, но может не хватать для максимальных частот на высоком разрешении. `Diablo 400` фиксирует частоты на максимуме и заметно увеличивает нагрев — используйте его с охлаждением.
- В разделе «Настройки» выберите датчики и одно или два окна. Перетаскивайте окна и нажимайте для смены размера. Знак ≈ означает оценку, звёздочка означает расчёт по множителю. Частота панели в Гц и FPS игры могут отличаться.
- «Показатели» хранит до 30 сеансов локально. Заряд и мощность относятся ко всему планшету. Запись можно выключить.
- При сворачивании игры настройки восстанавливаются. Возврат в течение 30 минут возобновляет профиль. Перед сменой приложения для управления экраном или удалением Astra Play нажмите «Завершить сеанс» и дождитесь восстановления. Не запускайте несколько контроллеров одновременно.

## Доступ к системе

Встроенный клиент подключается к локальному ADB на этом же устройстве. После сопряжения скрипт из APK запрашивает WRITE_SECURE_SETTINGS для изменения настроек и DUMP для чтения диагностики. Помощник работает с правами ADB shell до перезагрузки. Устанавливайте только проверенные сборки. Код сопряжения не сохраняется. Ключ хранится в Android Keystore.

Если вы использовали Wi-Fi, для отмены сопряжения завершите игровой сеанс, выберите AstraPlay в списке сопряжённых устройств Android и нажмите «Забыть». Это не отзывает уже выданные разрешения. Для полного отключения удалите приложение и перезагрузите планшет.

## Проверка до установки

**[VirusTotal · 0/61](https://www.virustotal.com/gui/file/15250004ba0cd31fafa71aea031b82e7c223fcf8dd7dd235034d709a0476618d)** — 17 декабря 2026 года ни один из 61 антивирусного движка не пометил `AstraPlay-Community-2.0.5.apk` как вредоносный. Результат относится к этой сборке на дату проверки.

Сравните отпечаток с опубликованным автором через доверенный канал. В Android SDK Build Tools выполните `apksigner verify --verbose --print-certs AstraPlay-Community-2.0.5.apk`. Проверка должна пройти успешно, число подписантов должно быть равно 1.

SHA-256 сертификата Community  
`facf658bcc23d50ffbcb78d1d00ee91d474bd734cdaf0f46d854366de47bedf4`

При несовпадении не устанавливайте APK и не выполняйте сопряжение. Сведения об авторе и лицензиях компонентов находятся в assets/AUTHOR.txt, assets/NOTICE.txt и assets/Apache-2.0.txt внутри APK.

## Технологии

![Java](https://img.shields.io/badge/Java-11-B45309?style=flat-square&logo=openjdk&logoColor=white) ![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white) ![C](https://img.shields.io/badge/C-52468C?style=flat-square&logo=c&logoColor=white) ![Android NDK](https://img.shields.io/badge/Android_NDK-ARM64-227D58?style=flat-square&logo=android&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)

| Компонент | Технологии | Назначение |
| --- | --- | --- |
| Приложение | **Java**, Android SDK | Интерфейс, игровые профили, оверлей FPS и история сеансов |
| Системный помощник | **C++**, Android NDK, ARM64 | Применение профиля экрана и восстановление настроек |
| Беспроводное подключение | **Java**, **C**, JNI | Сопряжение с локальной службой ADB на планшете |
| Сборка и проверка | **Python**, Bash | Подготовка сборки и проверка содержимого APK |

## English quick start

**Astra Play Community** is a no-root Genshin Impact launcher for the **REDMAGIC Astra 2 (NP06J)**. It offers frame generation, resolution, refresh rate, and performance mode controls, an FPS overlay, and local battery and temperature charts.

1. **Check compatibility.** Only Android 16 firmware `RedMagicOS11.5.18MR1_NP06J_GB` and the global game package `com.miHoYo.GenshinImpact` are supported.
2. **[Download the APK](https://github.com/wess-on/Astra-Play/releases/tag/v2.0.5)** and verify the signing certificate above. Add the game to Game Space and enable high frame rate mode. Allow notifications and background activity. The overlay needs permission to display over other apps.
3. **Start the helper.** Use wireless ADB pairing on the tablet or the [USB commands](#подключение-через-usb). For wireless pairing, leave the Android pairing dialog open and enter the six-digit code through the Astra Play notification. Restart the helper after a reboot or app update.
4. **Choose your profile.** `165 FPS` and `174 FPS (58 native)` run cleanly without world or menu flickering, including at native `2400 × 1504`. You can also switch to `60 native (180 FPS)` and choose per-profile performance modes (`100 / 200 / 300 / Diablo 400`) directly on each card. FPS values are targets and include generated frames.

Support for more games — starting with **Honkai: Star Rail** and other Honkai titles — is planned in upcoming updates.

---

© 2026 **wess (wess_on)** · [Сведения об авторе](AUTHOR.txt) · [Discord](https://discord.com/users/1378771734273982554)

Независимый проект. В этом репозитории размещены документация и выпуски приложения. Исходный код закрыт.
