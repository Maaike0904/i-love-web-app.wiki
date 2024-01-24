### Installatie React
1. Node.js installeren
2.  ```npm create vite@latest```
3.  Project name: ```react-i-love-web```
4.  Select framework: -> ```React```
5.  Select variant: -> ```Typescript```
6.  ```cd react-i-love-web```
7.  ```npm install```(i)

#### Openen in browser
* Npm run dev

<img width="772" alt="Scherm­afbeelding 2023-11-24 om 21 56 51" src="https://github.com/Maaike0904/i-love-web-app/assets/112861144/68d9dfd6-5ea9-498d-bcff-b47f0e07c360">

> Bron: https://www.youtube.com/watch?v=SqcY0GlETPk&ab_channel=ProgrammingwithMosh

## GSAP animatie
```JS
<script>
// Hier worden de benodigde functies en bibliotheken geïmporteerd. onMounted en onUnmounted zijn lifecycle hooks in Vue, en ref wordt gebruikt om een reactieve referentie te maken.
import { onMounted, onUnmounted, ref } from "vue";
import gsap from "gsap";

// In Vue 3 wordt de setup functie gebruikt voor het instellen van het component. Hier worden de variabelen en lifecycle hooks gedefinieerd.
// Reactive Referentie voor het Hoofdelement:
export default {
  setup() {
    // Er wordt een reactieve referentie genaamd main gemaakt. Dit wordt waarschijnlijk gebruikt om het hoofdelement van de component te vertegenwoordigen.
    const main = ref();

    // De onMounted hook wordt gebruikt om code uit te voeren wanneer het component is gemonteerd op de DOM. Alles binnen deze hook zal worden uitgevoerd zodra het component klaar is om te worden getoond.
    onMounted(() => {

// Hier wordt een animatie gedefinieerd met gsap. Het target van de animatie is alle h1 elementen. De animatie duurt 1 seconde, heeft een vertraging van 1 seconde, begint met een opacity van 0 en een schaal van 0.
// Er zijn nog twee vergelijkbare animaties die verschillende elementen targeten: .blog-button en .project-button. Ze hebben verschillende duur, vertraging, en schaalwaarden.
      gsap.from("h1", {
        duration: 1,
        delay: 1,
        opacity: 0,
        scale: 0,
      });

      gsap.from(".blog-button", {
        duration: 0.5,
        delay: 1,
        scale: 0,
        stagger: 1,
      });

      gsap.from(".project-button", {
        duration: 0.5,
        delay: 2.5,
        scale: 0,
        stagger: 0.5,
      });
    });
  },
};
</script>
```

