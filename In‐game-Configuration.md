## Configuration Keys

### `EnableXPLossOnDeath` (boolean)
**Default:** `false`

When enabled, players will lose a portion of their XP when they die.

**Notes**
- Works together with `XPLossPercentage` to determine how much XP is removed.
- If disabled, `XPLossPercentage` is effectively ignored.

---

### `XPLossPercentage` (double)
**Default:** `0.1`

The percentage of XP to remove on death **when** `EnableXPLossOnDeath` is enabled.

**Examples**
- `0.1` = lose **10%** XP on death
- `0.25` = lose **25%** XP on death

---

### `EnableDefaultXPGainSystem` (boolean)
**Default:** `true`

Toggles the “default XP gain” behavior. When enabled, the system applies the `DefaultXPGainPercentage` to whatever base XP gain logic you use.

**Notes**
- If disabled, `DefaultXPGainPercentage` is effectively ignored and XP gain should be handled elsewhere (custom logic, events, etc.).

---

### `DefaultXPGainPercentage` (double)
**Default:** `0.5`

Controls the default percentage multiplier/portion used by the XP gain system **when** `EnableDefaultXPGainSystem` is enabled.

**Examples**
- `0.5` = apply **50%** of the default XP gain amount
- `1.0` = apply **100%** of the default XP gain amount

---

### `EnableLevelDownOnDeath` (boolean)
**Default:** `false`

When enabled, death can trigger a **level decrease** (level down).

**Notes**
- You can restrict when level down applies using `MinLevelForLevelDown`.
- If disabled, `MinLevelForLevelDown` is effectively ignored.

---

### `EnableAllLevelsLostOnDeath` (boolean)
**Default:** `false`

When enabled, death causes the player to lose **all levels**.

**Important**
- This is an aggressive option. In most setups, you’ll want to ensure your death-handling logic clearly defines precedence between:
  - losing XP (`EnableXPLossOnDeath`)
  - losing a level (`EnableLevelDownOnDeath`)
  - losing all levels (`EnableAllLevelsLostOnDeath`)

A common rule is:
1. If `EnableAllLevelsLostOnDeath` is true → wipe levels
2. else if `EnableLevelDownOnDeath` is true → level down (respecting min level)
3. XP loss runs independently (if enabled)

(Adjust to match your actual implementation.)

---

### `MinLevelForLevelDown` (integer)
**Default:** `65`

Sets the minimum level required for level-down to occur **when** `EnableLevelDownOnDeath` is enabled.

**Example**
- If set to `65`, players below level 65 will not level down on death.

---

## Default Values Summary

| Key | Type | Default |
|---|---|---|
| `EnableXPLossOnDeath` | boolean | `false` |
| `XPLossPercentage` | double | `0.1` |
| `EnableDefaultXPGainSystem` | boolean | `true` |
| `DefaultXPGainPercentage` | double | `0.5` |
| `EnableLevelDownOnDeath` | boolean | `false` |
| `EnableAllLevelsLostOnDeath` | boolean | `false` |
| `MinLevelForLevelDown` | int | `65` |

---

## Related Getters

These are the primary accessors exposed by `GUIConfig`:

- `isEnableXPLossOnDeath()`
- `getXpLossPercentage()`
- `isEnableDefaultXPGainSystem()`
- `getDefaultXPGainPercentage()`
- `isEnableLevelDownOnDeath()`
- `isEnableAllLevelsLostOnDeath()`
- `getMinLevelForLevelDown()`

---

## Example Config Snippet

```json
{
  "EnableXPLossOnDeath": false,
  "XPLossPercentage": 0.1,
  "DefaultXPGainPercentage": 0.5,
  "EnableDefaultXPGainSystem": true,
  "EnableLevelDownOnDeath": false,
  "EnableAllLevelsLostOnDeath": false,
  "MinLevelForLevelDown": 65
}
```
