## Bouw fase
Navigeer door de bouwfase heen
- [Svelte project](https://github.com/EmonaSantiago/IMPACT-OFFICIALS/wiki/Bouwen#svelte-project)
- [Waarom Sveltekit?](https://github.com/EmonaSantiago/IMPACT-OFFICIALS/wiki/Bouwen#svelte-project)
- [DatoCMS](https://github.com/EmonaSantiago/IMPACT-OFFICIALS/wiki/Bouwen#datocms)
- [section voorbeeld](https://github.com/EmonaSantiago/IMPACT-OFFICIALS/wiki/Bouwen#datocms)

### Svelte project
npm create svelte@latest my-app

cd my-app

npm install

npm run dev

**Waarom Sveltekit?**
Ik heb eerder gewerkt met Sveltekit. SvelteKit is een modern web framework dat populair wordt vanwege zijn efficiëntie en ontwikkelaarsvriendelijke aanpak.

**- Performance;**

snellere laadtijden en betere prestaties

**- Developer Experience**

Svelte heeft een eenvoudige syntaxis die gemakkelijk te leren is, vooral voor ontwikkelaars die al bekend zijn met JavaScript en moderne frameworks. 

**- Flexibiliteit**

SvelteKit biedt een ingebouwd, op bestandsysteem gebaseerd routingsysteem dat eenvoudig is. Ook ondersteunt Sveltekit meerdere deployment targets.

**- Volledige stack mogelijkheden**

Server-side rendering (SSR): SvelteKit biedt ingebouwde ondersteuning voor SSR, wat kan helpen bij SEO en prestaties.

Statische site generation (SSG): Voor contentrijke sites biedt SvelteKit de mogelijkheid om statische sites te genereren.

**- Integraties**

SvelteKit integreert goed met andere tools en services zoals Vercel, Netlify, en verschillende CMS-systemen.

**- Toekomstgericht (IMPACT is een groeiend bedrijf)**

Modern JavaScript: SvelteKit maakt gebruik van de nieuwste JavaScript-functionaliteiten en best practices, waardoor je project toekomstbestendig is.

Progressieve verbetering: SvelteKit ondersteunt progressieve webapplicaties (PWA's) en maakt het eenvoudig om features zoals offline ondersteuning toe te voegen.

### DatoCMS
CMS moet snel zijn, efficiënt en meegroeien. 
De headless architectuur biedt ons veel flexibiliteit, bovendien is DatoCMS erg intuïtief en gebruiksvriendelijk.” De headless architectuur biedt ons veel flexibiliteit, bovendien is DatoCMS erg intuïtief en gebruiksvriendelijk.

Het werken met de DATOCMS was erg fijn. Ik heb de teamleden van IMPACT het CMS kunnen uitleggen. Erg gebruiksvriendelijk en georganiseerd.

``` 

<div class="section">
      <h2>BEAUTY & LIFESTYLE</h2>
        <div class="carousel">
          {#each beautys as beauty}
          <div class="item">
            <img src="{beauty.image.url}" alt="persoon">
            <div class="info">
              <h3>{@html beauty.brand}</h3>
            </div>
          </div>
          {/each}
          <!-- More items here -->
        </div>
      </div>
```

<img width="195" alt="Schermafbeelding 2024-06-07 om 19 33 47" src="https://github.com/EmonaSantiago/IMPACT-OFFICIALS/assets/90447045/e94da936-db5e-4c80-9520-aea17f63d7dc">
<img width="880" alt="Schermafbeelding 2024-06-07 om 20 04 10" src="https://github.com/EmonaSantiago/IMPACT-OFFICIALS/assets/90447045/75c70a1f-8beb-48fa-8130-4d98f163dfd7">


**DATO CMS**
- start project
- Enter project
- In de schema maak je modellen aan voor de pagina's of bepaalde secties.
- In de content vul ik wat content in
- Media; De afbeeldingen etc library
- CDA playground; de content delivery API. Hierin vind ik MyQuery waarin ik de bepaalde data kan noemen. 
- .env ; noteer ik de API Token (Readonly token). 

<img width="1680" alt="Schermafbeelding 2024-06-07 om 19 32 06" src="https://github.com/EmonaSantiago/IMPACT-OFFICIALS/assets/90447045/6ec4db2c-466b-46d1-8bf9-40ecc65425a6">

### Form applicatie 


### Deployen van project
- Vercel
- domein namen; Transip, STRATO
