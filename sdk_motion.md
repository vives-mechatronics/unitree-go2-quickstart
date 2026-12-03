# Go2 SDK motion control

## FSM

![FSM Mode transition](img/go2_fsm.jpg)
[FSM & State Machine Transitions](https://support.unitree.com/home/en/Algorithm_Practice/fsm)

## V2 motion modes

On V2 firmware, `SportModeState.error_code` may contain a motion mode. It is not always an RPC error or API ID.

| Value | Mode |
|---:|---|
| `100` | Agile |
| `1001` | Damping |
| `1002` | Standing Lock |
| `1013` | Balance Standing |
| `1091` | Strike a Pose |

## Pose and stopping

The official pose example repeats this sequence:

```text
Euler(target)
BalanceStand()
short pause
```

On normal exit, send `Euler(0, 0, 0)`. This sets a neutral target. It does not restore the exact starting pose. Wait for the robot and verify its state before changing modes.

Keep these timings separate:

- RPC timeout
- command-loop interval
- physical transition timeout

There is no safe universal delay.

`StopMove()` stops the current motion and resets motion parameters. It does not guarantee a neutral pose, joint lock, or relaxed motors. Do not run automatic recovery when the state is unknown, communication is lost, or a motor fails. Hand control to the operator.

## Controller mappings

See [Controller mappings](sdk_rc_map.md) for controller shortcuts and their corresponding `SportClient` commands.
