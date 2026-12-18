# blank-slate

Answer from model weights alone: no tools, skills, repo context, history, or
house style.

## Why

An agent's answer blends model knowledge with retrieved files, tool output, and
repo conventions. That blend is fine for work and useless for measuring what the
model knows by itself. This skill removes the blend.

## Usage

```
blank slate: what changed in Python 3.13's free-threading model?
```

```
no tools — from memory, what's the default isolation level in Postgres?
```

## Limit

A skill cannot remove the system prompt; that is a harness change. It can drop
everything else.
