<div align="center">

# Astra Play · Community

**Genshin Impact на REDMAGIC Astra 2 (NP06J) · 120 / 144 / 165 / 174 FPS без root**

![Version](https://img.shields.io/badge/Community-2.0.6-9575db) ![Android](https://img.shields.io/badge/Android-16-3b9479) ![Device](https://img.shields.io/badge/REDMAGIC-NP06J-514789) ![Root](https://img.shields.io/badge/Root-не_нужен-397ca3) ![Display](https://img.shields.io/badge/Panel-185Hz-6b5b95)

[![VirusTotal 1/66 · 2.0.6](https://img.shields.io/badge/VirusTotal-1%2F66_(PUA)-397ca3)](https://www.virustotal.com/gui/file/9b3111400f683503918e7210305f7b33b3773a29affab9f1c1eb8e2afc3e2d45)

**[Скачать APK · 2.0.6](https://github.com/wess-on/Astra-Play/releases/download/v2.0.6/AstraPlay-Community-2.0.6.apk)** &nbsp; · &nbsp; [Все выпуски](https://github.com/wess-on/Astra-Play/releases) &nbsp; · &nbsp; [Discord разработчика](https://discord.com/users/1378771734273982554)

by wess,creator wess_on

</div>

**Astra Play** — лаунчер и утилита мониторинга для **Genshin Impact** на игровом планшете **REDMAGIC Astra 2 (`NP06J`, Snapdragon 8 Elite Gen 5 / SM8850P, 185 Гц)** с **Android 16** без root. Приложение управляет штатной аппаратной генерацией кадров (frame generation / frame interpolation), разрешением, частотой обновления экрана и режимами производительности (`100 / 200 / 300 / Diablo 400`), а также показывает оверлей FPS, температур и энергопотребления и сохраняет локальные графики сеансов.

[С какого профиля начать](#с-какого-профиля-начать) · [Почему потолок 174 FPS](#почему-чистый-потолок--174-fps-а-не-180) · [Настройка по Wi-Fi](#подключение-без-компьютера) · [USB](#подключение-через-usb) · [FAQ](#частые-вопросы-faq) · [English Guide](#english-guide)

> [!IMPORTANT]
> Поддерживается только **REDMAGIC Astra 2 (`NP06J`)** с прошивкой `RedMagicOS11.5.18MR1_NP06J_GB`, Android 16, ARM64, основной пользователь. Нужна международная версия Genshin Impact (`com.miHoYo.GenshinImpact`). На других прошивках (включая CN-сборки *RedMagic Gaming Tablet 5 Pro*) применение профилей заблокировано из соображений совместимости.

![Девять игровых профилей и выбор разрешения в Astra Play Community](docs/profiles.png)

![Два оверлея мониторинга Astra Play в Genshin Impact на REDMAGIC Astra 2 (179 FPS, ≈60 натив / ≈119 генерация)](docs/ingame.png)

> *Скриншот из открытого мира в режиме `180 FPS (60 натив)`: видны оба настраиваемых оверлея мониторинга (`179 FPS`, ≈`60*` нативных + ≈`119*` сгенерированных кадров, температуры CPU/GPU/батареи, мощность и сеть). В открытом мире картинка плавная, но при закрытии UI-меню в `60 натив` возможно краткое «эхо» интерфейса — для полностью чистых переходов меню рекомендуем `174 FPS (58 натив)`.*

## С какого профиля начать

| Цель | Генерация | Когда выбрать |
| --- | --- | --- |
| 60 FPS | Выключена | Для экономии заряда или сравнения с исходным изображением |
| 120 FPS | ×2 | Для плавного движения с возможностью сохранить родное разрешение |
| 144 FPS | ×3 | Проверенный повседневный режим (`48 × 3`, идеальное совпадение с 144 Гц) |
| **165 FPS** | **×3** | **Высокая плавность без мерцания (`55 × 3`), в том числе на родном разрешении** |
| **174 FPS** *(рекомендуется выше 165)* | **×3** | **Чистый потолок аппаратной генерации без root (`58 натив`, ~173–174 FPS на 185 Гц, без эха меню)** |
| 180 FPS *(экспериментально)* | ×3 | `60 натив`: возможны краткое эхо закрытого меню и сбойный fallback на стороне прошивки |

Фактическая частота зависит от игры, выбранного режима производительности и прошивки.

## Почему чистый потолок — 174 FPS, а не 180?

По результатам аудита прошивки `RedMagicOS11.5.18MR1_NP06J_GB` (без модификации системы и без root) установлено точное поведение аппаратного конвейера `×3`:

- В **самом Genshin Impact на Android** официально доступно только **60 FPS** (`120 FPS` в меню игры поддерживается только на iOS).
- **120 FPS (`×2`)** и **144 FPS (`×3`, `48 × 3`)** — штатные режимы генерации, под которые изначально настроена прошивка.
- На уровне системного пайплайна и DSP-прошивки планшета генерация **`×3`** рассчитана на входной поток **не выше `57` целочисленных кадров в секунду**:
  - при **`55 натив` (`165 FPS`)** и **`58 натив` (~`173–174 FPS`, фактически ~`57.5–57.8` входных FPS)** аппаратная интерполяция `×3` работает **чисто и без ошибок**;
  - при **`59–60 натив` (`177–180 FPS`)** прошивка уводит входной поток в неподдерживаемый режим — на стороне DSP срывается обработка кадров, и вместо полноценной интерполяции запускается аварийное копирование буферов. На плавном движении в открытом мире это почти не бросается в глаза, но при резкой смене сцены (закрытие меню, карты, инвентаря, диалога) даёт заметное **«эхо закрытого меню»**.
- Разница между `173–174` и `180 FPS` — всего **`~0.23 мс` на кадр (~4%)**, зато на **`58 натив` (`174 FPS`)** вы получаете **настоящую чистую аппаратную генерацию `×3`**, без артефактов и без риска brick/wipe от разблокировки загрузчика.
- **Прошивка или железо?** Это ограничение **именно прошивки** (потенциал `SM8850P` позволяет больше), тогда как физический предел самой OLED-матрицы `NP06J` — **`185 Гц`**.

## Новое в 2.0.6

- **Усилена защита приложения и локального канала помощника:** добавлена дополнительная проверка целостности, подлинности локальных команд и защищённого окружения во время работы профилей.
- **Проверка отладки перед запуском профиля:** при включённой беспроводной отладке или подключённом к ПК USB-кабеле с отладкой по USB профили не запускаются (появляется понятное предупреждение на 7 языках до запуска игры); настройка и восстановление работают как обычно.
- **Исправлен беспроводной запуск и статус помощника:** исправлена ошибка строки подтверждения при беспроводной активации и отображение статуса «Помощник подключён» на вкладке «Настройки», улучшено хранение отпечатка локального ADB-подключения.
- **Только стоковая система без root:** запуск профилей на устройствах с root или разблокированным загрузчиком заблокирован.

## Ранее в 2.0.5

- **Исправлено мерцание в открытом мире и при поворотах камеры** в режимах выше 144 FPS: **165 FPS** и **174 FPS (`58 натив`)** работают чисто, в том числе на родном разрешении `2400 × 1504`.
- **Выбор лимита нативных кадров (`58 натив` / `60 натив`)** на карточках «180 Баланс» и «180 Детали»: по умолчанию выбран чистый режим `58 натив` (~173–174 FPS), при желании можно вручную переключиться на экспериментальные `60 натив` (180 FPS).
- **Выбор режима производительности на каждой карточке:** `Режим 100` (Эко), `Режим 200` (Баланс), `Режим 300` (Высокий) и `Diablo 400` с раздельным сохранением для каждого профиля.
- **7 языков интерфейса:** Русский, English, Deutsch, Français, Español, Chinese и Japanese (автоопределение по системе или выбор вручную в «Настройках»).
- **Монитор для всех игр:** запуск оверлея FPS, температур CPU/GPU/батареи и мощности поверх любой игры без изменения настроек экрана.

### В планах

Исследуется перенос методики (генерация кадров `×2` и `×3` с удержанием чистого лимита) на другие игры — в первую очередь **Honkai: Star Rail** и другие проекты серии Honkai, а также проверка совместимости с популярными эмуляторами. Для игр с нативным лимитом выше 60 FPS дополнительно планируется проверить режим **`×2`** (вплоть до потолка панели `185 Гц`).

## Частые вопросы (FAQ)

**Нужен ли root или разблокировка загрузчика?**  
Нет. Astra Play работает полностью без root через однократное локальное сопряжение беспроводного ADB (или команду по USB). После перезагрузки планшета нужно лишь повторно запустить помощника.

**Почему нельзя исправить `180 FPS` (`60 × 3`) без root?**  
Порог входного FPS для `×3` зашит в системных библиотеках только для чтения и в подписанной прошивке DSP (`SM8850P`). Без root изменить его невозможно; внешний программный генератор через захват экрана добавил бы задержку, нагрев и нагрузку на GPU, сведя на нет весь смысл аппаратной генерации.

**Есть ли генерация `×4`?**  
Нет. В текущей прошивке `RedMagicOS11.5.18MR1_NP06J_GB` реализованы только множители **`×2`** и **`×3`**.

**Модифицирует ли Astra Play файлы или память игры? Безопасно ли это?**  
Нет. Приложение не трогает APK игры, не внедряется в её процесс и не меняет память — используются только штатные системные настройки и интерфейсы Android/прошивки. В интернет Astra Play не выходит (подключение идёт только к локальному `127.0.0.1`).

**Какой профиль лучше выбрать для повседневной игры?**  
Для лучшего баланса стабильности и нагрева — **144 FPS (`48 × 3`)** или **165 FPS (`55 × 3`)** в `Режим 200`. Для максимума плавности на `185 Гц` без артефактов меню — **174 FPS (`58 натив`)**.

**Поддерживаются ли другие планшеты RedMagic или CN-версия?**  
Текущая сборка намеренно привязана к точной прошивке `RedMagicOS11.5.18MR1_NP06J_GB` (международная **REDMAGIC Astra 2 / NP06J**), чтобы исключить сбои на несовместимых сборках и моделях (включая прошлую NP05J и китайскую *RedMagic Gaming Tablet 5 Pro*).

## Установка и обновление

Скачайте **AstraPlay-Community-2.0.6.apk** и [проверьте подпись](#проверка-до-установки). Перед обновлением завершите игровой сеанс.

Установите APK и разрешите уведомления. Чтобы Astra Play работала во время игры, откройте настройки приложения и выберите «Работа в фоне» → «Разрешено». Для монитора разрешите отображение поверх окон. Добавьте игру в Game Space и включите высокую частоту кадров.

**Выберите один способ запуска помощника** — [на планшете по Wi-Fi](#подключение-без-компьютера) или [с компьютера по USB](#подключение-через-usb). После обновления приложения или перезагрузки планшета запустите помощника заново любым из этих способов.

## Подключение без компьютера

1. Завершите игровой сеанс. Подключитесь к доверенной сети Wi-Fi и включите параметры разработчика.
2. Откройте «Настройка без ПК» → «Сопряжение через уведомление». В параметрах разработчика выберите «Беспроводная отладка» и сопряжение по коду.
3. **Оставьте окно с кодом открытым.** Опустите шторку, разверните уведомление Astra Play, нажмите «Ввести код» и отправьте шесть цифр. Если порт не найден, введите порт из окна сопряжения и код через пробел. Уведомление активно три минуты.
4. Дождитесь подтверждения запуска помощника. Теперь можно выключить беспроводную отладку.

После перезагрузки включите беспроводную отладку и нажмите «Запустить помощника». Если Android забыл ключ, повторите сопряжение. В разделе «Другие способы подключения» можно ввести код в режиме разделённого экрана или указать порты вручную. Порт подключения находится на основной странице отладки и отличается от порта сопряжения.

## Подключение через USB

Для **Community 2.0.6** (`dev.wesson.astraplay`) можно запустить того же помощника с компьютера. Wi-Fi и код сопряжения для этого способа не нужны.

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

Сохраните одинарные кавычки при копировании. Дождитесь сообщения **«Astra Play 2.0.6 готова»**. После этого отключите USB-кабель от ПК (на RedMagicOS 11.5.18 не обязательно отзывать или выключать сам переключатель «Отладка по USB» — достаточно отсоединить кабель и держать выключенной беспроводную отладку). Откройте Astra Play и проверьте связь с помощником на вкладке «Настройки».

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

**[VirusTotal · 1/66 (65/66 чистые)](https://www.virustotal.com/gui/file/9b3111400f683503918e7210305f7b33b3773a29affab9f1c1eb8e2afc3e2d45)** — 20 декабря 2026 года 65 из 66 антивирусных движков (0 таймаутов) не обнаружили угроз в `AstraPlay-Community-2.0.6.apk`.

> [!NOTE]
> **Почему у `BitDefenderFalx` есть метка `Android.Riskware.GenericML.mZE`?**
> Это **не вирус**, а автоматическая ML-эвристика категории `PUA` (*Potentially Unwanted App* — «системная утилита с расширенными правами»). Нейросеть `BitDefenderFalx` регулярно ставит такую метку любым no-root ADB-утилитам (как Shizuku, LADB и аналоги), которые сочетают три признака: локальный ADB-помощник внутри APK, разрешения `WRITE_SECURE_SETTINGS` / `DUMP` / оверлей поверх окон и защиту закрытого кода от обратной разработки (обфускация и проверка целостности прошивки). Приложение не выходит в интернет (подключение только к локальному `127.0.0.1`), не собирает данные и не трогает файлы или память игры.

Сравните отпечаток с опубликованным автором через доверенный канал. В Android SDK Build Tools выполните `apksigner verify --verbose --print-certs AstraPlay-Community-2.0.6.apk`. Проверка должна пройти успешно, число подписантов должно быть равно 1.

SHA-256 сертификата Community  
`facf658bcc23d50ffbcb78d1d00ee91d474bd734cdaf0f46d854366de47bedf4`

SHA-256 публичного ключа  
`4f6bbf74da3fb37af94bae05141a188210a1d5a01012d4267261ce57564b60bf`

При несовпадении не устанавливайте APK и не выполняйте сопряжение. Сведения об авторе и лицензиях компонентов находятся в assets/AUTHOR.txt, assets/NOTICE.txt и assets/Apache-2.0.txt внутри APK.

## Технологии

![Java](https://img.shields.io/badge/Java-11-B45309?style=flat-square&logo=openjdk&logoColor=white) ![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white) ![C](https://img.shields.io/badge/C-52468C?style=flat-square&logo=c&logoColor=white) ![Android NDK](https://img.shields.io/badge/Android_NDK-ARM64-227D58?style=flat-square&logo=android&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)

| Компонент | Технологии | Назначение |
| --- | --- | --- |
| Приложение | **Java**, Android SDK | Интерфейс, игровые профили, оверлей FPS и история сеансов |
| Системный помощник | **C++**, Android NDK, ARM64 | Применение профиля экрана и восстановление настроек |
| Беспроводное подключение | **Java**, **C**, JNI | Сопряжение с локальной службой ADB на планшете |
| Сборка и проверка | **Python**, Bash | Подготовка сборки и проверка содержимого APK |

## English Guide

**Astra Play Community** is a **no-root Genshin Impact frame generation launcher and FPS monitor** for the **REDMAGIC Astra 2 (`NP06J`, Snapdragon 8 Elite Gen 5 / SM8850P, 185 Hz OLED, Android 16)**. It manages native hardware frame interpolation (`×2` / `×3`), resolution, display refresh rate locking, and per-profile performance modes (`100 / 200 / 300 / Diablo 400`), plus a floating FPS/temperature/power overlay and local session graphs.

> [!IMPORTANT]
> Only the **global REDMAGIC Astra 2 (`NP06J`)** running **`RedMagicOS11.5.18MR1_NP06J_GB`** (Android 16, ARM64, primary user) and the global package **`com.miHoYo.GenshinImpact`** are supported. Profile switching is intentionally blocked on other firmware builds and variants (including the previous NP05J and CN *RedMagic Gaming Tablet 5 Pro*).

### Available FPS Profiles

| Target | Mode | Notes |
| --- | --- | --- |
| 60 FPS | Off | Battery-saving / native baseline |
| 120 FPS | ×2 | Smooth motion with native resolution support |
| 144 FPS | ×3 | Rock-solid daily driver (`48 × 3`, matched 1:1 to 144 Hz) |
| **165 FPS** | **×3** | **Clean, flicker-free (`55 × 3`), including native `2400 × 1504`** |
| **174 FPS** *(recommended)* | **×3** | **True clean no-root ceiling (`58 native`, ~173–174 FPS on 185 Hz, zero menu echo)** |
| 180 FPS *(experimental)* | ×3 | `60 native`: may show brief closed-menu echo due to firmware fallback |

### Why 174 FPS instead of 180 FPS? (No-root ceiling)

- On Android, **Genshin Impact natively caps at 60 FPS** in the in-game settings (`120 FPS` is official on iOS only).
- On `RedMagicOS11.5.18MR1_NP06J_GB`, the tablet's built-in hardware **`×3`** interpolation pipeline only processes input streams cleanly **below `58` integer FPS**.
  - **`55 native` (165 FPS)** and **`58 native` (~173–174 FPS)** run cleanly with **error-free hardware `×3` interpolation**.
  - Pushing **`59–60 native` (177–180 FPS)** triggers a firmware-level failure on the DSP side, causing emergency buffer-copy fallback. This is subtle during smooth open-world camera movement, but produces a visible **"closed menu echo"** after sudden scene transitions (closing menus, maps, inventory, or dialogs).
- The difference between `~173–174` and `180 FPS` is only **`~0.23 ms` per frame (~4%)**, while `58 native` delivers genuine hardware `×3` interpolation with zero visual echo and **no root / bootloader unlock required**.
- **`×4` interpolation** is not implemented in this firmware (`×2` and `×3` only), and the panel's physical maximum refresh rate is **`185 Hz`**.

### Quick Start

1. **Check compatibility:** `RedMagicOS11.5.18MR1_NP06J_GB` and `com.miHoYo.GenshinImpact`.
2. **[Download AstraPlay-Community-2.0.6.apk](https://github.com/wess-on/Astra-Play/releases/tag/v2.0.6)** and verify the SHA-256 certificate fingerprint above (`VirusTotal: 1/66`, 65/66 clean — see the note above explaining the `BitDefenderFalx` PUA heuristic for no-root ADB tools).
3. **Prepare the tablet:** Add Genshin Impact to Game Space and enable high frame rate mode. Allow notifications, background activity, and (for the FPS overlay) display over other apps.
4. **Start the helper (no root):** Either pair locally over **Wireless Debugging** on the tablet (leave the pairing dialog open and enter the 6-digit code in the Astra Play notification) or run the [USB ADB setup command](#подключение-через-usb). Turn off Wireless Debugging and disconnect the USB cable from the PC before launching profiles. Restart the helper after a reboot or app update.
5. **Play:** Choose your profile, resolution, performance mode (`100 / 200 / 300 / Diablo 400`), and native cap (`58 native` recommended). All settings restore automatically when you minimize or exit the game.

### Safety & FAQ

- **Does it modify the game or require root?** No. Astra Play never touches the game APK, memory, or network traffic — it only connects to local ADB (`127.0.0.1`) to apply standard system settings and read diagnostics.
- **No internet access:** Zero telemetry, zero analytics, zero external servers.
- **Other games & emulators:** Support for more titles — starting with **Honkai: Star Rail** and other Honkai games — plus testing on PC emulators and `×2` modes for native 90+ FPS games is planned.
- **7 UI languages:** English, Русский, Deutsch, Français, Español, 中文, 日本語.

---

© 2026 **wess (wess_on)** · [Сведения об авторе](AUTHOR.txt) · [Discord](https://discord.com/users/1378771734273982554)

Независимый проект. В этом репозитории размещены документация и выпуски приложения. Исходный код закрыт.
