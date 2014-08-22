**NOTE:**
This document is a design and/or draft drescribing the internal behaviour of Raisin.

In Raisin, you can define what actions are recognized by your game or software, that then can be associated with one or multiple input signals coming from the multimedia provider layer or pseudo inputs, like an AI or input sequence (for demo and alike). This means, that input is broken in two level of input, where the input always comes as a sequence of *pressed* and *release* signal in both case.

**Phisical or direct input** (`DeviceInput`) is the kind of input that comes from your keyboard, mouse or gaming device, through the multimedia layer (like SDL or Allegro). These inputs are always come from the user.

**Game action input** (`GameInput`) is the input that the game defines in the given scenario, like jump, fire, and so on. Raisin will always convert the user inputs to game input but the direct user input will also be available.

## Input Sources ##

There are *input sources* which can be *user input source*, *AI source*, *input sequence source* or custom defined sources. This means that there is an `InputSource` interface, that is implemented by `UserInputSource`, (abstract) `AiInputSource` and `InputSequenceSource` classes.

![Input class diagram sample][1]

## Usage ##

*W.I.P.: Either this should be used in the game logic (and leads to the possible introduction of a static class handling all the sources), or in the controlled object or objects.*



   [1]: images/Input.png "Input class diagram sample"