> **Note (2026-12-10):** this analysis covers the first 564 styles; the dataset now has over 1,000.

# What to type instead of "Chopin style"

**47 names this catalogue used to carry in its style prompts, and the words that replaced them.**

AI music generators' style fields don't accept artist names. A prompt that leans on one — *Chopin style*, *Bruno Mars style*, *Eno-style ambient* — asks the model for something it has been told not to give. Until this release, 47 of the 564 recipes in this repo did exactly that. This page is the fix, and the method behind it, so you can apply it to your own prompts.

## The method: a name is a shortcut for four things

When someone writes *Chopin style*, they don't mean the man. They mean a bundle the name stands for. Unpack the bundle and you get words the model can actually use:

1. **Era** — when the sound was made. *Romantic-era*, *1970s*, *late-18th-century*.
2. **Place** — where it was made. *Viennese*, *Addis Ababa*, *Parisian*, *Detroit*.
3. **Technique** — how it was made. *tape loops*, *process music*, *hot-club swing*, *spectralist*.
4. **Setting** — where it was heard. *salon*, *ballroom*, *festival*, *studio orchestra*.

Two of the four are usually enough. *Chopin style* became **Romantic-era salon nocturne**: era plus setting, and the piano, rubato and lyrical line are already elsewhere in the prompt. *Eno-style ambient* became **generative tape-loop ambient**: pure technique, which is what the name was pointing at in the first place.

## Three patterns worth stealing

- **Pairs of composers collapse into a school.** *Bach-Vivaldi style* → **High Baroque concerto style**. *Debussy-Ravel style* → **French Impressionist style**. When you need two names, you are describing a movement; name the movement.
- **Performers collapse into a technique.** *Tony Allen-style drums* → **polyrhythmic hi-hat-driven drumming**. *Beach Boys vocals* → **stacked falsetto harmonies**. Say what the hands and voices do.
- **Brands and events collapse into a context.** *Eurovision-style pop* → **pan-European contest pop**. *Disney-style dream ballad* → **musical-theatre dream ballad**. The context carries the same promise without the trademark.

## The full list

