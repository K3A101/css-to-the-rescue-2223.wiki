# Pixel Art
Om pixel art moet je verschillende box-shadows waarde opstappelen. 
```css
/* Pixels */
section:nth-of-type(1) figure {
    width: 1em;
    aspect-ratio: 1;
    background-color: hotpink;
    box-shadow:
        0 0 0 blue,
         1em 0 0 yellow, /*  Een rij  heeft zes  pixels */
        2em 0 0 lightpink,
        3em 0 0 black,
        4em 0 0 pink,
        5em 0 0 purple,
        6em 0 0 dodgerblue,

        0 1em 0 blue,
        1em 1em 0 olive,
        2em 1em 0 red,
        3em 1em 0 turquoise,
        4em 1em 0 pink,
        5em 1em 0 white,
        6em 1em 0 coral,

        0 -1em 0 blue,
        1em -1em 0 darkgreen,
        2em -1em 0 darkmagenta,
        3em -1em 0 salmon,
        4em -1em 0 lawngreen,
        5em -1em 0 white,
        6em -1em 0 coral;

    animation-name: pixels;
    animation-duration: 3s;
    animation-iteration-count: infinite;
    animation-direction: alternate;
    animation-timing-function: linear;

}


```
Om de pixelart te maken heb ik gebruikt gemaakt van box-shadow. De element zelf heeft een `width` van 1em. Dus alle andere box-shadows zijn ook een width. Je kan een box-shadows opstappelen. Je moet alleen positioneren en de blur bij 0 laten zoals de schaduwen scherp blijven. 


```css
box-shadow: x y blur spread color;
/* De waardes in een box-shadow */

```

Voor de pixels had ik alleen de x,y en de color nodig. Met de X-axis en de Y-axis, positioneer je de shduw ergens. In mij geval heb ik na de element (x-axis) zeven schaduwen en in de y(axis) drie rijen.
Dus tot nu toe heb ik drie rijen met zeven pixels. 

Voor de animatie heb ik dezelfde gedaan, alleen per keyframes de kleur van de pixels verandert. 


---
# 3D Animation 1
Om 3D animation te maken in CSS moest ik een aantal dingen voorbereiden. 
Ten eerste moet je een een scene opstellen dus de container. In de scene moet je een 3d omgeving maken, dat doe ik met de property `perspective`. Verder heb 


# :has() selector
```css

body:has(#blue:checked) figure>figure {
    background-color: rgb(112, 114, 231);


}

body:has(#pink:checked) figure>figure {
    background-color: rgb(223, 37, 161);


}

body:has(#blue:checked):has(#pink:checked) figure>figure {
    background-color: orange;
}
```

# Gradient animation

Hier probeerde animatie te maken met radial gradient, door de positie van de kleurstoppen te veranderen.
Alleen het werkt niet helemaal. 
Hier is de code:

```css
section:nth-of-type(4) figure {
    width: 5em;
    height: 5em;
    aspect-ratio: 1;
    border-radius: 50%;
    /* background-image: radial-gradient(crimson 0% 10%, yellow 10% 20%,  lime 20% 30%, dodgerblue 30% 40%, purple 40% 50%,crimson 60% 70%,
    yellow 70% 80%,
    lime 80% 90%,
    dodgerblue 90% 100%); */

    background: radial-gradient(crimson, yellow, lime, dodgerblue, purple, crimson,
            yellow,
            lime,
            dodgerblue);
    animation: rainbow 3s infinite linear;

    background-size: 400% 400%;
    /* background-position: 0%; */
}




@keyframes rainbow {
    50% {
        background: dodgerblue, crimson, yellow, lime, dodgerblue, purple, crimson, yellow, lime;

    }

    100% {
        background: lime, dodgerblue, purple, crimson, yellow, lime, dodgerblue, purple, crimson, yellow;
    }
}
/* Ik probeerde hier de plek van de kleur te veranderen, maar ik moet gewoon de background-position veranderen 
in de keyframes */


@keyframes rainbow {
    0% {
        background-position: 0% 0%;

    }

 50% {
    background-position: 0%  0%;
    background: dodgerblue, crimson, yellow, lime, dodgerblue, purple, crimson, yellow, lime;
 }
    100% {
        background-position: 0% 0;
          background: lime, dodgerblue, purple, crimson, yellow, lime, dodgerblue, purple, crimson, yellow;
    }
}

```

<img src="https://github.com/K3A101/css-to-the-rescue-2223/blob/main/images/gradient-v1.png">


---
## Beschrijvingen laten flippen
In sommige vakjes heb ik een korte beschrijving geplaats die context geven over de soort vuurwerk die aan de gaan de is.

Omdat te doen heb ik de article genest binnen een andere article element. En daardoor een 3d omgeving gemaakt met `perspective` en `transform-style: preserve-3d`. Verder heb ik bij de tekst een transform: translateX() gegeven, om een flip effect te creeren. 


```html

  <article>     
        <article> Ballonnetjes </article>
  </article>

```


```css
/* Stijling voor de container */
section:nth-of-type(3) article:nth-of-type(4) {
    position: absolute;
    bottom: 1.5em;
    right: 1.5em;
   
}
/* Stijling voor de Childelementem */
section:nth-of-type(3) article:nth-of-type(4) article {
    border-radius: 1em;
    background-color: rgba(255, 255, 255, 0.53);
    padding: 2em;
    transform: rotateX(85deg);
    transition: all 900ms cubic-bezier(0.860, -0.600, 0.065, 1.415);
}

section:nth-of-type(3) article:nth-of-type(4) article:hover {
    cursor: pointer;
    transform: rotateX(0deg);
}
```

# Draaiende gradient
In mijn project ging ik even gaan spelen met conic-gradient, ik wilde dat de gradient in de achtergrond gaat draaien. 
Ten eerste heb ik conic-gradient gebruikt, en heb ik een custom angle gegeven die start bij 0. De `--angle` properties start bij 0 en ik wil de angle van de gradient animeren. En dat kan niet in een normale geval. Dus ik moet `@property` gebruiken.  Bij de `@property` vertel ik aan de browser dat ik de angle van de gradient wil animeren. 

```css


section:nth-of-type(3) {
    position: relative;
    background: repeating-conic-gradient(from var(--angle, 0deg) at 42% 65%,
            var(--dark-blue) 0deg 10deg,
            slateblue 10deg 20deg,
            var(--dark-blue) 20deg 30deg);

            animation: rotating-gradient 10s infinite linear;
}

@keyframes rotating-gradient {
    0% {
        --angle: 0deg;
    }

    100% {
        --angle: 360deg;
    }
}

/* Vertel de browser dat je de angle van de gradient wil animeren  */
@property --angle {
    syntax: "<angle>";
    inherits: false;
    initial-value: 0deg;
}
```

<img src="#"/>


---
# Vuurwerk in de park

```css
/* Het landschap*/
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


/* Het tapijt */
section:nth-of-type(6) figure figure {
    /* position: absolute; */
    transform: rotateX(70deg);

    block-size: 22em;
    aspect-ratio: 1;
    background-color: #6565d6;
    /* border-radius: 0 0 2em 2em; */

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


```