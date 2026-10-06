# Producing together

Often the person running the game is not at the streaming PC. They can use their own laptop, tablet or phone on **the same network** (the same Wi-Fi or router).

## Sharing the link

- The top of the control panel shows a link such as `http://192.168.1.20:6767/control`. Click it to copy and send it to the other producer.
- Or right-click the tray icon and choose **Copy Control Link for Other Devices**. Settings, General, lists every address.
- The same address works for the overlay if OBS runs on another computer: replace `/control` with `/overlay`.

## Working at the same time is safe

- **Pages stay in sync**, live, and you see who is connected at the top.
- **A click is never counted twice.** If someone changed the same thing a moment before you click, your click is refused with a short message ("Maya just changed this") so a prize card is not taken twice. Look at the new value and click again if you still need to.
- **Undo and redo are shared**, and the Activity list says who did what.
- **Your name:** double-click your own name in the list at the top to change it.

## Draft mode

**Draft mode** (`Shift` + `Enter`) lets the team prepare changes without the overlay showing them, for example the setup before a game starts. There is **one draft for the whole table**: every producer's page goes into it and sees the same preview and the same list of changes, with the name of who made each.

- Any of you can **Send to overlay** (`Ctrl` + `Enter`): all the changes apply at once, as a single step you can undo. Draft mode stays on after a send, with an empty draft, until someone turns it off.
- If something changed the same things meanwhile, you are shown what clashes and can send only the rest, send everything anyway, or keep editing.
- **Undo** takes a sent draft back in one step. **Redo** reopens the draft with the changes that were sent.

## The host

The **host** is the person on the computer that runs OTO. Only the host can:

- **rename other producers** (double-click a name at the top) and **remove** them (the small button on a name). A removed producer cannot come back for an hour, unless the host chooses **Let N removed back in** first.
- set, change or remove the **control panel password** from the tray icon.

## Password

Right-click the tray icon, **Control panel password**, **Set a password…**. It can be any text. Everyone has to sign in once after that, on every device; the overlay for OBS never needs it.

- **Forgot it?** Quit OTO and start it once with the environment variable `OTO_RESET_PASSWORD=1`. The password is removed and you can choose a new one.

## Good to know

- Without a password, anyone on the network who has the link can control your overlay. Share it only with people you trust, avoid open public Wi-Fi, and set a password on shared networks.
- Guest Wi-Fi networks often stop devices from talking to each other. If the link does not open, see [Troubleshooting](Troubleshooting).

The full guide: [Producing together](https://github.com/manucruzleiva/obs-tcg-overlay/blob/main/docs/USING.md#producing-together).
