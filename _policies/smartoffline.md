---
title: "1Planner (SmartOFFLINE)"
updated: "14.12.2026"
---

<p><a href="#ru" lang="ru">Русский</a> · <a href="#en" lang="en">English</a> · <a href="#es" lang="es">Español</a> · <a href="#de" lang="de">Deutsch</a> · <a href="#fr" lang="fr">Français</a></p>

<section lang="ru" id="ru">
<h2>Русский</h2>

    <p class="intro">Как приложение хранит ваши дела и какие данные используются при обращении к ИИ-помощнику.</p>
    <p class="date">Дата обновления — 14 декабря 2026 года</p>
    <div class="summary">Записи ежедневника хранятся на устройстве. При использовании помощника текст диалога и названия ваших групп передаются через сервер приложения в DeepSeek для подготовки ответа.</div>
    
    <section id="ru-scope"><h3>Приложение и ответственный за данные</h3>
      <p>Политика относится к приложению «Ежедневник» (1Planner (SmartOFFLINE)) и его сервису ИИ-помощника. Разработчик — Nikita Shlyapnikov. По вопросам обработки данных можно обратиться на <a href="mailto:shlyapnikovna@gmail.com">shlyapnikovna@gmail.com</a>.</p>
    </section>
    <section id="ru-local"><h3>Данные на устройстве</h3>
      <p>Приложение сохраняет задачи, события, описания, группы, даты, время, настройки повторения, уведомления и выбранные вложения в локальном хранилище. История общения с помощником также сохраняется на устройстве.</p>
      <p>Доступ к камере, фотографиям, файлам и уведомлениям используется для соответствующих действий по вашему выбору. Разрешениями можно управлять в настройках операционной системы. Резервное копирование устройства регулируется настройками Android, iOS и используемого сервиса резервных копий.</p>
    </section>
    <section id="ru-assistant"><h3>Обработка запросов ИИ-помощника</h3>
      <p>При отправке команды приложение передаёт серверу текст текущего диалога в пределах установленного ограничения, часовой пояс, идентификатор запроса и список идентификаторов и названий групп. Эти сведения позволяют понять даты, продолжить разговор и предложить группу для каждой задачи.</p>
      <p>Сервер передаёт DeepSeek сообщения, часовой пояс и текущую дату в инструкции, список групп и описание доступных функций. DeepSeek формирует ответ или черновики задач. Токен доступа приложения и ключ подписи устройства используются сервером для авторизации и проверки запроса.</p>
      <p>Полный список сохранённых дел и выбранные фотографии или файлы автоматически к запросу помощника не прикладываются. Если вы сами укажете персональные сведения в сообщении или названии группы, они попадут в обрабатываемый запрос.</p>
      <p>Для выполнения команды требуется обработка данных инфраструктурой сервера приложения и DeepSeek, в том числе за пределами страны пользователя. Условия обработки поставщиком API определяются его действующими соглашениями. Сведения о документах поставщика доступны на <a href="https://platform.deepseek.com/" rel="noopener noreferrer">платформе DeepSeek</a>. Сроки хранения данных у поставщика могут отличаться от сроков на сервере приложения.</p>
    </section>
    <section id="ru-technical"><h3>Авторизация и технические данные</h3>
      <p>Для работы сервиса используются идентификатор пользователя, хеш токена доступа, срок его действия, открытый ключ устройства, идентификаторы и хеши запросов, время обращения, код результата и счётчики квоты. Закрытый ключ подписи создаётся и используется на устройстве.</p>
      <p>При сетевом соединении серверная инфраструктура получает IP-адрес и технические сведения HTTP-соединения. Доступ к сетевым журналам и данным сервиса может потребоваться для диагностики ошибок и защиты от злоупотреблений.</p>
      <p>Эти данные используются для выполнения команд, проверки доступа, соблюдения лимита запросов и защиты от повторного выполнения одной команды. В текущей версии приложения отсутствуют рекламные и сторонние аналитические SDK.</p>
    </section>
    <section id="ru-retention"><h3>Сроки хранения</h3>
      <p>Локальные записи сохраняются до их удаления пользователем или удаления данных приложения. Удаление приложения не удаляет ранее созданные резервные копии операционной системы.</p>
      <p>На сервере сохраняется ответ помощника для повторной выдачи при обрыве связи. Повторное получение ответа доступно в течение 24 часов. Очистка текста более старых ответов запускается при следующих новых запросах к сервису, поэтому фактическое хранение может превышать 24 часа.</p>
      <p>Технические записи об обращениях и доступе хранятся для учёта квот и предотвращения повторного выполнения. Автоматический фиксированный срок их удаления в текущей версии сервиса не установлен. Резервные копии могут содержать данные, сохранённые до их удаления в рабочем сервисе.</p>
    </section>
    <section id="ru-choices"><h3>Управление данными и обращения</h3>
      <p>Вы можете удалять записи в приложении, управлять разрешениями устройства и пользоваться ручным вводом дел. Для запроса доступа к серверным данным, их исправления или удаления напишите разработчику. Укажите, что обращение относится к «Ежедневнику», и сведения, которые помогут найти ваше подключение. Для защиты данных может потребоваться проверка принадлежности подключения.</p>
      <p>При обращении по электронной почте обрабатываются адрес отправителя и сведения, которые вы сообщаете для ответа. Не отправляйте API-ключи, токены доступа и закрытые ключи устройства.</p>
    </section>
    <section id="ru-website"><h3>Эта страница</h3>
      <p>Страница политики не использует собственные cookies, формы, рекламные инструменты и аналитику. Хостинг сайта может обрабатывать технические данные соединения согласно своим условиям.</p>
    </section>
    <section id="ru-contact"><h3>Контакты и изменения политики</h3>
      <p>Вопросы о конфиденциальности и запросы по данным — <a href="mailto:shlyapnikovna@gmail.com">shlyapnikovna@gmail.com</a>.</p>
      <p>При изменении обработки данных разработчик обновляет эту страницу и дату редакции. Существенные изменения, требующие согласия пользователя, должны сопровождаться соответствующим запросом в приложении.</p>
    </section>