| Style | Family | Before | After |
|---|---|---|---|
| [Adagio para Cuerdas](https://musaisong.app/en/style/adagio-cuerdas) | Hall of Centuries | ~~Barber style~~ | **American neo-romantic string elegy** |
| [Afrobeat (Fela)](https://musaisong.app/en/style/afrobeat-fela) | Distant Worlds | ~~Tony Allen-style drums~~ | **polyrhythmic hi-hat-driven drumming** |
| [Alt-Country](https://musaisong.app/en/style/plv-alt-country) | Dust and Highway | ~~No Depression era spirit~~ | **90s insurgent-country spirit** |
| [Ambient](https://musaisong.app/en/style/ambient) | Breathing Silence | ~~Eno-style ambient~~ | **generative tape-loop ambient** |
| [Atonal / Serialismo](https://musaisong.app/en/style/atonal-serialismo) | The Edge of the Map | ~~Schoenberg-Webern style~~ | **Second Viennese School serialism** |
| [Balada "I Want" (estilo cuento)](https://musaisong.app/en/style/balada-i-want) | Ballads That Break the Sky | ~~Disney-style dream ballad~~ | **musical-theatre dream ballad** |
| [Ballet Clásico](https://musaisong.app/en/style/ballet-clasico) | Hall of Centuries | ~~Tchaikovsky style~~ | **late-Romantic Russian ballet score** |
| [Barroco para Clavecín](https://musaisong.app/en/style/barroco-clavecin) | Hall of Centuries | ~~Bach-Vivaldi style~~ | **High Baroque concerto style** |
| [Cantata Barroca](https://musaisong.app/en/style/cantata-barroca) | Hall of Centuries | ~~Bach style~~ | **Lutheran High Baroque style** |
| [Canzone Italiana](https://musaisong.app/en/style/canzone-italiana) | Rain Romance | ~~Sanremo-style romantic ballad~~ | **classic Italian festival ballad** |
| [Cowboy Western](https://musaisong.app/en/style/plv-cowboy-western) | Dust and Highway | ~~Morricone-tinged frontier~~ | **spaghetti-western frontier** |
| [Deconstructed Club](https://musaisong.app/en/style/deconstructed-club) | The Edge of the Map | ~~SOPHIE-PC Music style~~ | **hyper-glossy synthetic pop textures** |
| [Espectralismo](https://musaisong.app/en/style/spectral-music) | The Edge of the Map | ~~Grisey style~~ | **French spectralist technique** |
| [Ethio-Jazz](https://musaisong.app/en/style/ethio-jazz) | Distant Worlds | ~~Mulatu Astatke style~~ | **1970s Addis Ababa jazz** |
| [Europop](https://musaisong.app/en/style/europop) | Summer Sun | ~~Eurovision-style pop~~ | **pan-European contest pop** |
| [Fourth World](https://musaisong.app/en/style/fourth-world) | The Edge of the Map | ~~Jon Hassell style~~ | **harmonized electronic trumpet drones** |
| [Funk-Pop](https://musaisong.app/en/style/funk-pop) | Summer Sun | ~~Bruno Mars style~~ | **modern retro-funk showmanship** |
| [Fusión Balcánica de Cine](https://musaisong.app/en/style/balkan-cine-fusion) | Distant Worlds | ~~Bregović film style~~ | **Balkan brass film-score energy** |
| [Gypsy Jazz](https://musaisong.app/en/style/gypsy-jazz) | Smoke and Midnight | ~~Django-style manouche~~ | **1930s Parisian hot-club swing** |
| [Heartland Rock](https://musaisong.app/en/style/plv-heartland-rock) | Dust and Highway | ~~Springsteen-era spirit~~ | **80s American heartland spirit** |
| [Himno Coral Clásico](https://musaisong.app/en/style/himno-coral-clasico) | Hall of Centuries | ~~Handel Hallelujah style~~ | **Baroque oratorio grandeur** |
| [IDM](https://musaisong.app/en/style/idm) | The Edge of the Map | ~~Aphex-Autechre style~~ | **90s braindance electronica** |
| [Impresionismo](https://musaisong.app/en/style/impresionismo) | Hall of Centuries | ~~Debussy-Ravel style~~ | **French Impressionist style** |
| [Lied Romántico](https://musaisong.app/en/style/lied-romantico) | Hall of Centuries | ~~Schubert style~~ | **early-Romantic Viennese art song** |
| [Marcha Triunfal](https://musaisong.app/en/style/marcha-triunfal) | Hall of Centuries | ~~Verdi Aida style~~ | **Italian grand-opera triumphal march** |
| [Minimalismo](https://musaisong.app/en/style/minimalismo) | Breathing Silence | ~~Reich-Glass style~~ | **1970s New York minimalism** |
| [Minimalismo Clásico](https://musaisong.app/en/style/minimalismo-clasico) | Hall of Centuries | ~~Glass-Reich-Richter style~~ | **post-minimalist cinematic repetition** |
| [Motown Pop](https://musaisong.app/en/style/motown-pop) | Summer Sun | ~~Motown Pop (as the opening tag)~~ | **Classic Soul-Pop** |
| [Música Aleatoria](https://musaisong.app/en/style/musica-aleatoria) | The Edge of the Map | ~~John Cage style~~ | **1950s American experimental indeterminacy** |
| [Música Sacra Renacentista](https://musaisong.app/en/style/musica-sacra-renacentista) | Hall of Centuries | ~~Palestrina style~~ | **Roman Renaissance polyphony** |
| [Neoclasicismo](https://musaisong.app/en/style/neoclasicismo) | Hall of Centuries | ~~Stravinsky-Prokofiev style~~ | **early-20th-century neoclassical wit** |
| [Nocturno para Piano](https://musaisong.app/en/style/nocturno-piano) | Hall of Centuries | ~~Chopin style~~ | **Romantic-era salon nocturne** |
| [Obertura Festiva](https://musaisong.app/en/style/obertura-festiva) | Hall of Centuries | ~~Shostakovich style~~ | **Soviet-era festive orchestral brilliance** |
| [Oratorio](https://musaisong.app/en/style/oratorio) | Hall of Centuries | ~~Handel-Bach style~~ | **High Baroque sacred style** |
| [Piano Romántico Virtuoso](https://musaisong.app/en/style/piano-romantico-virtuoso) | Hall of Centuries | ~~Liszt style~~ | **19th-century virtuoso showpiece** |
| [Poema Sinfónico](https://musaisong.app/en/style/poema-sinfonico) | Hall of Centuries | ~~Strauss-Liszt style~~ | **late-Romantic tone poem** |
| [Réquiem](https://musaisong.app/en/style/requiem) | Hall of Centuries | ~~Mozart-Verdi style~~ | **Classical-to-Romantic requiem tradition** |
| [Score Cinematográfico Clásico](https://musaisong.app/en/style/score-cinematografico-clasico) | Hall of Centuries | ~~classic Hollywood style~~ | **1940s golden-age studio orchestra** |
| [Sonata Clásica](https://musaisong.app/en/style/sonata-clasica) | Hall of Centuries | ~~Mozart-Beethoven style~~ | **late-18th-century Viennese Classical style** |
| [Soul Clásico](https://musaisong.app/en/style/soul-clasico) | Rain Romance | ~~Motown-style~~ | **60s Detroit soul sound** |
| [Suite Orquestal](https://musaisong.app/en/style/suite-orquestal) | Hall of Centuries | ~~Holst-Grieg style~~ | **late-Romantic programmatic suite** |
| [Surf Pop](https://musaisong.app/en/style/surf-pop) | Summer Sun | ~~carefree Beach Boys vocals~~ | **carefree stacked falsetto harmonies** |
| [Vals Vienés](https://musaisong.app/en/style/vals-vienes) | Hall of Centuries | ~~Strauss style~~ | **19th-century Viennese ballroom** |
| [World Fusion Cinemática](https://musaisong.app/en/style/world-fusion-cinematica) | Distant Worlds | ~~Dead Can Dance style~~ | **neoclassical darkwave world fusion** |
| [Zeuhl](https://musaisong.app/en/style/zeuhl) | The Edge of the Map | ~~Magma style~~ | **70s French avant-prog intensity** |
| [Ópera Bel Canto](https://musaisong.app/en/style/opera-bel-canto) | Hall of Centuries | ~~Rossini-Bellini style~~ | **early-19th-century Italian bel canto** |
| [Ópera Verista](https://musaisong.app/en/style/opera-verista) | Hall of Centuries | ~~Puccini style~~ | **Italian verismo lyricism** |

## What stayed, and why

- **Rock in Opposition** stays in the Avant-Prog prompt. It is the name of a movement, not of a person or a band.
- **Motown Pop** stays as the *page name* of one style, because it is how people search for that sound. Its prompt no longer uses the word.
- Genre words that began as places or eras — *Weimar cabaret*, *Polynesian exotica*, *Soviet-era* — stay. They describe a sound, not who made it.

## Found one we missed?

Open an issue with the **Settings correction** form, or add it to the pinned thread [Where the settings fail](https://github.com/samuelgrupolimex-prog/ai-music-style-recipes/issues/2). Corrections land at the source and reach every format on the next weekly sync.

---

*The recipes come from the catalogue behind MUSAI Song, which turns a personal story into a finished sung song: <https://musaisong.app/en/styles>. This page and the data are public domain (CC0 1.0).*
