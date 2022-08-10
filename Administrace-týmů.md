Systém, který umožňuje administraci týmů. Ve verzi 1.0.0-beta lze pouze vytvářet týmy, procházet jejich instance a získávat podrobné informace o jednotlivých týmech. Jedna z automatických funkcní je počet členů, který lze nastavit [tímto]() příkazem. V novějších verzích je v plánu vytvořit týmové neveřejné statistiky jako absence na akcích, KD statistika, rank systém a další.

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
# Zobrazení specifického týmu
# Nastavení týmové role