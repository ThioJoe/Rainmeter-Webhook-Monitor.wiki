# Context: What is a Webhook? (The Simple Version)

A webhook is just a way for one program to send "one-way" information to another program using a URL. Think of it like this:

When Program A wants to tell Program B something, it sends a message to a specific URL, like:
```
http://127.0.0.1:9999/rainmeter?temperature=75&humidity=65
```

`127.0.0.1` is a special IP address that points back into the current computer, and then the port is like a specific slot or lane to send the message to. 
The parts before each equals `=` sign are called "parameters" - they're the actual information being sent (`temperature` is 75, `humidity` is 65). The part to the right of an equals sign is that parameter's "value".

In this case, Program A is sending a message that will be received by any program on the current computer that happens to be listening for http requests on port 9999. Assuming Program B supports receiving webhooks and is configured to listen on Port 9999, it will receive Program A's message.

Unlike other technologies such as "websockets", webhooks don't require a handshake or two-way communication between the apps, they're more of a broadcast.

# Walkthrough

## 1. Configure the program sending the webhooks

Most programs that support webhooks will need these basic settings:
- **URL**: `http://127.0.0.1:9999/rainmeter` (Or whatever port you configured. Using `127.0.0.1` assumes the program is running on the same computer)
- **Method**: Usually POST (but some programs might not ask for this)
- **Format**: Usually doesn't matter since we're just looking for parameters in the URL

The default port for Rainmeter Webhook Monitor was arbitrarily chosen as 9999, but you can change this in `appsettings.json` if needed.

An app's webhook settings may be called something different like:
- Webhooks
- Integrations
- HTTP Post URL
- Web Request
- Notifications
- External Services

## 2. Running the tool for the first time

The first time you run `RainmeterWebhookMonitor.exe`, it will create a file `appsettings.json` which is where you configure the webhook receiving settings.

- You can just leave the `Port` and `URL_Path` as default for now. 
- Under `RainmeterSettings` set the path to your `Rainmeter.exe` file. (There should be two slashes when using a backslash.)
- Under the `Commands` section, you'll set up one or more groups of commands (More on this later)

## 3. Finding the Parameters You Need

We need to know what the sending-program is using as parameter names, to be able to retrieve them in the messages.

The easiest way to see what parameters a program is sending is to use the debug mode:

1. Open your appsettings.json
2. Set `"DebugMode": true`
3. Save and restart the webhook monitor exe
4. Look for the debug log file (RainmeterWebhookMonitor_DebugWebhookLog....txt)

If any webhooks are being received on the port, you'll see entries like this for each message received:
```
POST 127.0.0.1:9999/rainmeter?ct=6500&bri=1.000000&unitfade=1.000000&huect=4101
    Time: 2024-12-10 10:24:18
    Method: POST
    Host: 127.0.0.1:9999
    Path: /rainmeter
        Matches path in config: /rainmeter
    Parameters: 
        ct: 6500
        bri: 1.000000
        unitfade: 1.000000
        huect: 4101
```

Now you know the parameter names! In this example from F.lux, let's say `ct` (color temperature) is the value we want to show in Rainmeter.

## 4. Setting Up The "Commands" Section

Each command group in your `appsettings.json` tells the webhook monitor what to do when it receives a message. You can have multiple of these command groups (each group between a set of curly braces `{ }` ), each which might handle different parameters or send to different skins. The default config template shows two command groups for example.

Here's a basic example of just one command:

```json
"Commands": [
    {
        "WebhookParameterToUseAsValue": "temperature",
        "BangCommand": "SetOption",
        "MeasureName": "TempMeasure",
        "OptionName": "String",
        "SkinConfigName": "WeatherSkin"
    }
]
```

The different settings in the command groups correspond to different parts of so-called "Bang" commands in Rainmeter (Which begin with a `!`). Basically it's a way to use command-line commands with Rainmeter to update skins. There are several types of bang commands (which you can read about here: https://docs.rainmeter.net/manual/bangs/ ), but for the most part this tool works with the `!SetOption` and `!SetVariable` commands, which are also described in that linked article.

