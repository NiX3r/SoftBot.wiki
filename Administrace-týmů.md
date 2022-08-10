Systém, který umožňuje administraci týmů. Ve verzi 1.0.0-beta lze pouze vytvářet týmy, procházet jejich instance a získávat podrobné informace o jednotlivých týmech. Jedna z automatických funkcní je počet členů, který lze nastavit [tímto]() příkazem. V novějších verzích je v plánu vytvořit týmové neveřejné statistiky jako absence na akcích, KD statistika, rank systém a další Všechny týmy musí být potvrzeny členem admin týmu SoftBota, aby nedocházelo k zaspamování a vytváření nesmyslů. Jakékoliv úpravy ve týmu, ať už přidání nebo úprava se nahrají do paměti bota až další den, kvůli zachování nízkému zatěžování databáze a všech třetích stran.

# Vytváření týmů
Založení týmu lze přes stránku [zde](https://softbot.ncodes.eu/team/)

## Vzhled stránky
![image](https://user-images.githubusercontent.com/47360939/183970562-dca7dc3d-0ab8-4782-8bc1-7d4a2c4fd138.png)

## Informace ke stránce
Stránka je responzivní, to v praxi znamená, že si ji můžete otevřít na jekémkoliv zařízení. Veškerá data, která jsou označena světle zlatou barvou, jsou ta data, na která můžete najet myší a zobrazí se Vám bližší popisek.

### Povinné údaje
* Název týmu - název týmu, který může být dlouhý až 64 znaků.
* Heslo pro editaci - heslo, kterým půjdou v budoucnu měnit informace o dané hře. Heslo je automaticky šifrováno způsobem SHA256 a s pomocí dvou saltů, je tedy v reálném čase nemožné heslo rozšifrovat zpět.
* Email - emailová adresa, která může být využita v případě zamítnutí vytvoření hry a v případech jiných. Tento údaj je neveřejný a dostanou se k němu pouze osoby, které potvrzují vytvoření hry.
* Typ týmu - typ týmu, každý tým musí mít nějaký typ. Typy jsou: `CQB`, `MilSim`, `MilSim a CQB` a `žádný`.
* Popis akce - popis akce, který může být dlouhý až 1024 znaků.

### Nepovinné údaje
* URL na úvodní fotku - odkaz na profilovou fotku hry, která se bude zasílat na Discord jako profilový obrázek k dané hře. Odkaz může mít délku až 256 znaků.
* Webová stránka - webová stránka, je-li dostupná, která může obsahovat až 256 znaků.
* Discord server ID - Discord server ID, hodnota, kterou lze najít [takto](https://github.com/NiX3r/SoftBot/wiki/HowTo#jak-naj%C3%ADt-discord-server-id). Tato hodnota není povinná, ale doporučujeme ji vyplnit, jelikož právě i díky ní je možné automaticky vypočítat počet členů.

# Zobrazení všech týmů
Příkaz, který zobrazí všechny týmy. Týmy se zobrazují po stránkách při počtu 10 her na stránku.

## Příklad příkazu
![image](https://user-images.githubusercontent.com/47360939/183975530-a0df9c27-6bf8-4dee-8bb6-52935d67e439.png)

## Formát příkazu
`!sb team list <index>`

### Proměnné
* `<strana>` - piště bez `<>`. Zadejte stránku od 1 do n (maximální počet stran se Vám vždy napíše v automatické odpovědi)

## Práva
Povolení k tomuto příkazu mají všichni uživatelé Discord serveru. Příkaz musí být vykonaný na serveru na kterém se nachází SoftBot.

# Zobrazení specifického týmu
Příkaz, který zobrazí specifický tým vybraný podle jeho ID, které můžete nalézt přes příkaz [zobrazení všech týmů](https://github.com/NiX3r/SoftBot/wiki/Administrace-t%C3%BDm%C5%AF#zobrazen%C3%AD-v%C5%A1ech-t%C3%BDm%C5%AF). Jedná se o příkaz, jehož správná odpověď není [automatická odpověď](https://github.com/NiX3r/SoftBot/wiki/Automatizovan%C3%A9-odpov%C4%9Bdi-bota).

## Příklad příkazu
![image](https://user-images.githubusercontent.com/47360939/183977005-2e8a9304-de28-472b-bec8-f4ba991cb0c7.png)

## Formát příkazu
`!sb team show <id>`

### Proměnné
* `<id>` - pište bez `<>`. ID dané hry.

## Práva
Povolení k tomuto příkazu mají všichni uživatelé Discord serveru. Příkaz musí být vykonaný na serveru na kterém se nachází SoftBot.

# Nastavení týmové role
Příkaz. který nastaví roli týmu. Slouží pro automatické čítání počtu členů, které se načítá vždy jednou denně po restartu bota. Administrátor serveru přiřadí uživateli nastavenou roli v případě, že je uživatel člen týmu. Jedná se o příkaz, jehož správná odpověď je [automatická odpověď](https://github.com/NiX3r/SoftBot/wiki/Automatizovan%C3%A9-odpov%C4%9Bdi-bota).

## Příklad příkazu
![image](https://user-images.githubusercontent.com/47360939/183981146-caad9492-2214-41aa-abfc-506c896e02f2.png)

## Formát příkazu
`!sb channel <označení role>`

### Proměnné
* `<označení role>` - pište bez `<>`. [Označení role](https://github.com/NiX3r/SoftBot/wiki/HowTo#ozna%C4%8Den%C3%AD-discord-role--u%C5%BEivatele).

## Práva
Povolení k tomuto příkazu mají pouze majitel a uživatelé s právem "Administrátor" Discord serveru. Příkaz musí být vykonaný na serveru na kterém se nachází SoftBot.