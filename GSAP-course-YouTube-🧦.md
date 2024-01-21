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
> [Hier](https://codepen.io/maaike-verplancke/pen/MWxoVEQ) heb ik in geoefend
```JS
gsap.fromTo(".kubus", {x:700, y:400, opacity:0}, {x:400, y:200, scale:3, opacity:1, duration:3});
```

### [Course 5 - Delay & Repeat](https://www.youtube.com/watch?v=g3XhDitmvh8&list=PLSkIx8U0TMvgH2PEokYLIxofdb1L9cJjz&index=7&ab_channel=snorklTV)
> [Hier](https://codepen.io/maaike-verplancke/pen/MWxoVEQ) heb ik in geoefend
```JS
gsap.to(".kubus", {duration:2, x:600, repeat:-1, yoyo:true});
```
Repeat:-1; houd in dat het een infinite repeat is. Hij blijft dus heen en weer gaan i.c.m. de yoyo attribuut. Yoyo stuurt hem weer terug naar het beginpunt. 

### [Course 6 - Ease](https://www.youtube.com/watch?v=GDl2SS1lT4A&list=PLSkIx8U0TMvgH2PEokYLIxofdb1L9cJjz&index=8&ab_channel=snorklTV)
> [Hier](https://codepen.io/maaike-verplancke/pen/MWxoVEQ) heb ik in geoefend
```JS
gsap.to(".kubus", {duration:2, x:600, ease:"back(6)"});
gsap.to(".cirkel", {duration:2, x:600, ease:"linear"});
```
* Verschillende eases: bounce.in, bounce.inOut (bounce.out is al standaard bounce), elastic, linear, back
* Back(6) betekend een "overshoot" van 6 (gaat er eerst 6 overheen en gaat daarna terug)

### [Course 7 - Ease curves](https://www.youtube.com/watch?v=WneTI9IHgRw&list=PLSkIx8U0TMvgH2PEokYLIxofdb1L9cJjz&index=9&ab_channel=snorklTV)
> [Documentatie over eases](https://gsap.com/docs/v3/Eases/) - Hierin kun je je ease visualiseren.
<img width="513" alt="Scherm­afbeelding 2024-01-21 om 22 49 10" src="https://github.com/Maaike0904/i-love-web-app/assets/112861144/cb29cc72-c0e0-465d-861c-d96ae5434ff9">

### [Course 7 - Stagger](https://www.youtube.com/watch?v=xrxDiS8-knc&list=PLSkIx8U0TMvgH2PEokYLIxofdb1L9cJjz&index=10&ab_channel=snorklTV)
> [Hier](https://codepen.io/maaike-verplancke/pen/MWxoVEQ) heb ik in geoefend
```JS
gsap.to(".kubus, .cirkel", {x:100, stagger:{
  amount:0.2, 
  from:"edges"
}});
```
* Bij amount berekend hij zelf wanneer ze allemaal moeten animeren binnen 1 seconde
* Bij from:end begint de animatie bij het einde en bij from: center begint de animatie vanuit het midden from:edges, begint het aan allebij de buitenkanten

### [Course 8 - Why timelines are important](https://www.youtube.com/watch?v=79jvA8EypIU&list=PLSkIx8U0TMvgH2PEokYLIxofdb1L9cJjz&index=11&ab_channel=snorklTV)
```JS
gsap.from("#demo", {duration:1, opacity:0});
gsap.from("h1", {duration:1, delay:1, opacity:0, scale:0});
gsap.from(".cirkel", {duration:0.5, delay:2, scale:0, stagger: 0.5});
gsap.from("span", {duration:1, delay:5, opacity:0, xPercent: 100, ease:"bounce"});
```
Je kunt precies goed zien wat je wanneer wilt in laten starten en na elkaar.