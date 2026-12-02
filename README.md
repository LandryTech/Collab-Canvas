<h1 align="center">Collab Canvas</h1>

<p align="center">
  <img src="Collab_Canvas_Logo.png" alt="Project Logo" width="200"/>
</p>

<p align="center">
  A real-time collaborative whiteboard in Python. Draw on one device, see it on every other device instantly.
  <br />
  <a href="#documentation"><strong>View the presentation »</strong></a>
</p>

<hr>

## Description

**Collab Canvas** is a real-time collaborative whiteboard built in Python with Pygame and TCP sockets. Multiple users connect to a shared server and draw on the same canvas with different colors and brush sizes, and every stroke syncs across all connected clients.

It was built as a two-person team project, with a focus on modular design, live networking, and keeping every client in sync without freezing the UI.

## Key Features

- **Real-Time Collaboration:** Instantly syncs drawn points across all connected clients
- **Non-Blocking Network Handling:** The UI stays responsive while messages come in
- **Smooth Strokes:** Linear interpolation fills the gaps between mouse samples for clean, unbroken lines
- **Drawing Tools:** Color palette, 5 brush sizes, eraser, and clear canvas
- **Resolution Independent:** Points scale to each client's screen size
- **Fault Tolerant:** Malformed or out-of-range points are dropped instead of crashing the client
- **Modular Architecture:** Easy to extend with new tools, brushes, shapes, or networking features

## How It Works

```
 Client A ──┐                          ┌──> Client A
 Client B ──┼──> collabServer (TCP) ───┼──> Client B
 Client C ──┘   one thread per client  └──> Client C
```

1. **Point (`point.py`):** Each stroke point stores its position, brush size, and color, and encodes itself as a compact string for sending over the network.
2. **Client (`WhiteboardUI.py`, `networkClient.py`):** Handles drawing, the toolbar, and rendering. Each frame it sends newly drawn points to the server and checks for incoming points without blocking.
3. **Server (`collabServer.py`, `networkServer.py`):** A central hub that starts a thread for each connected client, then combines incoming messages and broadcasts them to every other client.

## Built With

- Python 3.x
- Pygame
- `socket` and `threading` (standard library)

## How to Use

**1. Install Pygame** on every machine that will run the app:
```bash
pip install pygame
```

**2. Start the server** on one machine:
```bash
python collabServer.py
```
The server listens on port `5002`.

**3. Point the clients at the server.** In `WhiteboardUI.py`, set `global_ServerIP` to the server machine's local IP address:
```python
global_ServerIP = "192.168.1.100"  # replace with your server's IP
```

**4. Launch a client** on each device (including the server machine, if you want to draw there too):
```bash
python WhiteboardUI.py
```

All devices need to be on the same network.

**Controls**
- **Left-click and drag:** Draw
- **Color buttons:** Switch brush color
- **Size buttons:** Switch brush size
- **Eraser:** Toggle erase mode
- **Clear:** Clear the canvas

## Documentation

| Document | What's Inside |
|---|---|
| 📊 [Final Presentation](docs/Collab%20Canvas%20Presentation.pdf) | The point data model, how the Whiteboard UI turns network data into strokes, the client-server design, and future enhancements |

## Future Enhancements

- Save canvases as image files
- Store canvases locally to reopen later
- More brush types
- A full color wheel with transparency

## Project Leads

| Name | Focus | Links |
|---|---|---|
| **Kaden Landry** | Whiteboard UI: drawing engine, toolbar, client-side sync | [GitHub](https://github.com/LandryTech) · [LinkedIn](https://www.linkedin.com/in/kadenlandry) |
| **Kevin Eloi** | Point data model and client-server networking | [GitHub](https://github.com/eloikwitedu) · [LinkedIn](https://www.linkedin.com/in/kevin-eloi) |

## License

Distributed under the **MIT License**. See [`LICENSE`](LICENSE) for more information.
