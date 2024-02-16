CSS bietet nur wenige Events, die eine Animation auslösen und kann Animationen nur begrenzt neu starten. Erst Javascript fügt komplexe Animationen zusammen und kann CSS Keyframes Animationen neu starten starten oder die Animation auslösen, wenn die Animation in den Viewport kommt.


## Beispiel trigger Animation über JS 
```css
.animierteselement{
   /*animation-name: drehen; Animation noch nicht zuweisen! */
    animation-duration: 10s;
    animation-iteration-count:1;
}
@keyframes drehen {
    0% {
        transform: rotate(0deg) scale(1.5) scaleX(0);
        transform-origin: left;
    }

    50% {
        transform: rotate(180deg) scale(1.5) scaleX(1);
        transform-origin: center;
    }
}
```

```js
let collection = document.getElementsByClassName("animierteselement");
        for (let i = 0; i < collection.length; i++) {
            collection[i].style.animationName="drehen";//hier wird die Animation zugewiesen
            collection[i].addEventListener('animationend', (event) => {
                //Hier könnte eine Aktion ausgelöst werden, wenn die Animation fertig ist
            });
        }

```


# Tutorials
https://www.mediaevent.de/javascript/css-animation.html
