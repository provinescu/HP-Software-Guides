# Scores — Complete English Guide

**Command Score Editor and Player for HP Software**  
**SuperCollider class:** `Scores`  

## 1. Overview

`Scores` is a command sequencer that controls several HP applications through OSC. A score is not a note score. It is a list of steps containing a delay followed by one or more commands, such as loading a preset, starting or stopping an application, or starting and stopping Wekinator.

The class provides two playback modes:

- **automatic Tdef playback**, timed by an internal BPM value;
- **manual playback**, in which the user triggers each step.

It can address SuperCollider, standalone applications, TR versions, Wek variants, and the complete `provinescu` environment.

## 2. Creating the Editor

```supercollider
~scores = Scores.new;
```

With an explicit folder:

```supercollider
~scores = Scores.new("~/Documents/Scores/".standardizePath);
```

The constructor receives a `path`, defaulting to `~/Documents/`, but **the current code does not assign that argument to `pathScore`**. Numbered load/save shortcuts therefore have a valid folder only after the user presses `f`, which sets `pathScore` through `FileDialog`.

## 3. Network Architecture

The class builds a list of localhost destinations:

| Group | Port(s) | Intended use |
|---|---:|---|
| SuperCollider | 57120 | SuperCollider language. |
| HP standalone apps | 57130–57139 | Robot, Agents, Matrix, Time, Density, and Wek variants. |
| Provinescu All Soft | 57140 | Combined environment. |
| TR standalone apps | 57150–57159 | RobotTR, AgentsTR, MatrixTR, DensityTR, and Wek variants. |

Every validated command is sent to **all** addresses in `netScoreAddr`:

```supercollider
netScoreAddr.do { |net|
    net.sendMsg(\score, *scoreVal)
};
```

Receiving applications must therefore install an OSC responder for `\score` and ignore targets that do not apply to them.

## 4. Score Format

A score is a SuperCollider array. Each step contains:

1. a numeric delay;
2. a command array.

```supercollider
[
    [1, ['all', 'stop']],
    [2, ['all', 'preset', 1]],
    [2, ['all', 'start']]
]
```

### General Syntax

```text
[ delay, [ target, command, optional argument, ... ] ]
```

- `delay` is expressed in beats relative to the player's BPM;
- `target` identifies the software;
- `command` is `preset`, `start`, `stop`, `wekrun`, or `wekstop`;
- `preset` requires an integer preset number immediately after it.

## 5. Timing Model

The BPM field accepts **1 to 480 BPM**. The code converts BPM to beats per second:

```supercollider
bpm = bpm / 60;
```

The effective delay is:

```text
real time in seconds = step delay × 60 / BPM
```

Example: with `BPM = 120`, a step delay of `2` waits:

```text
2 × 60 / 120 = 1 second
```

The player enforces a minimum of `0.0417` seconds, or roughly 24 events per second:

```supercollider
(time * bpm.reciprocal).max(0.0417).wait;
```

## 6. Recognized Targets

| Family | Targets |
|---|---|
| Every application | `all` |
| Robot | `robot`, `wekrobot`, `robotTR`, `wekrobotTR` |
| Agents | `agents`, `wekagents`, `agentsTR`, `wekagentsTR` |
| Matrix | `matrix`, `wekmatrix`, `matrixTR`, `wekmatrixTR` |
| Time | `time`, `wektime` |
| Density | `density`, `wekdensity`, `densityTR`, `wekdensityTR` |
| Combined environment | `provinescu` |

### Case-Sensitivity Note

Symbols are case-sensitive. A shortcut comment contains `wekRobotTR`, but the parser accepts `wekrobotTR`. Use the parser form:

```supercollider
'wekrobotTR'
```

## 7. Recognized Commands

| Command | Argument | Expected effect |
|---|---|---|
| `preset` | integer number | Loads a preset in the target. |
| `start` | none | Starts the target. |
| `stop` | none | Stops the target. |
| `wekrun` | none | Starts Wekinator for the target. |
| `wekstop` | none | Stops Wekinator for the target. |

