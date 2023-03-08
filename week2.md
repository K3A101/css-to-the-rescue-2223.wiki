# Week 2

## Inhoud
- [Wat heb ik allemaal geleerd](https://github.com/K3A101/css-to-the-rescue-2223/wiki/week2#wat-heb-ik-allemaal-geleerd)
- [Scroll-snap](https://github.com/K3A101/css-to-the-rescue-2223/wiki/week2#scroll-snap)
- [Themasessies](https://github.com/K3A101/css-to-the-rescue-2223/wiki/week2#thema-sessies)
- [Eerste CSS Animatie](https://github.com/K3A101/css-to-the-rescue-2223/wiki/week2#eerste-css-animatie)


## Wat heb ik allemaal geleerd

Deze week ben ik begonnen met de eindopdracht. Ik heb tot nu toe de alyout van het prototype te maken. Ik ging dan aan de slag met scroll snap.

### Scroll-snap
Met scroll-snap kun je een vloeinde interactie maken zonder gebruik te maken van Javascript.

Properties die nodig zijn:
- scroll-snap-type
- Scoll snap align
- Overfow

```css
/* Container */
main {
   scroll-snap-type: x mandatory ;
  /* Geef hoe de container gescrold moet worden, in mij geval is het bij de x axis, vertical */
  overflow-x: auto;
  display: flex;
  gap: 1.5em;
  
}
h1 {
    color: var(--black)
}

/* Items */
section {
    /* height: 30rem; */
    scroll-snap-align: center;
    block-size: 80vmin;
    aspect-ratio: 1;
    background-color: var(--white);
}
```

De scroll-snap-type gaat naar de container oftewel de parent en de scroll-snap-align gaat bij de item binnen het. De scroll-snap-type geeft ann hoe de container gescrold moet worden. 


## Thema sessies
Deze week heb ik deelgenomen bj themasessies. 
Die waren:
- Animaties maken met css
- Vormpjes maken met css



### Eerste CSS Animatie 
Om animatie in css te maken, gebruiken we `@keyframes`. Zoals bij animaties programmas bepaal je aantal keyframes en je zeg het wat moet 
gebeuren. 

<img src="https://github.com/K3A101/css-to-the-rescue-2223/blob/main/images/eerste-experimenten.png">
Hier ben ik begonnen met ik begonnen met de eerste tween animaties voor mijn interactieve vuurwerkshows. Het zijn animatie die ik heb geleerd tijdens de thema sessie van Sanne. 

Bij de eerste section heb ik een soort van pixel animatie maken met behulp van box-shadows. Daarna probeer ik de box-shadow te animeren met @keyframes. 

Bij de tweede section heb ik de vierkant op een 3D ruimte gedraaid. Ik heb de property `transform-style: preserve-3d` gebruikt bij. Dus wanneer ik de `transform` property gebruikt het gebeurd het allemaal in een driedimensionale ruimte. Dus bij de tweede section heb je een flip effect met de rotate bij de X-Axis.

<img src="https://github.com/K3A101/css-to-the-rescue-2223/blob/main/images/interactie.png">