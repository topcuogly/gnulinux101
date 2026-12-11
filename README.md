# GNU/Linux101

## English

### Training Materials

This game was developed as part of GaziSiber's GNU/Linux101 training program. Video lessons covering fundamental concepts, terminal usage, and puzzle solutions are available on YouTube.

**[GNU/Linux101 YouTube Playlist](https://www.youtube.com/playlist?list=PLGvhlc2Qg6j8)**

**GNU/Linux101** is an open-source, 25-level educational game designed to develop fundamental terminal skills through hands-on practice.

Built with Bash, the game provides a controlled terminal environment where players complete tasks and progress through increasingly challenging problems.

The project was developed as part of the GNU/Linux101 training program organized by the Free Software and Linux Team of GaziSiber at Gazi University.

### Getting Started

The game provides two independent versions:

| Language | File |
|---|---|
| Turkish | `gnulinux101-tr.sh` |
| English | `gnulinux101-en.sh` |

A GNU/Linux environment with Bash 5 or later is recommended. The game uses standard GNU utilities, along with `less`, `nano`, and `flock`.

To launch the English version:

```bash
bash gnulinux101-en.sh
```

For launch options, use `--help`. A detailed in-game guide is available through the `help` command.

### Progress and Safety

- Progress is saved automatically; the current level is rebuilt when the game restarts.
- The Turkish and English versions use separate save directories by default.
- File operations take place within a dedicated game environment.
- Package management and file ownership operations are simulated.

The game is not a fully isolated system sandbox. When specifying a custom save directory, avoid directories containing personal files.

Created with the assistance of GPT-6.1 Sol.
