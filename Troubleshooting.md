# Troubleshooting

**Windows warns when I run the installer.**
The installer is not code-signed. Choose **More info > Run anyway**.

**A node still opens in PuTTY.**
Open *Settings > Default apps* and check that **TELNET** is set to **EVE Windows Terminal**. Then restart the browser. In Firefox, also check *Settings > General > Applications*: `telnet` should use the system default.

**The console opens inside the browser.**
You are logged in to EVE-NG with the HTML5 console. Log out and choose **Native console** on the login page.

**Some consoles don't open with Console to All Nodes.**
The browser is blocking them as pop-ups. Allow pop-ups for your EVE-NG site.

**"Windows Terminal (wt.exe) was not found."**
Install Windows Terminal from the Microsoft Store, or run `winget install Microsoft.WindowsTerminal`.

**"This isn't a telnet link EVE Windows Terminal can open."**
The link was not a plain `telnet://host:port` address, so it was refused on purpose. Links from EVE-NG always have that form.

**A tab is named `host:port` instead of the node.**
That node did not send its name when the console connected. The tab works normally. With Console to All Nodes it is placed after the named tabs.

**A tab says it can't connect.**
Check that the node is started and that this PC can reach the EVE-NG server. Press Enter to try again.

**I want to test one console by hand.**
In any Windows Terminal tab, run this with your EVE-NG address and the node's port:

```
"C:\Program Files\EVE-WT\evewt-console.exe" eve.local 32769
```

**Found a bug?**
Open an [issue](https://github.com/egrisdev/eve_native_terminal/issues). For a security problem, report it privately: see the [security policy](https://github.com/egrisdev/eve_native_terminal/security/policy).
