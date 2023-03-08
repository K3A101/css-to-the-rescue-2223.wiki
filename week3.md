# Week 3

Gedaan:
- motion-path
- gradients
- interactie tovoegen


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

## Vuurwerk in de park
In deze vakje heb ik weer met gradients gewerkt. Met de gradients heb ik een nieuwe landschap gemaakt. Jij kijkt naar een vuurwerkshow terwijl je in de park picnic. De picnic deken is gemaakt met conic gradients die herhaalt. De kleine vuurwerkjes zijn gemaakt met box-shadows die in de verte knippert. 
Als je op de play aanvinkt dan start je een mini vuurwerkje in de voorgrond.
Dus uiteindelijk heb ik een hele omgeving gemaakt. 

![](https://github.com/K3A101/css-to-the-rescue-2223/blob/main/images/picnic-show.png)
)