</section>

<section lang="en" id="en">
<h2>English</h2>

    <p class="intro">How the app stores your tasks and what data is used when you contact the AI assistant.</p>
    <p class="date">Last updated — December 14, 2026</p>
    <div class="summary">Planner records are stored on your device. When you use the assistant, conversation text and your group names are sent through the app server to DeepSeek to prepare a response.</div>
    
    <section id="en-scope"><h3>The app and the party responsible for your data</h3>
      <p>This policy covers the Planner app (1Planner (SmartOFFLINE)) and its AI assistant service. The developer is Nikita Shlyapnikov. For questions about data processing, contact <a href="mailto:shlyapnikovna@gmail.com">shlyapnikovna@gmail.com</a>.</p>
    </section>
    <section id="en-local"><h3>Data on your device</h3>
      <p>The app stores tasks, events, descriptions, groups, dates, times, recurrence settings, notifications and selected attachments locally. Conversation history with the assistant is also stored on your device.</p>
      <p>Access to the camera, photos, files and notifications supports the actions you choose. You can manage permissions in your operating system settings. Device backups depend on Android, iOS and your backup service settings.</p>
    </section>
    <section id="en-assistant"><h3>Processing AI assistant requests</h3>
      <p>When you send a command, the app sends the server the current conversation text within the applicable limit, your time zone, a request identifier, and a list of group identifiers and names. This information helps interpret dates, continue the conversation and suggest a group for each task.</p>
      <p>The server sends DeepSeek the messages, your time zone and the current date in its instructions, the list of groups and descriptions of available functions. DeepSeek generates a response or task drafts. The server uses the app access token and the device signing key to authorize and verify the request.</p>
      <p>Your full list of saved tasks and selected photos or files are not automatically attached to assistant requests. Personal information you include in a message or group name becomes part of the request being processed.</p>
      <p>Executing commands requires processing by the app server infrastructure and DeepSeek, including processing outside your country. The API provider processes data under its applicable agreements. Information about the provider’s documents is available on the <a href="https://platform.deepseek.com/" rel="noopener noreferrer">DeepSeek platform</a>. Its data retention periods may differ from those of the app server.</p>
    </section>
    <section id="en-technical"><h3>Authorization and technical data</h3>
      <p>The service uses a user identifier, an access token hash and expiration date, the device public key, request identifiers and hashes, request times, result codes and quota counters. The private signing key is created and used on your device.</p>
      <p>During a network connection, the server infrastructure receives your IP address and technical HTTP connection information. Access to network logs and service data may be needed to diagnose errors and prevent abuse.</p>
      <p>This data is used to execute commands, verify access, enforce request limits and prevent the same command from being executed repeatedly. The current app version contains no advertising or third-party analytics SDKs.</p>
    </section>
    <section id="en-retention"><h3>Retention periods</h3>
      <p>Local records remain until you delete them or delete the app data. Uninstalling the app does not delete backups previously created by the operating system.</p>
      <p>The server stores the assistant response so it can be returned again if a connection is interrupted. Responses can be retrieved again for 24 hours. Text from older responses is cleared when subsequent new service requests occur, so actual retention may exceed 24 hours.</p>
      <p>Technical request and access records are retained to track quotas and prevent duplicate execution. The current service version has no fixed automatic deletion period for these records. Backups may contain data saved before it was deleted from the live service.</p>
    </section>
    <section id="en-choices"><h3>Managing your data and making requests</h3>
      <p>You can delete records in the app, manage device permissions and enter tasks manually. Contact the developer to request access to, correction of or deletion of server data. Mention the Planner app and provide information that can help identify your service access. Verification of ownership may be required to protect your data.</p>
      <p>When you contact us by email, your sender address and the information you provide are processed to respond to your request. Do not send API keys, access tokens or device private keys.</p>
    </section>
    <section id="en-website"><h3>This page</h3>
      <p>This policy page uses no cookies of its own, forms, advertising tools or analytics. The website host may process technical connection data under its own terms.</p>
    </section>
    <section id="en-contact"><h3>Contact and policy changes</h3>
      <p>Privacy questions and data requests — <a href="mailto:shlyapnikovna@gmail.com">shlyapnikovna@gmail.com</a>.</p>
      <p>When data processing changes, the developer updates this page and its revision date. Material changes requiring user consent must be accompanied by an appropriate consent request in the app.</p>
    </section>
