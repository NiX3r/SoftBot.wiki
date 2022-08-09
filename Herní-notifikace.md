Systém, který umožňuje vytvoření virtuálního kalendáře Airsoftových akcí. Virtuální kalendář je vždy přepočítáván ode dne počítání rok na zpět a dva roky dopředu. Jakékoliv úpravy ve hře, ať už přidání nebo úprava se nahrají do paměti bota až další den, kvůli zachování nízkému zatěžování databáze a všech třetích stran.

# Vytváření her
Založení hry lze přes stránku [zde](https://softbot.ncodes.eu/game/).

## Vzhled stránky
![image](https://user-images.githubusercontent.com/47360939/183616044-f47e368e-76df-43da-8c1c-a3940d75d0f6.png)

## Informace ke stránce
Stránka je responzivní, to v praxi znamená, že si ji můžete otevřít na jekémkoliv zařízení. Veškerá data, která jsou označena světle zlatou barvou, jsou ta data, na která můžete najet myší a zobrazí se Vám bližší popisek.
### Povinné údaje
* Název akce - název akce, který může být dlouhý až 64 znaků.
* Heslo pro editaci - heslo, kterým půjdou v budoucnu měnit informace o dané hře. Heslo je automaticky šifrováno způsobem SHA256 a s pomocí dvou saltů, je tedy v reálném čase nemožné heslo rozšifrovat zpět.
* Email - emailová adresa, která může být využita v případě zamítnutí vytvoření hry a v případech jiných. Tento údaj je neveřejný a dostanou se k němu pouze osoby, které potvrzují vytvoření hry.
* Začátek akce - začátek akce. Datum musí být vyšší než jeden rok nazpět od dne přidání akce.
* Konec akce - konec akce. Datum musí být nižší než dva roky dopředu od dne přidání akce.
* Opakování akce - opakování akce, je třeba vybrat opakování akce. Tedy jestli se jedná o týdenní hru, měsíční hru, roční hru nebo se akce neopakuje. V případě, že se jedná o akci, která se opakuje, zadejte jakékoliv datum, ve kterém akce bude probíhat a zvolte danou opakovanost. Vypočítávání virtuálního kalendáře se postará o zbytek.
* Adresa akce - adresa akce, která může být dlouhá až 256 znaků.
* Vstupné - vstupné, číselný údaj, který zadávejte v lokální měne. Tedy jestli se jedná o akci v české republice zadávejte korunu českou. Jedná-li se o slovenskou hru, zadejte částku v eurech.
* Typ akce - typ akce, každá akce musí mít nějaký typ, ať se jedná o CQB, MilSim nebo klasickou plácko bitku.
* Popis akce - popis akce, který může být dlouhý až 1024 znaků.
### Nepovinné údaje
* URL na úvodní fotku - odkaz na profilovou fotku hry, která se bude zasílat na Discord jako profilový obrázek k dané hře. Odkaz může mít délku až 256 znaků.
* Webová stránka - webová stránka, je-li dostupná, která může obsahovat až 256 znaků.

# Zobrazení her k datu
Příkaz, který zobrazí všechny hry k danému datu. Datum může jít rok nazpět od dne napsání příkazu až dva roky dopředu.

## Příklad příkazu
![image](https://user-images.githubusercontent.com/47360939/183622367-e0f538e2-5a51-42b8-893e-15b5ef2e6fd0.png)

## Formát příkazu
`!sb game to <datum>`
### Proměnné
* `<datum>` - pište bez `<>`. Je možné datum zadat pouze ve formátech `05.07.2022`, `5.7.2022`, `5-7-2022` nebo `05-07-2022`.

## Práva
Povolení k tomuto příkazu mají všichni uživatelé Discord serveru. Příkaz musí být vykonaný na serveru na kterém se nachází SoftBot.

# Zobrazení všech her
# Zobrazení specifické hry