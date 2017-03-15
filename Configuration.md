**Note**: This information is _incomplete_ and _inaccurate_. It should be completed by people who actually understand all of these configurations.

# server.conf
The _server.conf_ file is used by MiNET to configure how the server will behave.
The basic element contained in the configuration file is the key. Every key has a name and a value, delimited by an equals sign (=). The name appears to the left of the equals sign.
Using a number sign (#) at the beginning of a line indicate a comment. Comment lines are ignored.
Blank lines are also ignored.
<table>
  <tbody>
    <tr>
      <th>Configuration</th>
      <th>Value</th>
      <th>Default</th>
      <th>Description</th>
    </tr>
    <tr>
      <td>ip</td>
      <td>An IP address</td>
      <td>0.0.0.0</td>
      <td>The server IP address.</td>
    </tr>
    <tr>
      <td>port</td>
      <td>A numeric value</td>
      <td>19132</td>
      <td>The server port.</td>
    </tr>
    <tr>
      <td>ForwardAllPlayers</td>
      <td>
        A Boolean value
        <ul>
          <li>true</li>
          <li>false</li>
        </ul>
      </td>
      <td>true</td>
      <td>Forward all players. **DEPRECATED**</td>
    </tr>
    <tr>
      <td>ForwardIP</td>
      <td>An IP address</td>
      <td></td>
      <td>Forward IP address. **DEPRECATED**</td>
    </tr>
    <tr>
      <td>ForwardPort</td>
      <td>A numeric value</td>
      <td></td>
      <td>Forward port. **DEPRECATED**</td>
    </tr>
    <tr>
      <td>MaxNumberOfPlayers</td>
      <td>A numeric value</td>
      <td>1000</td>
      <td>The maximum number of players allowed on the server.</td>
    </tr>
    <tr>
      <td>MaxNumberOfConcurrentConnects</td>
      <td>A numeric value</td>
      <td>1</td>
      <td>The maximum number of concurrent connects.</td>
    </tr>
    <tr>
      <td>InactivityTimeout</td>
      <td>A numeric value</td>
      <td>8500</td>
      <td>Inactivity timeout in seconds.</td>
    </tr>
    <tr>
      <td>UseEncryption</td>
      <td>
        A Boolean value
        <ul>
          <li>true</li>
          <li>false</li>
        </ul>
      </td>
      <td>false</td>
      <td>Use encryption.</td>
    </tr>
    <tr>
      <td>UseEncryptionForAll</td>
      <td>
        A Boolean value
        <ul>
          <li>true</li>
          <li>false</li>
        </ul>
      </td>
      <td>flase</td>
      <td>Use encryption for all.</td>
    </tr>
    <tr>
      <td>ForceOrderingForAll</td>
      <td>
        A Boolean value
        <ul>
          <li>true</li>
          <li>false</li>
        </ul>
      </td>
      <td>false</td>
      <td>Force ordering for all.</td>
    </tr>
    <tr>
      <td>MinWorkerThreads</td>
      <td>A numeric value</td>
      <td>-1</td>
      <td>The Min number of Worker Threads.</td>
    </tr>
    <tr>
      <td>MinCompletionPortThreads</td>
      <td>A numeric value</td>
      <td>-1</td>
      <td>The Min number of Completion Port Threads.</td>
    </tr>
    <tr>
      <td>EnableStatistics</td>
      <td>
        A Boolean value
        <ul>
          <li>true</li>
          <li>false</li>
        </ul>
      </td>
      <td>true</td>
      <td>Enable statistics.</td>
    </tr>
    <tr>
      <td>motd</td>
      <td>A text value</td>
      <td>MiNET: MCPE Server</td>
      <td>Message of the day (MOTD).</td>
    </tr>
    <tr>
      <td>motd-2nd</td>
      <td>A text value</td>
      <td>MiNET</td>
      <td>Second message of the day (MOTD). Displayed below the message of the day (MOTD).</td>
    </tr>
    <tr>
      <td>WorldProvider</td>
      <td>
        List
        <ul>
          <li>anvil</li>
          <li>flat or flatland</li>
          <li>cool</li>
          <li>experimental</li>
        </ul>
      </td>
      <td>flat</td>
      <td>The world provider to be used</td>
    </tr>
    <tr>
      <td>ViewDistance</td>
      <td>A numeric value</td>
      <td>11</td>
      <td>View distance calculated in blocks.</td>
    </tr>
    <tr>
      <td>MaxViewDistance</td>
      <td>A numeric value</td>
      <td>22</td>
      <td>Maximum view distance calculated in blocks.</td>
    </tr>
    <tr>
      <td>MoveRenderDistance</td>
      <td>A numeric value</td>
      <td>1</td>
      <td>Move render distance calculated in blocks.</td>
    </tr>
    <tr>
      <td>GameMode</td>
      <td>
        List
        <ul>
          <li>Survival</li>
          <li>Creative</li>
          <li>Adventure</li>
          <li>Spectator</li>
        </ul>
      </td>
      <td>Survival</td>
      <td>The default gamemode for players</td>
    </tr>
    <tr>
      <td>Difficulty</td>
      <td>
        List
        <ul>
          <li>Easy</li>
          <li>Normal</li>
          <li>Hard</li>
          <li>Peaceful</li>
        </ul>
      </td>
      <td>Peaceful</td>
      <td>The game difficulty.</td>
    </tr>
    <tr>
      <td>PCWorldFolder</td>
      <td>A text value</td>
      <td>World</td>
      <td>The location of an Anvil (World Provider) world. The path can be relative or absolute.</td>
    </tr>
    <tr>
      <td>PCWaterOffset</td>
      <td>A numeric value</td>
      <td>0</td>
      <td>PC water offset calculated in blocks.</td>
    </tr>
    <tr>
      <td>EnableSecurity</td>
      <td>
        A Boolean value
        <ul>
          <li>true</li>
          <li>false</li>
        </ul>
      </td>
      <td>true</td>
      <td>Enable vanilla MiNET security. **TO BE DEPRECATED**</td>
    </tr>
    <tr>
      <td>EnableCommands</td>
      <td>
        A Boolean value
        <ul>
          <li>true</li>
          <li>false</li>
        </ul>
      </td>
      <td>false</td>
      <td>Wether commands should be enabled or not.</td>
    </tr>
    <tr>
      <td>PluginDirectory</td>
      <td>A text value</td>
      <td></td>
      <td>The directory from which plugins are loaded.</td>
    </tr>
    <tr>
      <td>PluginDisabled</td>
      <td>
        A Boolean value
        <ul>
          <li>true</li>
          <li>false</li>
        </ul>
      </td>
      <td>false</td>
      <td>Do not load plugins.</td>
    </tr>
    <tr>
      <td><i>PluginName</i>.Enabled</td>
      <td>
        A Boolean value
        <ul>
          <li>true</li>
          <li>false</li>
        </ul>
      </td>
      <td>true</td>
      <td>Enables / disables a plugin.</td>
    </tr>
    <tr>
      <td>CalculateLights</td>
      <td>
        A Boolean value
        <ul>
          <li>true</li>
          <li>false</li>
        </ul>
      </td>
      <td>false</td>
      <td>If true, MiNET does light calculations for anvil worlds.</td>
    </tr>
    <tr>
      <td>CheckForSafeSpawn</td>
      <td>
        A Boolean value
        <ul>
          <li>true</li>
          <li>false</li>
        </ul>
      </td>
      <td>false</td>
      <td>If true, MiNET makes sure that players don't spawn inside of blocks.</td>
    </tr>
    <tr>
      <td>EnableBlockTicking</td>
      <td>
        A Boolean value
        <ul>
          <li>true</li>
          <li>false</li>
        </ul>
      </td>
      <td>false</td>
      <td>Enables / disables block ticking (leafe decay etc)</td>
    </tr>
    <tr>
      <td>EnableCommands</td>
      <td>
        A Boolean value
        <ul>
          <li>true</li>
          <li>false</li>
        </ul>
      </td>
      <td>false</td>
      <td>Enables / disables commands.</td>
    </tr>
  </tbody>
</table>