</section>

<section lang="es" id="es">
<h2>Español</h2>

    <p class="intro">Cómo guarda la aplicación tus tareas y qué datos se utilizan cuando consultas al asistente de IA.</p>
    <p class="date">Última actualización — 14 de diciembre de 2026</p>
    <div class="summary">Los registros de la agenda se guardan en tu dispositivo. Al utilizar el asistente, el texto de la conversación y los nombres de tus grupos se envían a DeepSeek a través del servidor de la aplicación para preparar una respuesta.</div>
    
    <section id="es-scope"><h3>La aplicación y el responsable de los datos</h3>
      <p>Esta política se aplica a Agenda (1Planner (SmartOFFLINE)) y a su servicio de asistente de IA. El desarrollador es Nikita Shlyapnikov. Para consultas sobre el tratamiento de datos, escribe a <a href="mailto:shlyapnikovna@gmail.com">shlyapnikovna@gmail.com</a>.</p>
    </section>
    <section id="es-local"><h3>Datos en tu dispositivo</h3>
      <p>La aplicación guarda localmente tareas, eventos, descripciones, grupos, fechas, horas, ajustes de repetición, notificaciones y archivos adjuntos seleccionados. El historial de conversaciones con el asistente también se guarda en tu dispositivo.</p>
      <p>El acceso a la cámara, las fotos, los archivos y las notificaciones permite realizar las acciones que elijas. Puedes gestionar los permisos en los ajustes del sistema operativo. Las copias de seguridad dependen de los ajustes de Android, iOS y del servicio de copias de seguridad que utilices.</p>
    </section>
    <section id="es-assistant"><h3>Tratamiento de solicitudes al asistente de IA</h3>
      <p>Al enviar una instrucción, la aplicación transmite al servidor el texto de la conversación actual dentro del límite establecido, la zona horaria, un identificador de solicitud y una lista de identificadores y nombres de grupos. Estos datos permiten interpretar fechas, continuar la conversación y proponer un grupo para cada tarea.</p>
      <p>El servidor envía a DeepSeek los mensajes, la zona horaria y la fecha actual en las instrucciones, la lista de grupos y la descripción de las funciones disponibles. DeepSeek genera una respuesta o borradores de tareas. El servidor utiliza el token de acceso de la aplicación y la clave de firma del dispositivo para autorizar y verificar la solicitud.</p>
      <p>La lista completa de tareas guardadas y las fotos o archivos seleccionados no se adjuntan automáticamente a las solicitudes del asistente. Los datos personales que incluyas en un mensaje o nombre de grupo formarán parte de la solicitud procesada.</p>
      <p>La ejecución de instrucciones requiere que la infraestructura del servidor de la aplicación y DeepSeek traten los datos, incluso fuera de tu país. El proveedor de la API trata los datos conforme a sus acuerdos vigentes. Encontrarás información sobre sus documentos en la <a href="https://platform.deepseek.com/" rel="noopener noreferrer">plataforma de DeepSeek</a>. Sus plazos de conservación pueden diferir de los del servidor de la aplicación.</p>
    </section>
    <section id="es-technical"><h3>Autorización y datos técnicos</h3>
      <p>El servicio utiliza un identificador de usuario, el hash del token de acceso y su caducidad, la clave pública del dispositivo, identificadores y hashes de solicitudes, horas de acceso, códigos de resultado y contadores de cuota. La clave privada de firma se crea y utiliza en tu dispositivo.</p>
      <p>Durante una conexión de red, la infraestructura del servidor recibe la dirección IP y datos técnicos de la conexión HTTP. Puede ser necesario acceder a los registros de red y a los datos del servicio para diagnosticar errores y prevenir abusos.</p>
      <p>Estos datos se utilizan para ejecutar instrucciones, verificar el acceso, aplicar límites de solicitudes y evitar la ejecución repetida de una misma instrucción. La versión actual de la aplicación no incluye SDK de publicidad ni de análisis de terceros.</p>
    </section>
    <section id="es-retention"><h3>Plazos de conservación</h3>
      <p>Los registros locales se conservan hasta que los elimines o borres los datos de la aplicación. Desinstalarla no elimina las copias de seguridad creadas anteriormente por el sistema operativo.</p>
      <p>El servidor guarda la respuesta del asistente para poder devolverla de nuevo si se interrumpe la conexión. La respuesta puede recuperarse durante 24 horas. El texto de respuestas antiguas se limpia cuando llegan nuevas solicitudes al servicio, por lo que la conservación real puede superar las 24 horas.</p>
      <p>Los registros técnicos de solicitudes y acceso se conservan para controlar cuotas y evitar ejecuciones duplicadas. La versión actual del servicio no establece un plazo fijo de eliminación automática de estos registros. Las copias de seguridad pueden contener datos guardados antes de su eliminación del servicio en producción.</p>
    </section>
    <section id="es-choices"><h3>Gestión de datos y solicitudes</h3>
      <p>Puedes eliminar registros en la aplicación, gestionar los permisos del dispositivo e introducir tareas manualmente. Para solicitar acceso, rectificación o eliminación de datos del servidor, escribe al desarrollador. Indica que tu consulta se refiere a Agenda y proporciona información que permita identificar tu acceso al servicio. Para proteger los datos, puede ser necesario verificar que dicho acceso te pertenece.</p>
      <p>Cuando nos escribes por correo electrónico, se tratan la dirección del remitente y los datos que proporcionas para responder. No envíes claves de API, tokens de acceso ni claves privadas del dispositivo.</p>
    </section>
    <section id="es-website"><h3>Esta página</h3>
      <p>Esta página no utiliza cookies propias, formularios, herramientas publicitarias ni análisis. El proveedor de alojamiento puede tratar datos técnicos de conexión conforme a sus propias condiciones.</p>
    </section>
    <section id="es-contact"><h3>Contacto y cambios en la política</h3>
      <p>Consultas de privacidad y solicitudes sobre datos — <a href="mailto:shlyapnikovna@gmail.com">shlyapnikovna@gmail.com</a>.</p>
      <p>Si cambia el tratamiento de datos, el desarrollador actualizará esta página y la fecha de revisión. Los cambios sustanciales que requieran consentimiento deben ir acompañados de la correspondiente solicitud en la aplicación.</p>
    </section>