- `WebhookParameterToUseAsValue`: The name of the value you want to grab from the webhook (like `temperature` from `?temperature=75`)
- `SkinConfigName`: The name of your Rainmeter skin file (without the .ini)
- `MeasureName`: The name of the measure in your skin that will receive the value
- `BangCommand`: Usually "SetOption" (this tells Rainmeter to update a value)
- `OptionName`: Usually "String" when updating a text value

You can have multiple commands in the list if you want to grab different values from the same webhook message.

**Tip:** Use debug mode to see what parameter names are available in the webhook message - these are what you'll use for `WebhookParameterToUseAsValue`.

## 5. Setting Up the Skin `.ini`

See the example section below for a full example of a simple skin. But basically you just need a 'Measure' in the skin to send the info to, which might look like this:
```
[TempMeasure]
Measure=String
String=0000
```

Continuing with the same example as the Commands step, the skin would be called `WeatherSkin` and let's assume for simplicity the ini is also `WeatherSkin.ini`. Then notice how these details correspond to the `Commands` settings in the above step.

Then to actually use the info in a "display" part of the skin, you simpler refer to the 'Measure' like you normally would like this. Here the %1 means the first variable in the meter display, which in this case is the value of TempMeasure. Note that these lines alone might not show anything, you need to define the rest of the skin. See the next "Real Life Example" section for a complete example of an entire skin ini file.
```
[MeterDisplay]
Meter=String
MeasureName=TempMeasure
Text="%1 Degrees"
```

# Real Life Example

### (Using F.lux, a program that changes the color temperature of the screen at night)

1. **Configuring the app sending the message:**
   - Flux has a section in the options that looks like this where it lets you set outgoing webhook message locations. It isn't called "webhooks" here, but it's the same thing. So obviously it may look different depending on the program, if it has such a feature:

<p align="center">
<img width="500" alt="image" src="https://github.com/user-attachments/assets/c2536af4-8826-4d83-beea-7c0f7620181e">
</p>

2. **In your appsettings.json:**
   ```json
        "Commands": [
            {
		"WebhookParameterToUseAsValue": "ct",
                "BangCommand": "SetOption",
                "MeasureName": "MeasureColorTemp",
                "OptionName": "String",
                "SkinConfigName": "ShowFluxTemp",
                
            }
        ]
   ```

3. **Create ShowFluxTemp.ini:**
   ```ini
   [Rainmeter]
   Update=100
   DynamicWindowSize=1
   BackgroundMode=2
   SolidColor=0,0,0,150

   [MeasureColorTemp]
   Measure=String
   String=0000

   [MeterDisplay]
   Meter=String
   MeasureName=MeasureColorTemp
   Text="%1K"
   X=5
   Y=5
   W=50
   H=25
   FontFace=Segoe UI
   FontSize=11
   FontColor=255,255,255,255
   SolidColor=0,0,0,1
   Padding=5,5,5,5
   AntiAlias=1
   ClipString=1
   ```

That's it! When F.lux changes your screen temperature, your Rainmeter skin will update automatically.

-----------

# Troubleshooting

### If Nothing Shows Up in the Debug Log
If you don't see any entries at all in the debug log when you expect a webhook message, either:
- The program isn't actually sending the webhook message, or
- The message is being sent to the wrong port
  
Remember: The debug log shows ALL messages received on the configured port, even if they don't match your URL path. So if you're not seeing anything, the message isn't reaching the monitor at all.

### If Messages Show Up But Nothing Happens
If you see messages in the debug log but your Rainmeter skin isn't updating:
1. Check if the URL path matches:
   - Look at the "Path" line in the debug log
   - It should show "Matches path in config: /rainmeter" (or whatever you configured)
   - If it doesn't match, adjust either the sending program or your config
2. Verify the parameter name:
   - Make sure `WebhookParameterToUseAsValue` in your config exactly matches the parameter name in the debug log
   - Parameter names are case-sensitive
3. Check your Rainmeter skin:
   - Make sure the `SkinConfigName` in your config matches your .ini filename
   - Verify the measure and meter names match your config