**Примечание**: Представленная информация является неполной и неточной. Её должны заполнять люди, которые действительно разбираются во всём этом.

## server.conf

Файл _server.conf_ используется серверным ПО MiNET для настройки поведения сервера. Базовым элементом, содержащимся в файле конфигурации, является параметр. У каждого параметра есть название и значение, разделенным знаком равенства (=). Название параметра отображается слева от знака равенства. Знак решётки (#) обозначает комментарий. Конфигурационный файл игнорирует пустые строки и строки с комментариями.

<table>
  <tbody>
    <tr>
      <th>Конфигурация</th>
      <th>Значение</th>
      <th>По умолчанию</th>
      <th>Описание</th>
    </tr>
    <tr>
      <td>ip</td>
      <td>IP-адрес</td>
      <td>0.0.0.0</td>
      <td>IP-адрес сервера.</td>
    </tr>
    <tr>
      <td>port</td>
      <td>Число (1 - 65535)</td>
      <td>19132</td>
      <td>Порт сервера.</td>
    </tr>
    <tr>
      <td>MaxNumberOfPlayers</td>
      <td>Число (0 - 2147483647)</td>
      <td>1000</td>
      <td>Максимальное количество игроков, которые могут зайти на сервер.</td>
    </tr>
    <tr>
      <td>MaxNumberOfConcurrentConnects</td>
      <td>Число</td>
      <td>1</td>
      <td>Максимальное количество одновременных подключений.</td>
    </tr>
    <tr>
      <td>InactivityTimeout</td>
      <td>Число</td>
      <td>8500</td>
      <td>Тайм-аут бездействия в секундах.</td>
    </tr>
    <tr>
      <td>UseEncryption</td>
      <td>true / false</td>
      <td>false</td>
      <td>Включить / выключить шифрование трафика.</td>
    </tr>
    <tr>
      <td>UseEncryptionForAll</td>
      <td>true / false</td>
      <td>false</td>
      <td>Если true, принудительное шифрование для всех игроков. Если false, включает шифрование только для пользователей Xbox Live.</td>
    </tr>
    <tr>
      <td>ForceOrderingForAll</td>
      <td>true / false</td>
      <td>false</td>
      <td>Принудительный заказ для всех. (?)</td>
    </tr>
    <tr>
      <td>MinWorkerThreads</td>
      <td>Числовое значение</td>
      <td>-1</td>
      <td>Минимальное количество рабочих потоков.</td>
    </tr>
    <tr>
      <td>MinCompletionPortThreads</td>
      <td>Числовое значение</td>
      <td>-1</td>
      <td>Минимальное количество потоков порта завершения.</td>
    </tr>
    <tr>
      <td>EnableStatistics</td>
      <td>true / false</td>
      <td>true</td>
      <td>Включить / выключить сбор статистики.</td>
    </tr>
    <tr>
      <td>motd</td>
      <td>Текстовое значение</td>
      <td>MiNET: MCPE Server</td>
      <td>Описание сервера, отображаемое при подключении к списку серверов.</td>
    </tr>
    <tr>
      <td>motd-2nd</td>
      <td>Текстовое значение</td>
      <td>MiNET</td>
      <td>Второе описание сервера. Отображается ниже, чем первый MOTD.</td>
    </tr>
    <tr>
      <td>WorldProvider</td>
      <td>
        Список:
        <ul>
          <li>anvil, flat or flatland</li>
          <li>cool</li>
          <li>experimental</li>
        </ul>
      </td>
      <td>anvil</td>
      <td>Провайдер мира, который будет использоваться. (где MCRegion?)</td>
    </tr>
    <tr>
      <td>ViewDistance</td>
      <td>Числовое значение</td>
      <td>11</td>
      <td>Расстояние видения игрока, рассчитанное в блоках.</td>
    </tr>
    <tr>
      <td>MaxViewDistance</td>
      <td>Числовое значение</td>
      <td>22</td>
      <td>Максимальное расстояние видения игрока, рассчитанное в блоках.</td>
    </tr>
    <tr>
      <td>MoveRenderDistance</td>
      <td>Числовое значение</td>
      <td>1</td>
      <td>Перемещение расстояние рендеринга, рассчитанное в блоках.</td>
    </tr>
    <tr>
      <td>GameMode</td>
      <td>
        Список:
        <ul>
          <li>Survival</li>
          <li>Creative</li>
          <li>Adventure</li>
          <li>Spectator</li>
        </ul>
      </td>
      <td>Survival</td>
      <td>Режим игры для игроков по умолчанию.</td>
    </tr>
    <tr>
      <td>Difficulty</td>
      <td>
        Список:
        <ul>
          <li>Easy</li>
          <li>Normal</li>
          <li>Hard</li>
          <li>Peaceful</li>
        </ul>
      </td>
      <td>Peaceful</td>
      <td>Сложность игры по умолчанию.</td>
    </tr>
    <tr>
      <td>PCWorldFolder</td>
      <td>Текстовое значение</td>
      <td>World</td>
      <td>Расположение мира Anvil (провайдер миров). Путь может быть относительным или абсолютным.</td>
    </tr>
    <tr>
      <td>PCWaterOffset</td>
      <td>Числовое значение</td>
      <td>0</td>
      <td>Смещение воды PC, рассчитываемое в блоках. (?)</td>
    </tr>
    <tr>
      <td>EnableCommands</td>
      <td>true / false</td>
      <td>false</td>
      <td>Показывать игрокам команды сервера или же нет.</td>
    </tr>
    <tr>
      <td>PluginDirectory</td>
      <td>Текстовое значение</td>
      <td></td>
      <td>В каталоге, из которого загружаются плагины, может быть несколько папок, для разделения которых используется точка с запятой.</td>
    </tr>
    <tr>
      <td>PluginDisabled</td>
      <td>true / false</td>
      <td>false</td>
      <td>Если установить значение true, то плагины будут выключены.</td>
    </tr>
    <tr>
      <td><i>PluginName</i>.Enabled</td>
      <td>true / false</td>
      <td>true</td>
      <td>Включить / отключить плагин.</td>
    </tr>
    <tr>
      <td>CalculateLights</td>
      <td>true / false</td>
      <td>false</td>
      <td>Если установить значение true, то MiNET будет выполнять расчеты света для миров (anvil).</td>
    </tr>
    <tr>
      <td>CheckForSafeSpawn</td>
      <td>true / false</td>
      <td>false</td>
      <td>Если установить значение true, то MiNET будет следить за тем, чтобы игроки не появлялись внутри блоков.</td>
    </tr>
    <tr>
      <td>EnableBlockTicking</td>
      <td>true / false</td>
      <td>false</td>
      <td>Включить / выключить тиканье блоков (опадание листы и т.д.)</td>
    </tr>
  </tbody>
</table>