</section>

<section lang="de" id="de">
<h2>Deutsch</h2>

    <p class="intro">Wie die App deine Aufgaben speichert und welche Daten bei Anfragen an den KI-Assistenten verarbeitet werden.</p>
    <p class="date">Zuletzt aktualisiert — 14. Dezember 2026</p>
    <div class="summary">Die Einträge des Terminplaners werden auf deinem Gerät gespeichert. Wenn du den Assistenten nutzt, werden der Gesprächstext und die Namen deiner Gruppen über den App-Server an DeepSeek gesendet, um eine Antwort zu erstellen.</div>
    
    <section id="de-scope"><h3>Die App und der Verantwortliche</h3>
      <p>Diese Erklärung gilt für die App Terminplaner (1Planner (SmartOFFLINE)) und ihren KI-Assistenten. Entwickler ist Nikita Shlyapnikov. Bei Fragen zur Datenverarbeitung erreichst du uns unter <a href="mailto:shlyapnikovna@gmail.com">shlyapnikovna@gmail.com</a>.</p>
    </section>
    <section id="de-local"><h3>Daten auf deinem Gerät</h3>
      <p>Die App speichert Aufgaben, Termine, Beschreibungen, Gruppen, Datums- und Zeitangaben, Wiederholungseinstellungen, Benachrichtigungen und ausgewählte Anhänge lokal. Auch der Gesprächsverlauf mit dem Assistenten wird auf deinem Gerät gespeichert.</p>
      <p>Der Zugriff auf Kamera, Fotos, Dateien und Benachrichtigungen dient den von dir gewählten Aktionen. Berechtigungen kannst du in den Einstellungen des Betriebssystems verwalten. Gerätesicherungen richten sich nach den Einstellungen von Android, iOS und dem verwendeten Sicherungsdienst.</p>
    </section>
    <section id="de-assistant"><h3>Verarbeitung von Anfragen an den KI-Assistenten</h3>
      <p>Beim Senden eines Befehls übermittelt die App den aktuellen Gesprächstext innerhalb des festgelegten Umfangs, die Zeitzone, eine Anfragekennung und eine Liste der Gruppenkennungen und Gruppennamen an den Server. Diese Angaben helfen, Datumsangaben zu verstehen, das Gespräch fortzusetzen und für jede Aufgabe eine Gruppe vorzuschlagen.</p>
      <p>Der Server übermittelt DeepSeek die Nachrichten, die Zeitzone und das aktuelle Datum in den Anweisungen, die Gruppenliste und Beschreibungen der verfügbaren Funktionen. DeepSeek erstellt eine Antwort oder Aufgabenentwürfe. Der Server verwendet das Zugriffstoken der App und den Signaturschlüssel des Geräts zur Autorisierung und Prüfung der Anfrage.</p>
      <p>Die vollständige Liste gespeicherter Aufgaben sowie ausgewählte Fotos oder Dateien werden Anfragen an den Assistenten nicht automatisch beigefügt. Personenbezogene Angaben, die du selbst in Nachrichten oder Gruppennamen einträgst, werden Bestandteil der verarbeiteten Anfrage.</p>
      <p>Die Ausführung eines Befehls erfordert eine Verarbeitung durch die Serverinfrastruktur der App und DeepSeek, auch außerhalb deines Landes. Für den API-Anbieter gelten dessen jeweilige Vereinbarungen. Informationen zu seinen Dokumenten findest du auf der <a href="https://platform.deepseek.com/" rel="noopener noreferrer">DeepSeek-Plattform</a>. Seine Speicherfristen können von denen des App-Servers abweichen.</p>
    </section>
    <section id="de-technical"><h3>Autorisierung und technische Daten</h3>
      <p>Der Dienst verwendet eine Nutzerkennung, den Hash des Zugriffstokens und dessen Ablaufdatum, den öffentlichen Geräteschlüssel, Anfragekennungen und Hashes, Zugriffszeiten, Ergebniscodes und Kontingentzähler. Der private Signaturschlüssel wird auf deinem Gerät erstellt und verwendet.</p>
      <p>Bei einer Netzwerkverbindung erhält die Serverinfrastruktur die IP-Adresse und technische Angaben zur HTTP-Verbindung. Der Zugriff auf Netzwerkprotokolle und Dienstdaten kann zur Fehlerdiagnose und zum Schutz vor Missbrauch erforderlich sein.</p>
      <p>Diese Daten dienen der Ausführung von Befehlen, der Zugriffsprüfung, der Einhaltung von Anfragelimits und der Vermeidung mehrfacher Ausführung desselben Befehls. Die aktuelle App-Version enthält keine Werbe-SDKs oder Analyse-SDKs von Drittanbietern.</p>
    </section>
    <section id="de-retention"><h3>Speicherfristen</h3>
      <p>Lokale Einträge bleiben gespeichert, bis du sie oder die App-Daten löschst. Durch die Deinstallation der App werden zuvor erstellte Sicherungen des Betriebssystems nicht gelöscht.</p>
      <p>Der Server speichert die Antwort des Assistenten, damit sie bei einer Verbindungsunterbrechung erneut ausgegeben werden kann. Der erneute Abruf ist 24 Stunden lang möglich. Der Text älterer Antworten wird bei nachfolgenden neuen Anfragen an den Dienst bereinigt. Die tatsächliche Speicherdauer kann daher 24 Stunden überschreiten.</p>
      <p>Technische Anfrage- und Zugriffsaufzeichnungen werden zur Kontingentverwaltung und zur Vermeidung doppelter Ausführung gespeichert. Die aktuelle Dienstversion sieht dafür keine feste automatische Löschfrist vor. Sicherungen können Daten enthalten, die vor ihrer Löschung im laufenden Dienst gespeichert wurden.</p>
    </section>
    <section id="de-choices"><h3>Daten verwalten und Anfragen stellen</h3>
      <p>Du kannst Einträge in der App löschen, Geräteberechtigungen verwalten und Aufgaben manuell eingeben. Für Auskunft, Berichtigung oder Löschung von Serverdaten schreibe dem Entwickler. Nenne den Terminplaner und Angaben, die helfen, deinen Dienstzugang zuzuordnen. Zum Schutz deiner Daten kann eine Prüfung erforderlich sein, ob dieser Zugang dir gehört.</p>
      <p>Bei einer Kontaktaufnahme per E-Mail werden die Absenderadresse und deine Angaben verarbeitet, um zu antworten. Sende keine API-Schlüssel, Zugriffstoken oder privaten Geräteschlüssel.</p>
    </section>
    <section id="de-website"><h3>Diese Seite</h3>
      <p>Diese Seite verwendet keine eigenen Cookies, Formulare, Werbeinstrumente oder Analysewerkzeuge. Der Hosting-Anbieter kann technische Verbindungsdaten nach seinen eigenen Bedingungen verarbeiten.</p>
    </section>
    <section id="de-contact"><h3>Kontakt und Änderungen</h3>
      <p>Fragen zum Datenschutz und Anfragen zu Daten — <a href="mailto:shlyapnikovna@gmail.com">shlyapnikovna@gmail.com</a>.</p>
      <p>Bei Änderungen der Datenverarbeitung aktualisiert der Entwickler diese Seite und das Änderungsdatum. Wesentliche Änderungen, die eine Einwilligung erfordern, müssen mit einer entsprechenden Einwilligungsabfrage in der App verbunden werden.</p>
    </section>
