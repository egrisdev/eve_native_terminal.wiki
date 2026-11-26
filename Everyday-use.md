# Everyday use

## Open consoles

| Do this in EVE-NG | To |
|---|---|
| Click a node | Open its console as a tab in the `eve` window |
| Choose **Console to All Nodes** | Open every console at once: one window, a tab per node, sorted by name |

Tabs are named after their nodes and sorted the natural way: R2 comes before R10. A click takes about half a second to open, because the app waits to see whether more consoles are coming.

Only telnet consoles open here. Nodes that use VNC or RDP still open in their usual client.

## Keys in a console tab

| Key | What it does |
|---|---|
| Up / Down | Previous / next command |
| Left / Right, Home, End, Delete | Edit the command line |
| Ctrl+C, Ctrl+Z, Ctrl+Shift+6 | Go to the device. Ctrl+C does not close the tab. |
| Alt+B / Alt+F | Back / forward one word in IOS |

Copy, paste, font size and colours are Windows Terminal's own, and work as in any other tab.

## When a node stops

The tab stays open and is renamed `[closed] R1`. Start the node again and press **Enter** in the tab to reconnect. Press **Ctrl+C** to close the tab.
