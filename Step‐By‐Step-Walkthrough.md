# Getting Started with Rainmeter Webhooks Monitor

## What is a Webhook? (The Simple Version)
A webhook is just a way for one program to send information to another program using a URL. Think of it like this:

When Program A wants to tell Program B something, it sends a message to a specific URL, like:
```
http://127.0.0.1:9999/rainmeter?temperature=75&humidity=65
```

`127.0.0.1` is a special IP address that points back into the current computer, and then the port is like a specific slot or lane to send the message to. 
The parts before the equals sign are called "parameters" - they're the actual information being sent (temperature is 75, humidity is 65). The part to the right of an equals sign is that parameter's "value".

In this case, Program A is sending a message that will be received by any program on the current computer that happens to be listening for http requests on port 9999. Assuming Program B supports receiving webhooks and is configured to listen on Port 9999, it will receive Program A's message.

## Finding the Parameters You Need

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

Now you know the parameter names! In this example from F.lux, `ct` is the color temperature value we want to show in Rainmeter.

## Real Life Example (Using F.lux, a program that changes the color temperature of the screen at night)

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

## Finding Programs That Use Webhooks
- Check the program's settings for "webhook" or "integration" options
- Look in the program's documentation
- Popular services like IFTTT, Home Assistant, and many others support webhooks

## Need Help?
If something's not working, enable debug mode and check the log file - it will show you exactly what information is being received!