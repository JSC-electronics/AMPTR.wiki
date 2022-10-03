# Řízení DC motorů s koncovými spínači

## Popis funkce

Tento program umožňuje ovládat dva stejnosměrné motory. Určuje směr otáčení a zastavuje motory v koncových polohách. Takový program tedy umožňuje vytvořit pohon pro ovládání elektrické brány, vrat, oken či jiného typu dvířek. Díky možnosti ovládat dva motory je možno jednotku použít i pro dvoukřídlé brány.

Motory je možno ovládat pomocí tří tlačítek - doleva/nahoru, doprava/dolů a stop. Stisk libovolného tlačítka má vliv na oba motory. Stiskneme-li tlačítko doleva/nahoru (nebo doprava/dolů), motory se uvedou do pohybu a točí se, dokud nedosáhne pohon koncové polohy. Poté se automaticky vypnou a je možné je uvést do pohybu pouze druhým směrem. Pohyb je možno kdykoliv zastavit stiskem tlačítka stop.

### Konfigurační propojky (jumpery)

Shield obsahuje čtyři konfigurační propojky.

* První propojka (D12) určuje typ použitých koncových spínačů použitých u prvního motoru/pohonu. Spínače mohou být buď NO (spínací) nebo NC (rozpínací). Při dosažení koncové polohy se takový spínač buď sepne nebo rozepne. Je-li propojka nasazena, jsou zvoleny spínače NO.
* Druhá propojka má stejnou funkci, jako první, akorát pro druhý motor/pohon. Můžeme tak použít pro každý motor jiné typy koncových spínačů. Kombinovat různé typy koncových spínačů pro stejný motor není možné.
* Třetí propojka určuje chování tlačítek pro směr doleva/nahoru. Je-li propojka nasazena, stačí tlačítko stisknout a pohon automaticky dojede do koncové polohy. Pokud propojka nasazena není, je nutné tlačítko držet po celou dobu pohybu. 
* Čtvrtá propojka má stejnou funkci, jako třetí, akorát pro pohyb doprava/dolů. Díky této funkci je možné vytvořit bezpečnostní funkci, kdy např. vrata mohou nahoru vyjet automaticky, ale při pohybu dolů hrozí riziko kolize s překážkou (automobil, náklad, člověk atp.) a je tedy nutné tlačítko pro zavření držet po celou dobu.

### Indikační LED diody

Shield obsahuje jednu vestavěnou LED diodu a další dvě je možno připojit na výstupy dle schématu zapojeí níže. Vestavěná LED bliká s periodou přibližně 3 Hz a slouží pouze jako indikátor, že je zařízení v provozu a že program v pořádku funguje (pokud by program nefungoval, dioda bude trvale svítit nebo bude zhasnutá). Další dvě diody (každá pro jeden motor/pohon) blikají, pokud je motor/pohon v pohybu. Mohou blikat také v případě, že program detekuje chybu koncových spínačů a nezná stav pohonu (konkrétně v případě, že koncové spínače indikují, že je motor/pohon v obou koncových polohách zároveň, což není možné).

## Zapojení

Zařízení zapojte dle [tohoto](https://github.com/JSC-electronics/AMPTR/blob/e24a5a357279e9a6cbeae0e55b4a39d7c2698ed2/examples/Two-channel-DC-motor-control-with-limit-switches/docu/Two-channel-DC-motor-control-with-limit-switches.pdf) schématu.  

* Zařízení napájejte ze zdroje 7 až 15 V DC. Mějte na paměti, že napájecí napětí je také přítomno na výkonových výstupech shieldu, takže připojená zátěž (v tomto případě relé) bude napájena ze stejného zdroje.
* Každý motor je připojen ke dvojici relé, která tvoří tzv. H-můstek a umožňují měnit směr otáčení motoru. Není nutné použít stejný relé modul, jako je vyobrazen ve schématu, můžou být použita i jiná relé či stykače (např. ISO relé). Jedinou podmínkou je, že zvolené relé musí mít proud budicí cívky do 500 mA. Při zapojení dbejte na správnou polaritu, jinak se motor bude točit opačně, než uživatel zamýšlel.
* U koncových spínačů dbejte na správné zapojení signálu do příslušného vstupu, aby nedošlo k situaci, kdy např. při pohybu motoru/pohonu doleva/nahoru nesepnul v koncové poloze spínač pro směr doprava/dolů (a naopak).

## Nahrávání programu do Arduina

* Pro nahrání programu do Arduina Mini je nutné použít programátor nebo USB-TTL převodník.
* Tipy při neúspěšném nahrávání programu:
  * Zkontrolujte, zda nemáte prohozené signálové vodiče Rx a Tx.
  * Zkontrolujte, že máte zapojený signál DTR pro reset vývojového kitu, případně desku restartujte ručně při během nahrávání programu (tento postup však nedoporučujeme).
  * Zkontrolujte, že jste pro nahrávání programu zvolili správný komunikační port COM.
  * Zkontrolujte, že jste pro nahrávání programu zvolili správný vývojový kit v seznamu zařízení. Místo Arduino Mini můžete také vyzkoušet volbu Arduino Nano a následně zvolit procesor ATmega328 nebo ATmega328 (old bootloader).
  