One step may contain several command groups:

```supercollider
[
    4,
    [
        'robot', 'preset', 2,
        'agents', 'preset', 5,
        'matrix', 'start'
    ]
]
```

The parser advances by three elements for `preset` and by two elements for every other command.

## 8. Graphical Interface

### Scores Menu

| Item | Function |
|---|---|
| Scores menu | Neutral value. |
| Load Scores | Opens a file, interprets it, and displays it. |
| Save Scores | Saves the editor contents. |

### Playback Controls

| Control | Function |
|---|---|
| Loop Scores Off/On | Disables or enables looping. |
| Manual Stop/Play Scores | Step-by-step playback. |
| Tdef Stop/Play Scores | Automatic playback. |
| Init Scores | Interprets the current editor text and refreshes `scorePlaying`. |

Manual and Tdef playback are mutually exclusive. Starting one mode stops the other.

### Playback Range and Tempo

| Control | Range | Function |
|---|---:|---|
| Start Scores | 0–100, integer | First score index. |
| End Scores | 0–100, integer | Last score index. |
| Init Val | action | Resets the range to the complete score. |
| BPM | 1–480, integer | Automatic-playback tempo. |
| Current | text | Displays the current step. |

Indices begin at zero. A three-step score uses valid indices `0`, `1`, and `2`.

## 9. Automatic Tdef Playback

The **Tdef Play Scores** button:

1. uses the initialized score;
2. resets `Tdef(\ScorePlay)`;
3. reads every step between Start Scores and End Scores;
4. parses command groups;
5. sends OSC messages;
6. waits for the calculated delay;
7. stops or returns to the beginning according to Loop Scores.

With looping enabled, playback returns to `startItems`. Without looping, it resets the index and disables Tdef playback.

## 10. Manual Playback

Enable **Manual Play Scores**, then trigger the next step with:

- `<`;
- `-`;
- Return/Enter.

The numeric delay is not used for automatic waiting in manual mode. It remains structural information while the performer controls advancement.

Start/End range and Loop Scores also apply to manual playback.

## 11. Main Keyboard Shortcuts

| Shortcut | Action |
|---|---|
| `Esc` or `q` | Stops all applications. |
| `s` | Starts all applications. |
| `l` then number | Loads the same preset number in all applications. |
| `o` then number | Loads `scoreN` from the current folder. |
| `v` then number | Saves `ScoreN`. |
| `f` | Selects the numbered-score folder. |
| `<`, `-`, or Enter | Next manual score step. |
| `k` | Starts Wekinator for all targets. |
| `j` or `Ctrl+K` | Stops Wekinator for all targets. |

### Per-Application Shortcuts

| Application | Preset | Start | Stop | Wek preset | Wek start | Wek stop |
|---|---|---|---|---|---|---|
| Robot | `r` + number | `Alt+r` | `Ctrl+r` | `R` + number | `Alt+R` | `Ctrl+R` |
| Agents | `a` + number | `Alt+a` | `Ctrl+a` | `A` + number | `Alt+A` | `Ctrl+A` |
| Matrix | `m` + number | `Alt+m` | `Ctrl+m` | `M` + number | `Alt+M` | `Ctrl+M` |
| Time | `t` + number | `Alt+t` | `Ctrl+t` | `T` + number | `Alt+T` | `Ctrl+T` |
| Density | `d` + number | `Alt+d` | `Ctrl+d` | `D` + number | `Alt+D` | `Ctrl+D` |
| Provinescu | `p` + number | `Alt+p` | `Ctrl+p` | — | — | — |

### Specialized Wekinator Shortcuts

| Shortcut | Action |
|---|---|
| `Shift+K` | Starts Wekinator Agents. |
| `Ctrl+Shift+K` | Stops Wekinator Agents. |
| `Alt+k` | Starts Wekinator Time. |
| `Ctrl+Alt+k` | Stops Wekinator Time. |
| `Alt+Shift+K` | Starts Wekinator Density. |
| `Ctrl+Alt+Shift+K` | Stops Wekinator Density. |

