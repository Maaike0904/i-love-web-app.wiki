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
import { onMounted, onUnmounted, ref } from "vue";
import gsap from "gsap";

export default {
  setup() {
    const main = ref();

    onMounted(() => {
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

