### Lettura degli input inviati tramite la radio

E' possibile leggere i segnali utilizzando il protocollo i-bus, le specifiche possono essere trovate a questa pagina [ibus](http://blog.dsp.id.au/posts/2017/10/22/flysky-ibus-protocol/)

Per il progetto della macchina radiocomandata è stato utilizzato il protocollo PPM, secondo le seguenti specifiche [PPM](https://en.wikipedia.org/wiki/Pulse-position_modulation)

## Canali PPM
```c
// PPM Channels
const byte rightStick_LeftRight = 1;
const byte rightStick_UpDown    = 2;
const byte leftStick_UpDown     = 3;
const byte leftStick_LeftRight  = 4;
const byte VRA                  = 5;
const byte VRB                  = 6;
```