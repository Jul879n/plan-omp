# plan-omp

Decision-complete planning skill for [Hermes Agent](https://github.com/NousResearch/hermes-agent): explore read-only, write a plan another agent could execute with zero design decisions, get approval, then execute it step by step with real verification.

## Install

```
hermes skills install Jul879n/plan-omp/skills/plan-omp
# or
clawhub install plan-omp
```

## Use

```
plan-omp <task>
```

Works on its own, or together with the `hermes-plan-mode` plugin, which adds hook-enforced write blocking.

## Credit

Adapted from the /plan mode of oh-my-pi (MIT, https://github.com/can1357/oh-my-pi).

## License

MIT
