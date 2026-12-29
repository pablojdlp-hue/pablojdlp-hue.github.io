# Sonidos

Las notas de piano, guitarra, violín y flauta salen del banco de sonidos FluidR3 GM (Frank Wen), en la versión pregrabada de https://github.com/gleitz/midi-js-soundfonts.

Licencia: Creative Commons Attribution 3.0 (https://creativecommons.org/licenses/by/3.0/). Se pueden usar y distribuir citando la fuente, como se hace en la app.

Los sonidos de papel y cartón (`papel`) y los de los objetos, trofeos y puertas (`objetos`, `trofeos` y `puertas`) y el ambiente de las salas (`ambiente`) están hechos para AURIS con `scripts/sonidos_papel.py`, `scripts/sonidos_objetos.py` y `scripts/sonidos_ambiente.py`; no tienen licencia de terceros.

Carpetas: una por timbre (`piano`, `guitarra`, `violin`, `flauta`) y un archivo por nota, de `C3.mp3` a `B5.mp3`.

## Músicos (`musicos`)

- **Instrumentos** (`salterio`, `campanas`, `lira`, que es un arpa popular, `monocordio`, que es un strumstick, `virginal`, que es un clavecín italiano, `bordon`, que es un órgano renacentista, y salterio, arpa, strumstick, flauta y tambor en `canto`): grabaciones reales de la Versilian Community Sample Library, https://github.com/sgossner/VCSL, licencia CC0.
- **`canto/hildegard`:** principio de «O frondens virga», cantado en directo por Makemi en 2006, https://commons.wikimedia.org/wiki/File:O_frondens_2.ogg, dominio público.
- **`canto/alfonso`:** cantiga 100, «Santa Maria, strela do dia», cantada por Makemi, https://commons.wikimedia.org/wiki/File:Santa_Maria.ogg, dominio público. El acompañamiento está hecho para AURIS, a partir de la partitura de Antonio M. Romero Dorado (https://commons.wikimedia.org/wiki/File:CSM_100.png, CC BY-SA 2.5).
- **`canto/guido`, `canto/codax`, `canto/machaut`, `voz_grave` y `voz_aguda`:** voces hechas por ordenador para AURIS con el modelo Kokoro (Apache 2.0) y WORLD. Las melodías son medievales, de dominio público: «Ut queant laxis», «Ondas do mar de Vigo», leída del pergamino Vindel, y «Douce dame jolie».
- **`canto/seikilos`:** «Epitafio de Seikilos», siglo I o II, de dominio público. Voz hecha con el mismo modelo; el acompañamiento es de AURIS.
- **`canto/safo`, `canto/pitagoras`, `canto/enheduanna`:** melodías inventadas para AURIS; la de Safo sigue el ritmo de la estrofa sáfica. Las voces, con el mismo modelo.
- **`organo`:** el mismo órgano renacentista que `bordon`.
- **`canto/palestrina`:** principio del «Kyrie» de la *Missa Papae Marcelli*, de dominio público, leído de la edición en Humdrum incluida en music21. Seis voces hechas con el mismo modelo.
- **`canto/victoria`:** principio de «O magnum mysterium», de dominio público, leído de la edición de Mutopia n.º 244. Al órgano.
- **`canto/mila`:** Pavana II de *El maestro* (1536), de dominio público, leída de la edición de Mutopia. Con la guitarra FluidR3.
- **`canto/cabezon` y `canto/casulana`:** melodías inventadas para AURIS. El órgano, el mismo; la voz, con el mismo modelo, y la guitarra FluidR3.
- **`habla`:** lengua inventada, hecha con el mismo modelo. Las sílabas salen al azar y se descartan las que forman palabras en español, valenciano, inglés, francés, italiano, portugués o alemán.

Se rehacen con `scripts/musica_medieval.py` y `scripts/voces_musicos.py`.
