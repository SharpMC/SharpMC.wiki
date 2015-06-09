Hello there!
Nice to see you are interested in the API.
Currently we provide some very basic API Functions.
I will try and explain them to you.

# My First Plugin
So, you wanna write your first plugin? Let's start with something as basic as it can be.
I guess you probably know how to code so, first make a reference to SharpMC.Core.dll so your plugin knows all of the functions it can use.
The most basic plugin you are able to make using this api is the following.
It does nothing, but initalize.

``` C#   
    [Plugin]
    public class MyFirstPlugin : IPlugin
    {
		public void OnEnable(PluginContext context)
		{
		}

		public void OnDisable()
		{
		}
    }
``` 

# CommandHandlers
SharpMC's API provides support for adding custom command handlers.
This allows you to add your own custom command.

The code below wil listen for the command '/HelloWorld' and will respond by telling the client that send it 'Hi!'

``` C#
		[Command]
		public void HelloWorld(Player player)
		{
			player.SendChat("Hi!");
		}
``` 
Isn't that easy?!
So one of the cool things of this command handler implementation is that it automatically detects what parameters it should send! We can detect the following parameters right now:

1. string
2. short
3. int
4. bool
5. float
6. double
7. Player
8. string[] *

Cool right?
Do note, if you are using parameters that the first argument of your method HAS to be a 'Player'.  
Also, if you do not want your method name to be your command you can change the `[Command]` attribute to for example: `[Command(Command = "helloworld")]`.  
*If you are using a string[] you cannot specify any other after that.

# On Player Join Attribute
We also provide a `[OnPlayerJoin]` attribute.
This attribute allows you to listen for players joining the server.
Example code:
``` C#
		[OnPlayerJoin]
		public void PlayerJoined(Player player)
		{
			
		}
``` 

