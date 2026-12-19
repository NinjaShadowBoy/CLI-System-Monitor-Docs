# CLI System Monitor: Docs

The design notes and terminal UI mockups I wrote before starting [CLI-System-Monitor](https://github.com/NinjaShadowBoy/CLI-System-Monitor) (working name "lookin"), a Kotlin CLI tool to monitor CPU, memory, disk, network, USB, and audio on Linux.

There is no code here, just [Idea-presentation-and-ui-mockups.md](Idea-presentation-and-ui-mockups.md), which covers:

- The "cockpit" dashboard plus detail screens switched with single keys (`1`-`5`, `L` for logs, `Q` to quit)
- Box-drawing ASCII mockups for every screen (view in a monospace font)
- The planned collector architecture (reading `/proc`, `/sys`, `/dev`, `/run` and commands like `lsusb`, `netstat`, `nmcli`, and `inotifywait` into Kotlin flows)
