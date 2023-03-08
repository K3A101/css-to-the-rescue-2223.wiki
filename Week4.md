# Week 4 
Dit is de laatste week voor de beeordelingsgesprek. In deze week heb ik  gefocust op de details en puntjes op de i.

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
### Laatste show: Vuurwerk achter de berg
De laatste vuurwerkshow is een combinatie van alle CSS technieken die ik de laatste vier weken had geleerd. Ik hebe gebruikt gemaakt van gradients, 3D transforms en box-shadows. Wat je ziet is vuurwerkshow die plaatsneem achter de bergen. 

De onderdelen:
- De landschap die bestaat uit twee linear gradients, een voor de lucht en de andere voor de grond.
- De bergen,  zijn driekhoeken gevormd door  clip-paths
- De sterrebn gemaakt met kleine witte box-shadows
- De vuurwerk zelf zijn de 3D transform animatie


![](https://github.com/K3A101/css-to-the-rescue-2223/blob/main/images/vakje-7.png)

