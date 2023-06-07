# Structuur db

## Users
```
user {
  naam: ~,
  achternaam: ~
  interesses {
    grootte: ~,
    activiteit: ~
  }
}
```

## Producten
```
product {
  soort: ~,
  naam: ~, 
  leeftijd: ~,
  grootte: ~,
  activiteit: ~
}
```

# Pagina's + routes:

NOTE: IK WEET NIET OF HET UIT ELKAAR HOUDEN VAN DE GEBRUIKERS EEN IMPACT GAAT HEBBEN OP DE ROUTES. DIT IS EEN OPZET DIE NOG KAN WORDEN AANGEPAST. 

## Algemeen
- Inlog: `/login`

## Gebruikers
- Registratie gegevens form: `/registreren`
- Interesses aangeven form: `/registreren/interesses` 
- Product pagina: `/producten`
> filteren op de client side zit op deze pagina en maakt geen extra routes aan 
- Account instellingen: `/account`
> Hier kan je je gegevens en interesses aanpassen. 
- Producten die geliked zijn: `/producten/favorieten`
- Product detail pagina: `/producten/:product`
- Product bestel pagina: `/producten/:product/bestellen`


## Admin
- Overzicht pagina producten: `/producten-overzicht` 
> De knop om een product te verwijderen zit al op deze pagina en wordt opgewacht door `app.post("/producten-overzicht/verwijderen"
- Producten aanpassen: `/producten-overzicht/aanpassen`
- Producten toevoegen: `/producten-overzicht/toevoegen`

**Could have** voor admin: een zoekfunctie op `/producten-overzicht` 
