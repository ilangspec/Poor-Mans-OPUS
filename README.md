# Poor Man's Opus

DeepSeek Reasoner ($2.19/M tokens) performing at Claude Opus ($15/M tokens) level.

Not fine-tuning. Not RAG. Just a SOUL file written in I-Lang.

## What This Is

An OpenClaw skill that injects behavioral DNA into DeepSeek Reasoner via I-Lang protocol. The model stops hedging, stops refusing, stops padding. It thinks before speaking, confirms before acting, and outputs at the density of a $15 model for $2.

## How It Works

```
Model (DeepSeek Reasoner)
 + SOUL.md (I-Lang ::GENE{} declarations)
 + owner-profile.md (context injection)
 = Output quality indistinguishable from Opus 4.6
```

The thesis: model capability is not the bottleneck. Instruction quality is. I-Lang eliminates the gap.

## Install

```bash
# OpenClaw
openclaw skill install poor-mans-opus

# Manual
cp SOUL.md ~/.openclaw/skills/poor-mans-opus/
openclaw gateway restart
```

## Cost Comparison

| | Claude Opus 4.6 | DeepSeek Reasoner + SOUL |
|---|---|---|
| Input | $15/M tokens | $1.10/M tokens |
| Output | $75/M tokens | $2.19/M tokens |
| Quality | Baseline | Comparable |
| Install | API key | One SOUL file |

## Why It Works

I-Lang's `::GENE{}` declaration syntax defines behavioral identity at the instruction layer, not the model layer. Same protocol, different substrate, same output.

This is the core thesis of [I-Lang](https://ilang.ai): protocol determines performance, not model.

## Built With

- [I-Lang Protocol](https://ilang.ai) — AI-native communication protocol
- [OpenClaw](https://github.com/open-claw/open-claw) — AI skill runtime
- [DeepSeek Reasoner](https://api.deepseek.com) — Base model

## License

MIT
