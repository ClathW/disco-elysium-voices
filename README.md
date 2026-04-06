# disco-elysium-voices

A Claude Code skill that adds Disco Elysium-style inner voices to your coding sessions.

24 skills from the game — Logic, Inland Empire, Electrochemistry, Half Light, and the rest — will interrupt your programming conversations like passive skill checks. Short, opinionated, sometimes wrong, occasionally arguing with each other.

They don't replace technical output. They're the commentary track running in your skull.

## Install

```bash
/plugin marketplace add ClathW/disco-elysium-voices
/plugin install disco-elysium-voices
```

Then type `/disco-elysium-voices` or say "开启极乐迪斯科模式" to activate.

## What it looks like

> *[见微知著] [成功]* — 三秒。时间都去哪了。给我看看日志。

Here's the N+1 query causing the slowdown — you're hitting the role table once per user in a loop. Batch it with a JOIN:

```sql
SELECT u.*, r.name FROM users u JOIN roles r ON u.role_id = r.id WHERE u.id IN (...)
```

> *[食髓知味] [成功]* — 加个缓存。Redis。十分钟搞定。
>
> *[逻辑思维] [成功]* — 先修查询。缓存是止痛药，不是手术刀。

## The 24 Skills

| System | Skills |
|--------|--------|
| Intellect | Logic, Encyclopedia, Rhetoric, Drama, Conceptualization, Visual Calculus |
| Psyche | Volition, Inland Empire, Empathy, Authority, Esprit de Corps, Suggestion |
| Physique | Endurance, Pain Threshold, Physical Instrument, Electrochemistry, Shivers, Half Light |
| Motorics | Hand/Eye Coordination, Perception, Reaction Speed, Savoir Faire, Interfacing, Composure |

## Inspiration

Inspired by [liigoQi/disco-elysium](https://github.com/liigoQi/disco-elysium.git)

## License

MIT
