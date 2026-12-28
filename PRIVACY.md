# SkipMint — Privacy Policy / Политика приватности
Updated: 2026-12-28.

## English

### Scope and operator

SkipMint (previously White AdBlock) is an independent Chrome extension maintained by the developer at https://github.com/Mintbytee/SkipMint. Its sole purpose is to reduce advertising interruptions on supported YouTube pages, including optional sponsor-segment skipping. It does not require sign-in, contain paid features, or maintain a developer-operated analytics or user-data collection server.

### What the extension handles locally

On www.youtube.com, m.youtube.com and www.youtube-nocookie.com the extension matches configured ad requests, processes relevant page elements and supported player/listing response data to filter separate ad elements, and observes the current video URL/ID, playback position, ad state and relevant playback-control events for the enabled skip features. This may include website content and current browsing activity. It does not maintain a chronological browsing history, record keystrokes, or track browsing on unrelated websites. Ordinary YouTube content and player access restrictions are not intentionally modified.

The extension stores local preferences (ad blocking, network filtering, sponsor skipping and separate notification visibility) the version of the user's consent, and user-added channel exceptions in chrome.storage.local. A saved exception contains a stable public channel ID, public title, canonical channel URL and a verified public avatar URL if available. The original pasted link is used to resolve its target; the saved exception is the canonical channel record rather than a copy of unrelated query parameters from the pasted link.

The extension does not intentionally request or collect a user’s name, email, telephone number, account credentials, payment or health information, personal messages, device identifiers or precise location. Public creator names and avatars in channel exceptions are website information, not an account profile of the extension user. The extension does not collect or sell analytics or advertising profiles.

### Network requests and recipients

SponsorBlock: when sponsor skipping is enabled, the extension requests public timestamps from https://sponsor.ajay.app/api/skipSegments using the full current YouTube video ID, requested segment categories (sponsor and selfpromo), action type (skip), and standard request/client metadata. It neither creates a SponsorBlock account or user identifier nor submits segments, votes, skip counts or playback progress to that service. Unlike SponsorBlock’s own extension, this implementation uses a direct video-ID query; the query must not be described as hash-prefix anonymous. SponsorBlock and its infrastructure can receive standard network information such as the connecting IP address and process it under their own policy: https://gist.github.com/ajayyy/aa9f8ded2b573d4f73a3ffa0ef74f796.

YouTube/Google: when you add a channel or video link, or when sponsor skipping is enabled and a nonempty exception list requires verifying the current author, the extension requests public YouTube HTML metadata for the normalized channel or exact video ID. These metadata requests omit credentials, reject redirects and do not download audio/video. Public channel metadata is used to match the stable channel ID, name and avatar; an unknown author is not guessed. Public avatar images may be loaded from approved YouTube image CDN hosts when the exception list is displayed. The CDN receives the normal image request and its associated network metadata. YouTube/Google processes these requests under its own privacy policy: https://policies.google.com/privacy.

The extension developer does not operate a data-collection backend or receive these network logs. Third-party services and intermediaries may receive and process ordinary connection data independently, including IP addresses; their logging and retention are governed by their policies. The saved exception list is not uploaded as a list to SponsorBlock or another service. No information is sent for personalized advertising, unrelated analytics, profile building, data brokerage or credit decisions.

### Choices, retention and deletion

You can decline initial consent or withdraw it in settings, which pauses the extension's data processing. Saved preferences and exception records remain local until removed or cleared. You can turn off ad blocking, its network filter, SponsorBlock or either notification type independently, and remove saved channel exceptions. Turning off SponsorBlock stops its future timestamp lookups and author verification for that feature. Author lookups made when adding an exception occur only as part of that add action. When the author cannot be verified with a nonempty exception list, automatic sponsor skipping stays disabled while available timeline markers remain.

