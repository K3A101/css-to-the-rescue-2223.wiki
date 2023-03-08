# Week 4 
Dit is de laatste week voor de beeordelingsgesprek. In deze week heb ik  gefocust op de details en puntjes op de i.

## Inhoud
- [Wat heb ik gedaan](https://github.com/K3A101/css-to-the-rescue-2223/wiki/week4#wat-ik-heb-gedaan)
- [Vuurwerk in de park](https://github.com/K3A101/css-to-the-rescue-2223/wiki/week4#vuurwerk-in-de-park)
- [Laatste show: vuurwerk achter de bergen](https://github.com/K3A101/css-to-the-rescue-2223/wiki/week4#laatste-show-vuurwerk-achter-de-berg)
- [Checkbox verbergen in een button](https://github.com/K3A101/css-to-the-rescue-2223/wiki/week4#checkbox-verbergen-in-een-button)


***
## Wat ik heb gedaan
- De laatste vakje gevuld met animatie
- Een beschrijving per vuurwerkshow
- Code opschonen
- Readme Updaten met nieuwe informatie

---
## Vuurwerk in de park
In deze vakje heb ik weer met gradients gewerkt. Met de gradients heb ik een nieuwe landschap gemaakt. Jij kijkt naar een vuurwerkshow terwijl je in de park picnic. De picnic deken is gemaakt met conic gradients die herhaalt. De kleine vuurwerkjes zijn gemaakt met box-shadows die in de verte knippert. 
Als je op de play aanvinkt dan start je een mini vuurwerkje in de voorgrond.
Dus uiteindelijk heb ik een hele omgeving gemaakt. 

![](https://github.com/K3A101/css-to-the-rescue-2223/blob/main/images/picnic-show.png)

Hier is de volledige code voor het animatie:

```css
/* De landschap */
section:nth-of-type(6) {
    position: relative;
    background-image:
        linear-gradient(transparent 0 71%,
            rgb(42, 121, 48) 70% 0),

        radial-gradient(circle at 50% 100%,
            #18dcff,
            #a1bdff,
            #5c20aa);
}

section:nth-of-type(6) article:nth-of-type(1) {
    z-index: 1;
    position: absolute;
    bottom: 0;
    left: 40%;
}
/* Het mini vuurpijl */
section:nth-of-type(6) article:nth-of-type(1) div {
    height: 5em;
    width: 2em;
    background-color: rgb(61, 129, 255);
    transition: 1s, .5s;
    animation-name: vuurpijlen, boom;
    animation-duration: 2s, 1s;
    animation-fill-mode: forwards, forwards;
    animation-iteration-count: 2, 1;
    animation-delay: 0s, 4s;
    animation-direction: alternate;
    animation-play-state: paused;
}

/* Box-shadows vuurwerkjes */
section:nth-of-type(6) article:nth-of-type(2) div {
    width: 1em;
    height: 1em;
    box-shadow:
        2em -10em 0 deeppink,
        5em -5em 0 purple,
        -5em 3em yellow,
        7em 4em indigo;

    background-color: #c8ff00;
    animation-name: box-shadow-vuurwerk;
    animation-duration: 1s;
    animation-iteration-count: infinite;

}

/* Knipperende box-shadow vuurwerk */
@keyframes box-shadow-vuurwerk {

    0%,
    100% {
        box-shadow:
            2em -10em 0 rgb(20, 243, 255),
            5em -5em 0 transparent,
            -5em 3em yellow,
            7em 4em transparent;
    }

    40% {
        box-shadow:
            2em -10em 0 rgb(36, 20, 255),
            5em -5em 0 transparent,
            -5em 3em transparent,
            7em 4em indigo;
    }

    50% {
        box-shadow:
            2em -10em 0 transparent,
            5em -5em 0 purple,
            -5em 3em salmon,
            7em 4em lime;
    }

    70% {background-color: transparent;}
}

@keyframes vuurpijlen {
    0% {
        height: 1em;
        transform: translateY(10%);
    }

    100% {
        height: 8em;
        transform: translateY(-500%);
    }
}

@keyframes boom {
    0% {
        /* opacity: 1; */
        height: 8em;
        width: 5em;
        transform: scale(1) translateY(0%);
    }
    99% {
        opacity: 1;
        transform: scale(2) translateY(-500%);
    }

    100% {
        transform: scale(3);
        filter: blur(30px);
        opacity: 0;

    }
}


/* Het picnic tapijt dingens */
section:nth-of-type(6)>figure {
    position: absolute;
    bottom: -10%;
    left: 20%;
    perspective: 26em;
    transform-style: preserve-3d;
}

/* Het tapijt */
section:nth-of-type(6) figure figure {
    transform: rotateX(70deg);
    block-size: 22em;
    aspect-ratio: 1;
    background-color: #6565d6;

    /* de picnic tapijt */
    background-image:
        conic-gradient(from 45deg,
            white 0% 25%,
            crimson 26% 50%,
            white 51% 75%,
            crimson 76% 100%);

    background-size:
        3em 3em;
}

/* Naam van de vuurwerk */
section:nth-of-type(6) article:nth-of-type(3) {
    perspective: 20em;
    transform-style: preserve-3d;
    position: absolute;
    bottom: 1.5em;
    right: 10em;
}

section:nth-of-type(6) article:nth-of-type(3)>article {
    border-radius: 1em;
    background-color: rgba(255, 255, 255, 0.53);
    color: black;
    padding: 2em;
    transform: rotateX(85deg);
    transition: all 900ms cubic-bezier(0.860, -0.600, 0.065, 1.415);
}

section:nth-of-type(6) article:nth-of-type(3)>article:hover {
    cursor: pointer;
    transform: rotateX(0deg);
}

/* Zorgt ervoor dat de animatie stopt met */
body:has(#play-animation-6:checked) article div {
    animation-play-state: running;
}
```
---
### Laatste show: Vuurwerk achter de bergen
De laatste vuurwerkshow is een combinatie van alle CSS technieken die ik de laatste vier weken had geleerd. Ik hebe gebruikt gemaakt van gradients, 3D transforms en box-shadows. Wat je ziet is vuurwerkshow die plaatsneem achter de bergen. 

De onderdelen:
- De landschap die bestaat uit twee linear gradients, een voor de lucht en de andere voor de grond.
- De bergen,  zijn driekhoeken gevormd door  clip-paths
- De sterrebn gemaakt met kleine witte box-shadows
- De vuurwerk zelf zijn de 3D transform animatie


![](https://github.com/K3A101/css-to-the-rescue-2223/blob/main/images/vakje-7.png)

#### Hier is de code voor het maken van deze onderdeel:
```css

/* het landschap */
section:nth-of-type(7) {
    position: relative;
    background-image:
        linear-gradient(180deg,
            transparent 0 90%,
            rgb(0, 0, 0) 90%),

        linear-gradient(180deg,
            #2c82dd,
            #ff00dd,
            orange)
}

/* Eerste berg */
section:nth-of-type(7) article:nth-of-type(1) {
    bottom: 1em;
    left: 0;
    background-color: black;
    clip-path: polygon(50% 0%, 0% 100%, 100% 100%);
    height: 10em;
    width: 20em;
}

/* Tweede Berg */
section:nth-of-type(7) article:nth-of-type(2) {
    bottom: 1em;
    right: 0;
    background-color: black;
    clip-path: polygon(50% 0%, 0% 100%, 100% 100%);
    height: 20em;
    width: 30em;
}

/* Alle container van de balletjes*/
section:nth-of-type(7) article {
    perspective: 10em;
    transform-style: preserve-3d;
    position: absolute;
}

/* Alle balletjes */
section:nth-of-type(7) article figure {
    width: 5em;
    height: 5em;
    background-color: white;
    background-image:
        linear-gradient(45deg,
            white,
            salmon);
    border-radius: 50%;
}

section:nth-of-type(7) article:nth-of-type(3),
section:nth-of-type(7) article:nth-of-type(4),
section:nth-of-type(7) article:nth-of-type(5) {
    perspective: 10em;
    transform-style: preserve-3d;
    position: absolute;
    animation-name: omhoog-gaan;
    animation-duration: 3s;
    animation-timing-function: linear;
    animation-direction: alternate;
    animation-iteration-count: infinite;
}

/* Eerste balletje */
section:nth-of-type(7) article:nth-of-type(3) {
    bottom: 1em;
    left: 15%;
    z-index: -2;
}

section:nth-of-type(7) article:nth-of-type(3) figure {
    border-radius: 50%;
    transform-origin: top center;
    animation-name: spinnen-1;
    animation-duration: .5s;
    animation-timing-function: linear;
    animation-iteration-count: infinite;
}

/* Tweede balletje */
section:nth-of-type(7) article:nth-of-type(4) figure {
    clip-path: polygon(20% 0%, 0% 20%, 30% 50%, 0% 80%, 20% 100%, 50% 70%, 80% 100%, 100% 80%, 70% 50%, 100% 20%, 80% 0%, 50% 30%);
    border-radius: 50%;
    transform-origin: center left;
    animation-name: spinnen-2;
    animation-duration: .5s;
    animation-timing-function: linear;
    animation-iteration-count: infinite;
}

section:nth-of-type(7) article:nth-of-type(4) {
    animation-delay: 2s;
    bottom: 1.5em;
    left: 50%;
    z-index: -2;
}

/* Derde balletje */
section:nth-of-type(7) article:nth-of-type(5) figure {
    clip-path: inset(5% 75% 15% 10%);
    border-radius: 50%;
    transform-origin: center left;
    animation-name: spinnen-3;
    animation-duration: .5s;
    animation-timing-function: linear;
    animation-iteration-count: infinite;
}

section:nth-of-type(7) article:nth-of-type(5) {
    animation-delay: 3s;
    bottom: 3em;
    right: 6%;
    z-index: -2;
}

/* Sterretjes */
section:nth-of-type(7)>div {
    position: absolute;
    z-index: -2;
    left: 20%;
    top: 20%;
    width: .2em;
    height: .2em;
    aspect-ratio: 1;
    background-color: var(--white);

    box-shadow:
        -2em 5em 0 white,
         5em 7em 0 white,
         1em -3em 0 white,
        19em 6em 0 white,
         8em 3em 0 white,
        25em -2em 0 white,
        5em -2em 0 white,
        -2em 6em 0 white;
}

@keyframes spinnen-1 {
    0% {transform: rotateY(0turn);}
    100% {transform: rotateY(1turn);}
}

@keyframes spinnen-2 {
    0% {transform: rotateX(0turn);}
    100% {transform: rotateX(1turn);}
}

@keyframes spinnen-3 {
    0% {transform: rotateZ(0turn);}
    100% {transform: rotateZ(1turn); }
}

@keyframes omhoog-gaan {
    0% {transform: translateY(0);}
    100% {transform: translateY(-600%);}
}
```
***
### Checkbox verbergen in een button
Ik heb een manier gevonden om een button te gebruiken in plaats van letterlijk een checkbox input element. Wat ik heb gedaan is een label en een `input type="checkbox"` gemaakt met een id. Ik heb daarna de input element verborgen met `display: none`. Als je op de label klikt dan wordt de verborgen checkbox aangevinkt.

```html
 <header>
        <h1>Interactive digital firework showcase </h1>
        <label for="change-modus" id="modus-btn">Change Modus</label>
        <input type="checkbox" id="change-modus">
    </header>
```
```css
/* Button die verander de modus */
/* Verbergt de checkbox */
header input {
  display: none;
}

header label {
    background-color: salmon;
    color: var(--dark-blue);
    position: absolute;
    right: 5em;
    padding: 1em ;
    border-radius: 1em; 
    transition: 1s;
}

header label:hover{
    cursor: pointer;
    background-color: lightsalmon;
}
```

