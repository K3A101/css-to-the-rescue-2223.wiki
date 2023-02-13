# Week 2

## Wat heb ik alemaal Geleerd

Deze week ben ik begonnen met de eindopdracht. Ik heb tot nu toe de alyout van het prototype te maken. Ik ging dan aan de slag met scroll snap.

### Scroll-snap
Met scrollsnap kun je een vloeinde interactie maken zonder gebruik te maken van Javascript.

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

De scroll-snap-type gaat naar de container oftewel de parent en de 

