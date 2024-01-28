## Contrast check
Wit op de lichte kleur is niet goed leesbaar, maar zwart wel. Dit heb ik dus aangepast.
<img width="291" alt="Scherm­afbeelding 2024-01-28 om 11 06 43" src="https://github.com/Maaike0904/i-love-web-app/assets/112861144/c06eb440-755d-473b-97ba-1732763c713b"><img width="284" alt="Scherm­afbeelding 2024-01-28 om 10 57 58" src="https://github.com/Maaike0904/i-love-web-app/assets/112861144/b5a227b8-b76a-455a-b54b-7b56a8d82ba5">

## Aria labels
### Navigatie 
Ik heb Aria labels toegevoegd aan de navigatiebar zodat de screenreader fijner voorleest.
```HTML
   <nav>
      <ul>
        <li>
          <NuxtLink to="/">
            <img
              src="/logo-weloveweb.png"
              class="logo"
              aria-label="naar homepage"
          /></NuxtLink>
        </li>
        <li>
          <a
            ><NuxtLink to="/#alleblogs" aria-label="Bekijk alle blogs"
              >Alle blogs</NuxtLink
            ></a
          >
        </li>
        <li>
          <a
            ><NuxtLink to="/#mijnwerk" aria-label="Bekijk mijn werk"
              >Mijn werk</NuxtLink
            ></a
          >
        </li>
        <li>
          <a
            ><NuxtLink to="/#overmij" aria-label="Lees meer over mij"
              >Over mij</NuxtLink
            ></a
          >
        </li>
        <li>
          <a
            ><NuxtLink to="/#contact" aria-label="Neem contact op"
              ><button>Contact</button></NuxtLink
            ></a
          >
        </li>
      </ul>
    </nav>
```
<img width="640" alt="Scherm­afbeelding 2024-01-28 om 11 24 04" src="https://github.com/Maaike0904/i-love-web-app/assets/112861144/09fd577e-fdb9-42b4-ba1e-4548f6d1b671">

## Lettergroottes
Je lettergrootte moet minimaal 16px groot zijn. 
Mijn letters zijn allemaal groter dan 16 pixels. Dit is mijn kleinste font:
<img width="474" alt="Scherm­afbeelding 2024-01-28 om 11 43 04" src="https://github.com/Maaike0904/i-love-web-app/assets/112861144/b39b88b3-70dd-4d0a-845d-5a24e1613cf8">

## Regellengte
Ik heb dit vlak ingesteld op max width

