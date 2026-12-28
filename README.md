# Vad kan jag laga?

En svensk receptapp för mobil och dator. Du söker och bockar i det du har hemma, och ser vilka rätter du kan laga.

## Funktioner

- Sök och bocka i varor, en i taget eller flera med komma emellan ("ägg, mjölk, ost")
- 108 varor, plus egna som du lägger till själv
- 83 recept, sorterade efter hur lite som saknas
- Filter för vegetariskt, högst 20 minuter, frukost och fika
- Favoriter och veckomeny
- Inköpslista med det som saknas
- Foton på rätterna
- Ljust och mörkt läge

## Kör appen

Öppna `index.html` i en webbläsare. Det finns inget att installera eller bygga.

För att få en egen webbadress: gå till **Settings > Pages** i repot, välj **Deploy from a branch**, sedan `main` och `/ (root)`.

## Var sparas mina varor?

Utanför Claude sparas allt i webbläsaren på den enhet du använder. När appen körs som artefakt i Claude sparas det på ditt Claude-konto. Knappen som ber Claude om fler rätter visas bara där.

## Lägg till ett recept

Recepten ligger i listan `R` i `index.html`. Varje rad har namn, minuter, typ (`m` mat, `f` frukost, `k` fika), ingredienser och steg:

```js
['Pannkakor',30,'m','mjol 3 dl, mjolk/havredryck 6 dl, agg 3 st, smor 50 g, ?sylt','Första steget.|Andra steget.'],
```

`/` betyder "eller", `?` betyder att varan kan uteslutas och `|` skiljer stegen åt. Mängderna gäller 4 portioner. Varornas korta namn finns i listan `I`.

## Bilder

- Filerna i `foto/` kommer från [based.cooking](https://github.com/LukeSmithxyz/based.cooking), som är public domain (Unlicense). De är beskurna.
- Övriga foton hämtas direkt från [Wikimedia Commons](https://commons.wikimedia.org). Fotograf, licens och länk står i varje recept och i appen under **Bildkällor**.
- Några foton visar en liknande rätt. Det står i receptet när det är så.
- Uppgifterna ligger i listan `FOTO` i `index.html`. Saknas ett foto visas de tecknade varorna i stället.

## Bra att veta

Appen håller inte koll på allergier eller på hur mycket som finns kvar av en vara. Recepten är inte provlagade.
