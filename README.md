# FEARX CS2 Config

A personal Counter-Strike 2 configuration focused on mouse settings, crosshair, viewmodel, HUD, radar, audio, gameplay options, and key bindings.

## Files

| File | Description |
|---|---|
| `FEARX.cfg` | Main configuration for regular use. |
| `FEARX_DEBUG.cfg` | Diagnostic version. Prints each configuration command in the console before applying it. |

Both files apply the same settings and key bindings. The debug version only adds console output to make it easier to review what is being loaded.

## Installation

1. Download `FEARX.cfg`.
2. Open your Counter-Strike 2 installation folder.
3. Go to `game/csgo/cfg`.
4. Copy `FEARX.cfg` into that folder.
5. Start CS2, open the developer console, and run:

   ```cfg
   exec FEARX
   ```

To load the configuration automatically when the game starts, add this to CS2's Steam launch options:

```text
+exec FEARX
```

To use the diagnostic version, copy `FEARX_DEBUG.cfg` into the same folder and run:

```cfg
exec FEARX_DEBUG
```

## Included Settings

- **General:** console access, crosshair enablement, duck and speed input options.
- **Mouse:** sensitivity, zoom sensitivity, mouse axes, and inversion.
- **Crosshair:** style, size, gap, thickness, outline, color, sniper width, and dynamic behavior.
- **Viewmodel:** preset, field of view, offsets, and handedness preference.
- **HUD:** scaling, color, safe-zone, team information, scoreboard, and player display options.
- **Radar:** scale, rotation, centering, icon size, background, and spectator behavior.
- **Telemetry:** frame-time, ping, and network quality indicators.
- **Gameplay:** sniper, grenade crosshair, inventory, buy menu, weapon selection, and communication options.
- **Network and performance:** frame-rate limits, rate, matchmaking ping limit, and selected visual options.
- **Audio and voice:** master volume, music and round-event levels, voice settings, and audio processing options.
- **Key bindings:** movement, weapon slots, radio menus, team messages, voice chat, volume controls, and utility commands.

## Key Binding Notes

The configuration includes the following personal bindings:

| Key | Action |
|---|---|
| `MWHEELUP`, `MWHEELDOWN`, `MOUSE4` | Jump |
| `F3` | Team message: `eco` |
| `F4` | Team message: `needweapon` |
| `Z`, `X`, `C` | Radio command menus |
| `KP_0`, `KP_1` | Radio commands |
| `F5`, `F6`, `F7`, `F8`, `F10` | Set volume to preset levels |
| `N` | Push-to-talk |
| `MOUSE3` | Ping |
| `CTRL` | Duck and show team equipment |
| `B` | Buy menu |
| `SHIFT` | Sprint input |
| `` ` `` | Toggle console |

The config also unbinds `M`, `V`, `I`, and `H` to clear their previous assignments.

### Practice and map-specific bindings

- `SPACE` runs `noclip`.
- `ALT` runs `sv_rethrow_last_grenade`.
- `ENTER`, `BACKSPACE`, and `DEL` are assigned to CSStats Training Map controls.

The `noclip` and grenade-rethrow commands require `sv_cheats 1` and will not work on ordinary competitive servers. The CSStats controls only apply on the compatible training map.

## Important Notes

- This is a user configuration, not a complete system or video-settings backup.
- Resolution, refresh rate, and graphics options are not configured by these files. Set those separately in the game's video settings.
- Loading the config changes the listed console variables and reassigns the listed keys. Review the bindings before using it if you do not want to replace your current key assignments.
- The config uses personal settings. You may want to adjust sensitivity, audio levels, and bindings to your preference.

## Loading

Run `exec FEARX` in the CS2 developer console whenever you want to apply the configuration again.