## 12. Numbered Command Bank

The code maps keyboard combinations to numbers `1` through `40`. These numbers complete a command prepared with a target key (`r`, `a`, `m`, `t`, `d`, `p`, `l`, `o`, or `v`).

Example:

1. press `r` to prepare `['robot', 'preset']`;
2. press a mapped numeric key;
3. the message becomes `['robot', 'preset', N]`;
4. the message is broadcast to every `/score` destination.

Exact combinations depend on the keyboard layout and the Qt/macOS `modifiers`, `unicode`, and `keycode` values. Test them on the actual Swiss/French keyboard used in performance.

## 13. Loading and Saving

### Standard Dialogs

- **Load Scores** opens any compatible text file.
- **Save Scores** writes the editor text exactly as displayed.

### Numbered Shortcuts

After selecting a folder with `f`:

- `o` + number searches for `scoreN`;
- `v` + number writes `ScoreN`.

On case-sensitive file systems, `scoreN` and `ScoreN` are different names. For GitHub and portability, use one consistent convention, such as:

```text
score01.scd
score02.scd
score03.scd
```

## 14. Complete Examples

### A. General Startup

```supercollider
[
    [1, ['all', 'stop']],
    [2, ['all', 'preset', 1]],
    [2, ['all', 'start']]
]
```

### B. Multi-Application Orchestration

```supercollider
[
    [1, ['all', 'stop']],
    [1, ['robot', 'preset', 3]],
    [1, ['agents', 'preset', 5]],
    [1, ['matrix', 'preset', 2]],
    [4, ['robot', 'start', 'agents', 'start']],
    [8, ['matrix', 'start']],
    [16, ['all', 'stop']]
]
```

### C. Wekinator Score

```supercollider
[
    [1, ['wekagents', 'wekrun']],
    [2, ['wekagents', 'preset', 4]],
    [2, ['wekagents', 'start']],
    [32, ['wekagents', 'stop']],
    [1, ['wekagents', 'wekstop']]
]
```

### D. Looping a Section

To loop steps `2` through `5`:

1. set Start Scores to `2`;
2. set End Scores to `5`;
3. enable Loop Scores;
4. start Manual or Tdef playback.

## 15. Validation and Errors

The **Init Scores** button executes:

```supercollider
scorePlaying = wEditScore.string.interpret;
```

A syntax error prevents initialization. Check:

- square brackets `[]`;
- commas;
- symbols enclosed in apostrophes;
- the numeric argument after `preset`;
- exact target and command names.

An unknown target or command prints:

```text
Bad or Unknow Command
```

## 17. Troubleshooting

| Symptom | Likely cause | Solution |
|---|---|---|
| No application responds | Missing `/score` responder or wrong port | Check 57120, 57130–57140, and 57150–57159. |
| Score does not initialize | Invalid syntax | Check brackets, commas, symbols, and arguments. |
| `preset` does not work | Missing/non-integer number | Add the number immediately after `preset`. |
| Playback starts at wrong point | Incorrect Start/End | Use Init Val, then set the section. |
| Loop does not restart correctly | Invalid section | Ensure `startItems <= stopItems`. |
| Unexpected tempo | BPM or delay unit misunderstood | Use `seconds = delay × 60 / BPM`. |
| Number shortcut fails | Different keyboard layout | Use GUI controls or adapt `keyDownAction`. |
| Numbered files not found | Case or folder mismatch | Check `scoreN`/`ScoreN` and `pathScore`. |
| Command rejected | Unknown target or command | Use the exact documented symbols. |
| Ambiguous network-list construction | Collection is not explicitly initialized | Add `netScoreAddr = List.new` to make the type and intention explicit. |

## 19. Operational Summary

1. Create `Scores.new(path)`.
2. Load or write a score array.
3. Click **Init Scores**.
4. Set Start, End, and BPM.
5. Choose Manual or Tdef playback.
6. Enable Loop if required.
7. Verify target ports and `/score` responders.
8. Load score files only from trusted sources.
