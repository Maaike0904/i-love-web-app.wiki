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

## GSAP couse YouTube
### [Course 1](https://www.youtube.com/watch?v=07-C8p3dSjw&list=PLSkIx8U0TMvgH2PEokYLIxofdb1L9cJjz&index=2&ab_channel=snorklTV):
```JS
gsap.to("h1", {x:400});
```
Met deze ene regel verplaats je de H1 op de x-as met 400 pixels naar rechts.

### [Course 2](https://www.youtube.com/watch?v=u4hHfLrb7iQ&list=PLSkIx8U0TMvgH2PEokYLIxofdb1L9cJjz&index=3&ab_channel=snorklTV)
<img width="401" alt="Scherm­afbeelding 2024-01-21 om 21 56 57" src="https://github.com/Maaike0904/i-love-web-app/assets/112861144/de5dce78-c5d4-48fb-b33c-7424e18bf6c6">
<img width="400" alt="Scherm­afbeelding 2024-01-21 om 21 57 54" src="https://github.com/Maaike0904/i-love-web-app/assets/112861144/7ae593e7-d05e-4176-bbb1-1923cd892326">

```JS
gsap.to(".star", {stagger:1, x:750, rotation:360, fill:"yellow, duration:3});
```
<b>Stagger</b> betekend dat er 1 seconde tussen elke ster animatie zit. Ze gaan dus omstebeurd. X-as naar 750 px, hij maakt een rondje van 360 graden, aan het eind is de kleur geel, het duurt 3 seconden om deze animatie af te ronden.
Je kunt ook tijdlijnen in elkaar nesten. 

### [Course 3](https://www.youtube.com/watch?v=OsHZfGtF29w&list=PLSkIx8U0TMvgH2PEokYLIxofdb1L9cJjz&index=4&ab_channel=snorklTV)
De demo waarin ik heb geoefend staat [hier](https://codepen.io/maaike-verplancke/pen/MWxoVEQ?editors=0010).
<br><img width="395" alt="Scherm­afbeelding 2024-01-21 om 22 21 13" src="https://github.com/Maaike0904/i-love-web-app/assets/112861144/ee4f2715-b3ef-43ed-ac01-003c5a8f13e0">
<img width="391" alt="Scherm­afbeelding 2024-01-21 om 22 22 08" src="https://github.com/Maaike0904/i-love-web-app/assets/112861144/83e3e6cd-46f4-4428-91c2-e52e9c3a55ab">

```JS
gsap.to(".kubus", {x:400, y:200, scale:3, rotation:360, duration:3});
```
### [Course 4 - from/to](https://www.youtube.com/watch?v=fXfI5qkF8dU&list=PLSkIx8U0TMvgH2PEokYLIxofdb1L9cJjz&index=5&ab_channel=snorklTV)
[Hier](https://codepen.io/maaike-verplancke/pen/MWxoVEQ) heb ik in geoefend
```JS
gsap.fromTo(".kubus", {x:700, y:400, opacity:0}, {x:400, y:200, scale:3, opacity:1, duration:3});
```

