# For developers

OTO is a Node.js app: an Express and Socket.io server with one authoritative, revisioned game state, a plain ES-module control panel, an OBS-friendly overlay, and an Electron tray app that wraps them.

## Run it from source

```
npm install
npm start              # http://localhost:6767/control
npm run electron:dev   # the desktop app, with the server
```

Node 22 or newer.

## Tests

| Command | What it runs |
|---------|--------------|
| `npm test` | Server and logic tests: they boot the real server and drive it over HTTP and socket.io (`tests/server`) |
| `npm run test:ui` | The control panel, settings and overlay in a real browser, driven by Playwright (`tests/ui`; needs Chrome or Edge) |
| `npm run test:desktop` | The Electron app end to end (`tests/desktop`) |

The shared harness and sample files are in `tests/support`.

## Where things are

```
src/        the server: actions, session, game state, designs, card services
public/     the control panel, the overlay and the shared catalogs
electron/   the desktop wrapper
tests/      server/, ui/, desktop/, support/
docs/       the guides and the .oto format
```

## Read more

- [CONTRIBUTING.md](https://github.com/manucruzleiva/obs-tcg-overlay/blob/main/CONTRIBUTING.md): how to propose a change
- [Developer guide](https://github.com/manucruzleiva/obs-tcg-overlay/blob/main/docs/DEVELOPING.md): architecture, configuration, the security model, the REST API, Socket.io events, building and releasing
- [The `.oto` format](https://github.com/manucruzleiva/obs-tcg-overlay/blob/main/docs/PACKAGE-FORMAT.md)
- [Security policy](https://github.com/manucruzleiva/obs-tcg-overlay/blob/main/SECURITY.md): how to report a vulnerability
- [Code signing](https://github.com/manucruzleiva/obs-tcg-overlay/blob/main/docs/SIGNING.md)
