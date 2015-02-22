# API Documentation
All information about the API and it's functions.<Br>
We try to keep this page as updated as possible.<br>

### Basic plugin.
Below an example of the a plugin.<br>
This would create a plugin with name 'Example Plugin', Description 'An example plugin'. I guess you understand it.<br>


<pre><code>
    [Plugin("Example Plugin", "An example plugin", "1.0", "MiNET Wiki")]
    public class MyPlugin : MiNETPlugin
    {
        public override void OnEnable(Level level)
        {
            //Code to execute when plugin gets enabled.
        }
        public override void OnDisable()
        {
            //Code to execute when plugin gets disabled.
        }
    }
</code></pre>

### Command Listener
You can create your own custom commands.<br>
The following example code will listen for the command '/wiki' and tell the player 'You learned this from the Wiki'<br>
<pre><code>
    [Command("wiki", "Wiki.Example")]
    public void WikiCommand(Player source, string[] arguments)
    {
        source.SendMessage("You learned this from the Wiki");
    }
</code></pre>
You may be thinking 'What is that Wiki.Example for?' Well, the answer is surprisingly easy. This is the Permission a user needs to execute the command. (More information on the Permission system as soon as this is finished).

### Incomming packet handler
You can listen for incomming packets, an example:<br>
<pre><code>
    [HandlePacket(typeof(McpeMovePlayer))]
    public void HandlePlayerMovement(Package packet, Player source)
    {
         McpeMovePlayer actualPacket = (McpeMovePlayer)packet;
         //Do stuff with actualPacket
    }
</pre></code>

## Outgoing packet handler
You can also listen for outgoing packets, an example:<br>
<pre><code>
    [HandleSendPacket(typeof(McpeSetHealth))]
    public void HandleSetHealth(Package packet, Player source)
    {
         McpeSetHealth actualPacket = (McpeSetHealth)packet;
         //Do stuff with actualPacket
    }
</pre></code>