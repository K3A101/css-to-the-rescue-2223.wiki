# Week 3

## Inhoud
- [Wat heb ik gedaan](https://github.com/K3A101/css-to-the-rescue-2223/wiki/week4#wat-ik-heb-gedaan)
- [Vuurwerk in de park](https://github.com/K3A101/css-to-the-rescue-2223/wiki/week4#vuurwerk-in-de-park)
- [Laatste show: vuurwerk achter de bergen](https://github.com/K3A101/css-to-the-rescue-2223/wiki/week4#laatste-show-vuurwerk-achter-de-berg)
- [Checkbox verbergen in een button](https://github.com/K3A101/css-to-the-rescue-2223/wiki/week4#checkbox-verbergen-in-een-button)

***
## Wat heb ik gedaan:
- Geëxperimenteerd met motion path
- Opstapelende geanimeerde Gradients
- interactie tovoegen
- Inter lettertype gebruikt voor het project
- Ervoor zorgen dat de animatie speelt waanneer de checkbox aangevinkt is. 


## Gradients
In de volgende vakjes van mijn vuurwerk showcase ging ik meer experimenteren met gradients. Ook heb ik de gradients geanimeerd en verschillende nieuwe dingen geleerd. Eerst heb ik een onderzoek gedaan over gradients in css om de samenstelling  van de properties beter te begrijpen en daarna in de schowcase te implementeren. Verder heb ik ook de workshop over gradients deelgenomen om meer gericht kennis krijgen. 

Hieronder zijn verschillende experimenten die ik heb geprobeerd:


### 6 gradients
- `Linear-gradient()`
- `radial-gradient()`
- `conic-gradient()`
- `repeating-linear-gradient()`
- `repeating-radial-gradient()`
- `repeating-conic-gradient()`

Om de gradients te animeren kan ik de position en de size animeren. 

## Opstapelende gradients
Bij de opstapelende gradients ging ik animeren met gradients. Het is vakje met een regenboog bal, met achteraan drie soorten linear gradients. De twee diagonale linear gradients hebben harde lijnen en zijn kleiner. Verder heb je de normale linear gradient die heen en weer beweegt. 

![Regenboog bal](https://github.com/K3A101/css-to-the-rescue-2223/blob/main/images/gradient-v3.png)

Hier is de code:
```css
section:nth-of-type(4) h1 {
    background-color: rgba(0, 0, 0, 0.374);
    padding: 1em;
    border-radius: 1em;
}

/* Gradients  achtergrond*/
section:nth-of-type(4) {
    background-color: var(--dark-blue);
    background-image:
        /* twee linear gradient diagonaal gepostioneerd met harde lijnen. Geef een diagonale vierkant effect */
        linear-gradient(45deg,
            darkblue 0 25%,
            transparent 25% 50%,
            darkblue 50% 75%,
            transparent 75% 100%),

        linear-gradient(-45deg,
            darkblue 0 25%,
            transparent 25% 50%,
            darkblue 50% 75%,
            transparent 75% 100%),

        linear-gradient(darkblue,
            purple,
            deeppink,
            orange,
            yellow);

    background-position: left top;
    animation: draaiende-gradient 10s linear infinite;
    background-size:
        /* Het background-sizes staan op  */
        2em 2em,
        2em 2em,
        200% 200%;
    animation-play-state: paused;
}

@keyframes draaiende-gradient {
    0% { background-position: top left; }
    100% { background-position: bottom right; }
}

section:nth-of-type(4)>figure {
    position: absolute;
    bottom: 0;
    left: 50%;
    animation-name: omhoog;
    animation-duration: 1s;
    animation-iteration-count: infinite;
    animation-timing-function: linear;
    animation-direction: alternate;
    animation-fill-mode: forwards;
    animation-play-state: paused;
}

@keyframes omhoog {
    0% {  transform: translateY(0); }
    100% { transform: translateY(-500%); }
}

/* De regenboog bal */
section:nth-of-type(4) figure figure {
    width: 5em;
    height: 5em;
    aspect-ratio: 1;
    border-radius: 50%;
    background:
        /* Gradient voor de bal */
        radial-gradient(circle at top left,
            crimson,
            yellow,
            lime,
            dodgerblue,
            purple,
            crimson,
            yellow,
            lime,
            dodgerblue);


    animation-name: rainbow;
    animation-duration: 3s;
    animation-iteration-count: infinite;
    animation-timing-function: linear;
    animation-direction: alternate;
    animation-play-state: paused;
}

/* Met de background-radient zoomt de background van 100% naar 100% */
@keyframes rainbow {
    0% { background-size: 100%;}
    50% {transform: scale(5);}
    100% { background-size: 400%; }
}

```
***
### Geanimeerde gradient op tekst.
Tot nu heb ik gradients gebruikt bij de achtergrond van een container. Het is ook mogelijk om gradient te plaatsen als achtergrondkleur van tekst. Ik heb hiervoor `background-clip` gebruikt. Met background clip is het mogelijk om complexere achtergronden te creëren als tekst kleur. Zoals bijvoorbeeld een background-image, patronenen, bewegende kleuren etc. Voor  mijn eigen werk heb ik geanimeerde kleurverloop geplaatst die zich activeert wanneer de gebruiker op de tekst met zijn muis hovert. Hieronder laat ik de volledige code zien die ik heb gebruikt.

#### HTML
```html
 <header>
        <h1>Interactive digital firework showcase </h1>
        <label for="change-modus" id="modus-btn">Change Modus</label>
        <input type="checkbox" id="change-modus">
    </header>

```
#### CSS
```css
header {
    display: grid;
    place-items: center;
}

/* De titel: Interactive firework showcase */
header h1 {
       background-image: linear-gradient(45deg,
            crimson,
            darkorange,
            gold,
            limegreen,
            dodgerblue,
            blueviolet,
            crimson,
            darkorange,
            gold,
            limegreen,
            dodgerblue,
            blueviolet,
            crimson);

    /* De background ga naaŕde text */
    -webkit-text-fill-color: transparent;
    -webkit-background-clip: text;
    background-clip: text;
    color: black;
    font-size: 3vw;
    padding: .5em;
    animation: gradient-text 1s linear infinite;
    background-position: left top;
    background-size: 200% 200%;
    animation-play-state: paused;
}

header h1:hover {
    cursor: pointer;
    animation-play-state: running;
}

@keyframes gradient-text {
    0% {
        background-position: left top;
    }

    100% {
        background-position: right bottom;
    }
}
```

![geanimeerde gradient titel](https://github.com/K3A101/css-to-the-rescue-2223/blob/main/images/poster-voor-readme.png)