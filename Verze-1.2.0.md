# Změny ve verzi 1.2.0
Vydán dne: *22.9.2022*

## Nutná oprava

- Změna všech webových stránek na příkazech `/game create`, `/shop create`, `/team create`, `/offer create` a `/inquiry create` na nové stránky.
  
- Příkaz `/channel <channel tag>` neukládal data do databáze. Tato chyba je momentálně v testovacím režimu, jelikož se nepodařilo chybu opravit, protože nebyla nalezena příčina, a ani ji nebylo možné simulovat.
  

## Oprava

- Maximální datum v týdenním plánu mohlo přesáhnout maximální počet dní v měsíci. Již bylo upraveno, aby se přebytek dní přepočítal do dalšího měsíce.
  
- Při příkazu `/pending team` se title zobrazoval "hry". Upraveno na zobrazování "tým".
  

## Novinky

- Kontrolovaná data se nyní načítají přímo z databáze, a tak zaniká jednodenní zpoždění načtení dat.
  
- Přidané typy ohlašovacích kanálů. Nyní je možné nastavit čtyři typy kanálů
  
  - `system` - kanál pro zprávy od Admin týmu bota. V případě, že není nastaven, pošle se zpráva do náhodné místnosti.
    
  - `bazaar` - kanál pro zprávy typu nabídek a poptávek. V případě, že není nastaven, pošle se zpráva buď do systém kanálu a v případě, že není nastaven ani ten, zašle se do náhodné místnosti.
    
  - `game` - kanál pro zprávy typu hry. V případě, že není nastaven, pošle se zpráva buď do systém kanálu a v případě, že není nastaven ani ten, zašle se do náhodné místnosti.
    
  - `team` - kanál pro zprávy typu týmy. V případě, že není nastaven, pošle se zpráva buď do systém kanálu a v případě, že není nastaven ani ten, zašle se do náhodné místnosti.
    
- V příkazech `/game list`, `/team list`, `/inquiry list` a `/offer list` je nyní jejich parametr 'stránka' nepovinný. V případě, že jej nezadáte, vypíše se vám zpráva s maximálním počtem stránek.
  
- Po kontrole dat (hra, tým, nabídka, poptávka, obchod) je výsledek vždy zaslán autorovi s výsledem kontroli do soukromé zprávy.
  
- U nabídek a poptávek nyní lze nastavit status na `sold`, tedy prodáno. Lze to provést příkazem `/inquiry sold <id poptávky>` nebo `/offer sold <id nabídky>`. Pro provedení příkazu musíte být autorem nabídky/poptávky.