Persistent settings and channel records remain in the browser’s extension storage until changed, removed, cleared, or the extension is uninstalled. The implementation also uses temporary page/service-worker memory to cache current video segment results and verified channel lookups (channel lookups are reused for approximately 30 minutes while available). These caches are not a saved chronological browsing history and are discarded with their applicable context. The extension cannot delete logs held independently by third-party services; refer to their policies for data requests.

The extension uses HTTPS for its metadata, segment and approved avatar connections. Persistent data is stored using the browser’s local extension storage; the extension does not implement its own separate encryption layer. Keep your browser profile and device protected.

### Permissions and remote code

storage: retain local preferences and channel exceptions. declarativeNetRequest: match and block configured advertising requests originating from the supported YouTube sites. scripting: conditionally register the packaged player/listing ad-data filter at document start on specifically permitted YouTube hosts. YouTube host access supports the local content scripts, ad and sponsor controls and public metadata lookups. The SponsorBlock host permission is used for timestamp requests. The extension packages its executable JavaScript and does not download or execute remotely supplied code; public HTML, JSON and images are data, not executable extension code.

### Consent and changes

Before the extension starts its disclosed data processing, it presents a prominent explanation and requires an affirmative action. A new activation enables only base ad filtering (respecting previously saved ad preferences); SponsorBlock is off until the user separately enables it and confirms the disclosure about sending the full current video ID. Previously valid SponsorBlock opt-ins are retained. Declining or withdrawing consent pauses processing; existing ordinary preferences are not silently reset. You may enable SponsorBlock later through its separate choice, or disable it again. A changed consent version requires an updated choice from existing users before activation.

### Limited Use

SkipMint uses and transfers user data only to provide the disclosed ad-filtering and optional sponsor-skipping features. It does not sell user data, use it for unrelated purposes or targeted advertising, or use it for creditworthiness or lending. SkipMint’s use of user data adheres to the Chrome Web Store User Data Policy, including its Limited Use requirements.

### Contact and external links

For extension support, corrections or privacy questions, open an issue at https://github.com/Mintbytee/SkipMint/issues. Avoid posting private information in a public issue. The support link opens GitHub only when activated; GitHub handles those interactions under its own policies.

