Systém, který umožňuje vytvářet nabídky a poptávky skrze všechny servery na kterých je SoftBot připojen. Všechny nabídky/poptávky musí být potvrzeni členem admin týmu SoftBota, aby nedocházelo k zaspamování a vytváření nesmyslů. Jakékoliv úpravy v nabídce/poptávce, ať už přidání nebo úprava se nahrají do paměti bota až další den, kvůli zachování nízkému zatěžování databáze a všech třetích stran.

# Vytváření nabídky/poptávky
Založení nabídky/poptávky lze přes stránku [zde](https://softbot.ncodes.eu/bazaar/).

## Vzhled stránky
![image](https://user-images.githubusercontent.com/47360939/183999882-fa042152-5e84-41b8-b922-d41b309b3bc9.png)

## Informace ke stránce
Stránka je responzivní, to v praxi znamená, že si ji můžete otevřít na jekémkoliv zařízení. Veškerá data, která jsou označena světle zlatou barvou, jsou ta data, na která můžete najet myší a zobrazí se Vám bližší popisek.

### Povinné údaje
* Název nabídky/poptávky - název nabídky/poptávky, který může být dlouhý až 64 znaků.
* Heslo pro editaci - heslo, kterým půjdou v budoucnu měnit informace o dané hře. Heslo je automaticky šifrováno způsobem SHA256 a s pomocí dvou saltů, je tedy v reálném čase nemožné heslo rozšifrovat zpět.
* Email - emailová adresa, která může být využita v případě zamítnutí vytvoření hry a v případech jiných. Tento údaj je neveřejný a dostanou se k němu pouze osoby, které potvrzují vytvoření hry.
* Discord ID - Discord ID vašeho účtu, které slouží pro budoucí komunikaci s potencionálním zájemcem.
* Typ - typ, který určuje jestli se jedná o nabídku / poptávku.
* Poštovní směrovací číslo - poštovní směrovací číslo slouží pro vyhledávání podle okresu. **Není to údaje, který musí znamenat, že nabídka/poptávka platí pouze pro daný okres**
* Cena - cena, číselný údaj, který zadávejte v lokální měne. Tedy jestli se jedná o akci v české republice zadávejte korunu českou. Jedná-li se o slovenskou hru, zadejte částku v eurech.
* Popis nabídky/poptávky - popis nabídky/poptávky, který může být dlouhý až 1024 znaků.
### Nepovinné údaje
* nejsou

# Nabídky
Tato sekce slouží pro příkazy pro nabídky.

## Zobrazení všech nabídek
Příkaz, který zobrazí všechny nabídky. Nabídky se zobrazují po stránkách při počtu 10 nabídek na stránku. Jedná se o příkaz, jehož správná odpověď je [automatická odpověď](https://github.com/NiX3r/SoftBot/wiki/Automatizovan%C3%A9-odpov%C4%9Bdi-bota).

### Příklad příkazu
![image](https://user-images.githubusercontent.com/47360939/184007053-f77a8069-6a19-4fae-849a-c1726ae38b60.png)

### Formát příkazu
`!sb offer list <strana>`
#### Proměnné
- `<strana>` - piště bez `<>`. Zadejte stránku od 1 do n (maximální počet stran se Vám vždy napíše v automatické odpovědi)

### Práva
Povolení k tomuto příkazu mají všichni uživatelé Discord serveru. Příkaz musí být vykonaný na serveru na kterém se nachází SoftBot.

## Zobrazení specifické nabídky
Příkaz, který zobrazí specifickou nabídku vybranou podle jejího ID, které můžete nalézt přes příkaz [zobrazení všech nabídek](https://github.com/NiX3r/SoftBot/wiki/Hern%C3%AD-notifikace#zobrazen%C3%AD-v%C5%A1ech-her). Jedná se o příkaz, jehož správná odpověď není [automatická odpověď](https://github.com/NiX3r/SoftBot/wiki/Automatizovan%C3%A9-odpov%C4%9Bdi-bota).

### Příklad příkazu
![image](https://user-images.githubusercontent.com/47360939/184007280-87fc5c5f-8f31-45cb-812c-852437a0e422.png)

### Formát příkazu
`!sb offer show <id>`
#### Proměnné
- `<id>` - pište bez `<>`. ID dané hry.

### Práva
Povolení k tomuto příkazu mají všichni uživatelé Discord serveru. Příkaz musí být vykonaný na serveru na kterém se nachází SoftBot.

# Poptávky
Tato sekce slouží pro příkazy pro poptávky.

## Zobrazení všech poptávek
Příkaz, který zobrazí všechny poptávky. Poptávky se zobrazují po stránkách při počtu 10 poptávek na stránku. Jedná se o příkaz, jehož správná odpověď je [automatická odpověď](https://github.com/NiX3r/SoftBot/wiki/Automatizovan%C3%A9-odpov%C4%9Bdi-bota).

### Příklad příkazu
![image](https://user-images.githubusercontent.com/47360939/184008048-10db190c-8b54-4c71-9259-c71ee5fe665b.png)

### Formát příkazu
`!sb inquiry list <strana>`
#### Proměnné
- `<strana>` - piště bez `<>`. Zadejte stránku od 1 do n (maximální počet stran se Vám vždy napíše v automatické odpovědi)

### Práva
Povolení k tomuto příkazu mají všichni uživatelé Discord serveru. Příkaz musí být vykonaný na serveru na kterém se nachází SoftBot.

## Zobrazení specifické nabídky
Příkaz, který zobrazí specifickou poptávku vybranou podle jejího ID, které můžete nalézt přes příkaz [zobrazení všech poptávek](https://github.com/NiX3r/SoftBot/wiki/Hern%C3%AD-notifikace#zobrazen%C3%AD-v%C5%A1ech-her). Jedná se o příkaz, jehož správná odpověď není [automatická odpověď](https://github.com/NiX3r/SoftBot/wiki/Automatizovan%C3%A9-odpov%C4%9Bdi-bota).

### Příklad příkazu
![image](https://user-images.githubusercontent.com/47360939/184008275-1b9232ad-e7dd-4ccf-9ddb-fdba88d0540a.png)

### Formát příkazu
`!sb inquiry show <id>`
#### Proměnné
- `<id>` - pište bez `<>`. ID dané hry.

### Práva
Povolení k tomuto příkazu mají všichni uživatelé Discord serveru. Příkaz musí být vykonaný na serveru na kterém se nachází SoftBot.