</section>

<section lang="fr" id="fr">
<h2>Français</h2>

    <p class="intro">Comment l’application conserve vos tâches et quelles données sont utilisées lorsque vous interrogez l’assistant IA.</p>
    <p class="date">Dernière mise à jour — 14 décembre 2026</p>
    <div class="summary">Les entrées de l’agenda sont enregistrées sur votre appareil. Lorsque vous utilisez l’assistant, le texte de la conversation et les noms de vos groupes sont transmis à DeepSeek via le serveur de l’application pour préparer une réponse.</div>
    
    <section id="fr-scope"><h3>L’application et le responsable des données</h3>
      <p>Cette politique concerne l’application Agenda (1Planner (SmartOFFLINE)) et son service d’assistant IA. Le développeur est Nikita Shlyapnikov. Pour toute question sur le traitement des données, écrivez à <a href="mailto:shlyapnikovna@gmail.com">shlyapnikovna@gmail.com</a>.</p>
    </section>
    <section id="fr-local"><h3>Données sur votre appareil</h3>
      <p>L’application conserve localement les tâches, événements, descriptions, groupes, dates, heures, paramètres de répétition, notifications et pièces jointes sélectionnées. L’historique des conversations avec l’assistant est également enregistré sur votre appareil.</p>
      <p>L’accès à l’appareil photo, aux photos, aux fichiers et aux notifications permet d’effectuer les actions que vous choisissez. Vous pouvez gérer les autorisations dans les réglages du système d’exploitation. Les sauvegardes dépendent des réglages d’Android, d’iOS et du service de sauvegarde utilisé.</p>
    </section>
    <section id="fr-assistant"><h3>Traitement des demandes à l’assistant IA</h3>
      <p>Lorsque vous envoyez une commande, l’application transmet au serveur le texte de la conversation en cours dans la limite prévue, le fuseau horaire, un identifiant de demande et la liste des identifiants et noms de groupes. Ces informations permettent d’interpréter les dates, de poursuivre la conversation et de proposer un groupe pour chaque tâche.</p>
      <p>Le serveur transmet à DeepSeek les messages, le fuseau horaire et la date du jour dans les instructions, la liste des groupes et la description des fonctions disponibles. DeepSeek génère une réponse ou des brouillons de tâches. Le serveur utilise le jeton d’accès de l’application et la clé de signature de l’appareil pour autoriser et vérifier la demande.</p>
      <p>La liste complète des tâches enregistrées et les photos ou fichiers sélectionnés ne sont pas joints automatiquement aux demandes de l’assistant. Les informations personnelles que vous saisissez dans un message ou un nom de groupe font partie de la demande traitée.</p>
      <p>L’exécution d’une commande nécessite un traitement par l’infrastructure du serveur de l’application et par DeepSeek, y compris en dehors de votre pays. Le fournisseur de l’API traite les données selon ses accords en vigueur. Des informations sur ses documents sont disponibles sur la <a href="https://platform.deepseek.com/" rel="noopener noreferrer">plateforme DeepSeek</a>. Ses durées de conservation peuvent différer de celles du serveur de l’application.</p>
    </section>
    <section id="fr-technical"><h3>Autorisation et données techniques</h3>
      <p>Le service utilise un identifiant utilisateur, l’empreinte du jeton d’accès et sa date d’expiration, la clé publique de l’appareil, les identifiants et empreintes des demandes, les heures d’accès, les codes de résultat et les compteurs de quota. La clé privée de signature est créée et utilisée sur votre appareil.</p>
      <p>Lors d’une connexion réseau, l’infrastructure du serveur reçoit l’adresse IP et des informations techniques sur la connexion HTTP. L’accès aux journaux réseau et aux données du service peut être nécessaire pour diagnostiquer les erreurs et prévenir les abus.</p>
      <p>Ces données servent à exécuter les commandes, vérifier l’accès, appliquer les limites de demandes et empêcher l’exécution répétée d’une même commande. La version actuelle de l’application ne contient aucun SDK publicitaire ni SDK d’analyse tiers.</p>
    </section>
    <section id="fr-retention"><h3>Durées de conservation</h3>
      <p>Les entrées locales sont conservées jusqu’à leur suppression par vos soins ou à la suppression des données de l’application. La désinstallation de l’application ne supprime pas les sauvegardes précédemment créées par le système d’exploitation.</p>
      <p>Le serveur conserve la réponse de l’assistant afin de pouvoir la renvoyer en cas d’interruption de la connexion. Une réponse peut être récupérée pendant 24 heures. Le texte des anciennes réponses est effacé lors de nouvelles demandes ultérieures au service. La conservation effective peut donc dépasser 24 heures.</p>
      <p>Les enregistrements techniques des demandes et des accès sont conservés pour suivre les quotas et éviter les exécutions en double. La version actuelle du service ne prévoit pas de délai fixe de suppression automatique pour ces enregistrements. Les sauvegardes peuvent contenir des données enregistrées avant leur suppression du service en production.</p>
    </section>
    <section id="fr-choices"><h3>Gestion des données et demandes</h3>
      <p>Vous pouvez supprimer des entrées dans l’application, gérer les autorisations de l’appareil et saisir des tâches manuellement. Pour demander l’accès aux données du serveur, leur rectification ou leur suppression, contactez le développeur. Précisez que votre demande concerne Agenda et fournissez les informations permettant d’identifier votre accès au service. Une vérification de la titularité de cet accès peut être nécessaire pour protéger vos données.</p>
      <p>Lorsque vous nous contactez par e-mail, l’adresse de l’expéditeur et les informations fournies sont traitées pour répondre à votre demande. N’envoyez pas de clés d’API, de jetons d’accès ni de clés privées de l’appareil.</p>
    </section>
    <section id="fr-website"><h3>Cette page</h3>
      <p>Cette page n’utilise aucun cookie propre, formulaire, outil publicitaire ou outil d’analyse. L’hébergeur peut traiter les données techniques de connexion selon ses propres conditions.</p>
    </section>
    <section id="fr-contact"><h3>Contact et modifications de la politique</h3>
      <p>Questions de confidentialité et demandes relatives aux données — <a href="mailto:shlyapnikovna@gmail.com">shlyapnikovna@gmail.com</a>.</p>
      <p>En cas de modification du traitement des données, le développeur met à jour cette page et sa date de révision. Les changements importants nécessitant votre consentement doivent être accompagnés d’une demande de consentement appropriée dans l’application.</p>
    </section>
</section>