Optional support: the Patreon link (https://www.patreon.com/cw/Mintbyte) opens an external page only when you choose it, using a fixed URL without a referrer. SkipMint neither embeds Patreon nor sends viewing IDs, settings or browsing data to it, and it does not handle payment or account information. Patreon processes information provided on its own site, and the creator may receive supporter information independently of this extension under Patreon’s policy (https://privacy.patreon.com/policies/en/?name=patreon-privacy-policy). Donations are voluntary and do not unlock or change any extension feature or access to SponsorBlock data.

SponsorBlock segment data is provided by https://sponsor.ajay.app/ under CC BY-NC-SA 4.0 (https://creativecommons.org/licenses/by-nc-sa/4.0/), unless separately permitted. YouTube is a trademark of Google LLC. SkipMint is independent and is not affiliated with or endorsed by Google, YouTube or SponsorBlock.

## Русский

### Назначение и разработчик

SkipMint (ранее White AdBlock) — независимое расширение Chrome, разработчик: https://github.com/Mintbytee/SkipMint. Его единственная цель — уменьшать рекламные прерывания на поддерживаемых страницах YouTube, включая дополнительный пропуск спонсорских вставок. Расширение не требует входа в аккаунт, не содержит платных функций и не использует собственный сервер для сбора пользовательских данных или аналитики.

### Какие данные обрабатываются локально

На www.youtube.com, m.youtube.com и www.youtube-nocookie.com расширение сопоставляет настроенные правила рекламных запросов, обрабатывает нужные элементы страницы и ответы плеера/списков для фильтрации отдельных рекламных данных, а также адрес/ID текущего ролика, положение воспроизведения, состояние рекламы и связанные события управления для включённых функций пропуска. Это может включать контент сайта и текущую активность просмотра. Расширение не ведёт хронологический журнал истории просмотров, не записывает нажатия клавиш и не отслеживает действия на посторонних сайтах. Обычный контент YouTube и ограничения доступа плеера намеренно не изменяются.

В chrome.storage.local сохраняются локальные настройки (блокировка рекламы, сетевой фильтр, SponsorBlock, показ уведомлений каждого типа) версия согласия пользователя и добавленные пользователем исключения каналов. Для исключения сохраняются стабильный публичный ID канала, публичное название, каноническая ссылка и проверенный публичный URL аватара при наличии. Вставленная ссылка используется для определения целевого канала; вместо исходных необязательных параметров ссылки сохраняется каноническая запись о канале.

Расширение не запрашивает и намеренно не собирает имя, email, телефон, учётные данные пользователя, платёжные или медицинские сведения, личные сообщения, идентификаторы устройств или точную геолокацию. Публичные имена и аватары авторов каналов — информация сайта, а не профиль аккаунта пользователя расширения. Расширение не собирает аналитические данные и не формирует рекламные профили для продажи.

### Сетевые запросы и получатели

SponsorBlock: когда включён пропуск спонсорских вставок, расширение запрашивает публичные отметки по адресу https://sponsor.ajay.app/api/skipSegments. Передаются полный ID текущего ролика YouTube, категории запрашиваемых сегментов (sponsor и selfpromo), тип действия (skip) и стандартные сведения о сетевом запросе/клиенте. Расширение не создаёт аккаунт или ID пользователя SponsorBlock и не отправляет сегменты, голоса, счётчики пропусков или прогресс воспроизведения этому сервису. В отличие от собственного расширения SponsorBlock, здесь используется прямой запрос по ID ролика; его нельзя описывать как анонимный запрос по префиксу хеша. SponsorBlock и его инфраструктура могут получать стандартные сетевые сведения, включая IP подключения, согласно своей политике: https://gist.github.com/ajayyy/aa9f8ded2b573d4f73a3ffa0ef74f796.

YouTube/Google: при добавлении пользователем ссылки на канал или ролик, а также при включённом SponsorBlock и непустом списке исключений, когда необходимо проверить автора текущего ролика, расширение запрашивает публичные HTML-метаданные YouTube по нормализованной ссылке канала или точному ID ролика. Эти запросы не отправляют учётные данные, не следуют перенаправлениям и не скачивают аудио/видео. Метаданные нужны для проверки стабильного ID канала, названия и аватара; при неизвестном авторе его личность не угадывается. При отображении списка исключений проверенный публичный аватар может загружаться с разрешённого CDN YouTube; CDN получает обычный запрос изображения и сетевые сведения о нём. YouTube/Google обрабатывает эти запросы по собственной политике: https://policies.google.com/privacy.

Разработчик расширения не управляет сервером сбора данных и не получает эти сетевые журналы. Сторонние сервисы и посредники могут независимо получать и обрабатывать обычные сведения о соединении, включая IP-адрес; их хранение и использование регулируются собственными политиками. Сохранённый список исключений не загружается целиком в SponsorBlock или другой сервис. Данные не передаются для персонализированной рекламы, сторонней аналитики, профилирования, продажи данных либо решений о кредитовании.

### Настройки, сроки хранения и удаление

Пользователь может отказаться при первом запуске или отозвать согласие в настройках: обработка расширением прекращается, а сохранённые настройки и исключения остаются локально до удаления или очистки. Также можно независимо отключить блокировку рекламы, сетевой фильтр, SponsorBlock и уведомления каждого типа, а также удалять сохранённые исключения каналов. Отключение SponsorBlock прекращает будущие запросы отметок и проверку авторов, необходимых для этой функции. Метаданные при добавлении нового исключения запрашиваются в рамках соответствующего действия. При непустом списке исключений и недостоверном авторе автопропуск остаётся выключенным, а доступные отметки на таймлайне сохраняются.

Настройки и сохранённые исключения хранятся в локальном хранилище браузера, пока пользователь не изменит или не удалит их, не очистит данные расширения либо не удалит расширение. Результаты поиска сегментов текущих роликов и подтверждённых каналов также могут временно кешироваться в памяти страницы/фонового процесса (данные каналов повторно используются около 30 минут, пока доступны). Это не сохранённый хронологический журнал просмотра; временный кеш удаляется при уничтожении соответствующего контекста. Расширение не может удалить журналы, которые независимо хранят сторонние сервисы; для таких запросов обращайтесь к их политикам.

Для получения метаданных, сегментов и разрешённых аватаров используются HTTPS-соединения. Постоянные данные сохраняются в локальном хранилище браузера; у расширения нет отдельного собственного слоя шифрования. Защищайте профиль браузера и устройство.

### Разрешения и удалённый код

storage: хранение настроек и исключений каналов. declarativeNetRequest: сопоставление и блокировка настроенных рекламных запросов с поддерживаемых сайтов YouTube. scripting: условная регистрация встроенного скрипта фильтрации рекламных данных плеера/списков при начале загрузки страницы только на разрешённых доменах YouTube. Доступ к доменам YouTube необходим для локальных скриптов, управления пропуском и получения общедоступных метаданных. Разрешение для SponsorBlock используется для запроса отметок. Исполняемый JavaScript поставляется внутри расширения; удалённый код не загружается и не выполняется. Публичные HTML, JSON и изображения обрабатываются как данные, а не исполняемый код.

### Согласие и изменения

До начала раскрытой обработки расширение показывает заметное объяснение и требует явного подтверждения. При новой активации запускается только базовая блокировка рекламы (с учётом сохранённых настроек рекламы); SponsorBlock выключен, пока пользователь отдельно не включит его и не подтвердит объяснение передачи полного ID текущего ролика. Ранее действующее согласие на SponsorBlock сохраняется. Отказ или отзыв согласия приостанавливает обработку, ранее сохранённые обычные настройки не сбрасываются скрыто. Пользователь может включить SponsorBlock позднее через отдельное подтверждение или снова отключить его. При изменении версии согласия действующим пользователям предлагается обновлённый выбор до активации.

### Limited Use — ограниченное использование

SkipMint использует и передаёт пользовательские данные только для предоставления описанных функций блокировки рекламы и дополнительного пропуска спонсорских вставок. Расширение не продаёт данные, не использует их для несвязанных целей или таргетированной рекламы, оценки кредитоспособности либо кредитования. Использование пользовательских данных SkipMint соответствует Chrome Web Store User Data Policy, включая требования Limited Use.

### Контакты и сторонние ссылки

Для поддержки, исправления данных или вопросов приватности откройте Issue: https://github.com/Mintbytee/SkipMint/issues. Не публикуйте личные сведения в открытом Issue. Ссылка поддержки открывает GitHub только по действию пользователя; GitHub обрабатывает эти взаимодействия согласно своей политике.

Добровольная поддержка: ссылка Patreon (https://www.patreon.com/cw/Mintbyte) открывает стороннюю страницу только по действию пользователя, по фиксированному адресу без реферера. SkipMint не встраивает Patreon, не передаёт ему ID просмотренных роликов, настройки или данные просмотра и не обрабатывает платёжные или учётные сведения. Patreon обрабатывает сведения на своём сайте; автор может получать данные о поддержавших его пользователях отдельно от расширения согласно политике Patreon (https://privacy.patreon.com/policies/en/?name=patreon-privacy-policy). Поддержка добровольна и не открывает дополнительные функции расширения или доступ к данным SponsorBlock.

Данные спонсорских сегментов предоставляются https://sponsor.ajay.app/ по лицензии CC BY-NC-SA 4.0 (https://creativecommons.org/licenses/by-nc-sa/4.0/), если нет отдельного разрешения. YouTube — товарный знак Google LLC. SkipMint — независимое расширение, не связанное с Google, YouTube или SponsorBlock и не одобренное ими.
