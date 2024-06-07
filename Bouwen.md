## Bouw fase

### Svelte project
npm create svelte@latest my-app

cd my-app

npm install

npm run dev

### DatoCMS
CMS moet snel zijn, efficiënt en meegroeien. 
De headless architectuur biedt ons veel flexibiliteit, bovendien is DatoCMS erg intuïtief en gebruiksvriendelijk.” De headless architectuur biedt ons veel flexibiliteit, bovendien is DatoCMS erg intuïtief en gebruiksvriendelijk.

Het werken met de DATOCMS was erg fijn. Ik heb de teamleden van IMPACT het CMS kunnen uitleggen. Erg gebruiksvriendelijk en georganiseerd.


<img width="195" alt="Schermafbeelding 2024-06-07 om 19 33 47" src="https://github.com/EmonaSantiago/IMPACT-OFFICIALS/assets/90447045/e94da936-db5e-4c80-9520-aea17f63d7dc">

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

**DATO CMS**
- start project
- Enter project
- In de schema maak je modellen aan voor de pagina's of bepaalde secties.
- In de content vul ik wat content in
- Media; De afbeeldingen etc library
- CDA playground; de content delivery API. Hierin vind ik MyQuery waarin ik de bepaalde data kan noemen. 
- .env ; noteer ik de API Token (Readonly token). 

<img width="1680" alt="Schermafbeelding 2024-06-07 om 19 32 06" src="https://github.com/EmonaSantiago/IMPACT-OFFICIALS/assets/90447045/6ec4db2c-466b-46d1-8bf9-40ecc65425a6">



### Deployen van project
- Vercel
- domein namen; Transip, STRATO
