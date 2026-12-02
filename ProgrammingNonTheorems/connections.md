# Connections: Programming Non-Theorems

This folder is a bridge from theorem-like ideas to possible software
representations. It currently contains an exploratory
[Object Logic note](ObjectLogic/objectlogic.md), which imagines objects as
stateful functions or controllers that receive inputs, change state, and
coordinate with other objects.

## From concepts to inspectable systems

The note raises implementation questions rather than specifying a finished
language: how should a program represent state, uncertainty, feedback, and
the relation between a rule and its observed result?

- [Ponegation](../LaegnaTheorems/Ponegation/index.md) is a nearby conceptual
  source for representing more than a single true/false state.
- [The Zero Point of Logic and Reaction](../Mathematecs/zeropoint.md) asks
  how a logical condition relates to the response that follows.
- [LaeGOS-Alpha](https://github.com/tambetvali/LaeGOS-Alpha) is a useful
  implementation contrast: its
  [DataCore documentation](https://github.com/tambetvali/LaeGOS-Alpha/blob/main/README.md)
  describes generators, canonical data, and tests that check reproducible
  outputs.
- [LaegnaDocumentation's OpenCode-LaGOS materials](https://github.com/tambetvali/LaegnaDocumentation/tree/main/Docs/OpenCode-LaGOS)
  provide additional documentation on representing the Laegna system in
  code. The
  [physics and scale associations note](https://github.com/tambetvali/LaegnaDocumentation/blob/main/Docs/OpenCode-LaGOS/05-physics-and-scale-associations.md)
  is especially useful for keeping numeric values separate from their
  interpretive labels.
- [LaeLogecsLogex](https://github.com/tambetvali/LaeLogecsLogex) explores
  automation of Logecs/Logex ideas.

## A practical way to explore

Use the Object Logic note to identify a proposed concept, then look for an
implementation with explicit inputs, outputs, data formats, and tests. A
working program can show that a representation is consistent and
reproducible; it does not by itself establish the broader mathematical,
physical, or philosophical claims associated with that representation.

For the overall map, see [repository connections](../connections.md) and the
[Laegna theorem-family map](../LaegnaTheorems/connections.md).
