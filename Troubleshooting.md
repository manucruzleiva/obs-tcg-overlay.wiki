# Troubleshooting

**The overlay is blank in OBS.**
Make sure OTO is running (look for the tray icon) and the URL is exactly `http://localhost:6767/overlay`. Open that address in a normal browser to check. Another program may be using port 6767.

**The producer's device cannot open the link.**
- Both devices must be on the same network. Guest Wi-Fi often blocks devices from talking to each other.
- Allow OTO through Windows Firewall for **Private networks** (Windows Security, Firewall & network protection, *Allow an app through firewall*).
- Check that the link starts with this computer's current address. It can change if the router restarts; the top of the control panel always shows the current one.
- If you started OTO with `HOST=127.0.0.1`, it only accepts connections from the same computer.

**There is no sound.**
Sound effects are off until you switch them on (Settings, Sounds). In OBS the browser source must not be muted. Use **Test** next to a sound to hear it from the control panel.

**Card search shows nothing.**
Searching online needs an internet connection and the card service, which is sometimes slow or down. Keep a [card library](Card-Library-and-Offline) to be independent of it.

**A Pokémon comes to the table with no attacks or no retreat cost.**
It comes from a card that was saved without them. Settings, Cards, **Card data check**, **Check now**, then **Repair**.

**Windows warns me when I run it.**
OTO is not code-signed yet, so SmartScreen asks for confirmation. Choose **More info, then Run anyway**.

**I was removed by the host.**
Ask them to choose **Let N removed back in** at the top of the control panel.

**I forgot the password.**
Quit OTO and start it once with the environment variable `OTO_RESET_PASSWORD=1`. The password is removed and you can choose a new one.

**Something is badly wrong.**
Tray icon, **Troubleshooting**, **Back up and start fresh**, or run the installer again and choose **Repair**. If you really want to start from nothing, choose **Destroy** (it deletes everything OTO saved).

**Where are my data and my logs?**
In `%APPDATA%\obs-tcg-overlay\`: `data` holds the match database, designs, sounds, card libraries and pictures, and `logs` holds the logs. The tray icon, **Troubleshooting**, opens both folders.

## Still stuck?

[Open an issue](https://github.com/manucruzleiva/obs-tcg-overlay/issues) and say what you did, what you expected and what happened. The log files from the folder above help a lot.

The full list: [Troubleshooting](https://github.com/manucruzleiva/obs-tcg-overlay/blob/main/docs/USING.md#troubleshooting).
