System umozni spravu nemovitosti (domu, bytu, pokoju a jednotlivych ubytovacich mist); spravu smluv o pronajmu a spravu klientu.  

System musi byt internacionalizovan (minimalne cz & en) s moznosti rychleho zavedeni dalsich jazyku.
Webove rozhrani systemu umozni zobrazeni na zarizenich ruznych velikosti.

###1. Sprava nemovitosti
Spravou nemovitosti rozumime moznost pridani / editace / smazani domu, bytu, pokoju a ubytovacich mist.

Jednotlive polozky jsou organizovany do hierarchicke struktury (dum->byt->pokoj->misto). Predmetem smlouvy o pronajmu muze byt jakakoliv z techto entit (tj. pronajmout lze jak misto ve dvouluzkovem pokoji, tak i cely pokoj nebo byt, pripadne dum). Tyto entity necht' nazveme pronajimatelne jednotky.  

System dale umozni vyhledavani pronajimatelnych jednotek podle ruznych kriterii - napr. vsechny volne na dane adrese, vsechny volne daneho typu, etc.etc.   

Pro jednotlive pronajimatelne jednotky je nutne evidovat vybaveni (pro dum napr. moznost parkovani; pro byt napr. kuchynska linka, internet, etc; pro pokoj napr. TV, balkon etc.).  

Kazda ubytovatelna jednotka ma prirazenou "standardni" cenu za pronajem, ktera se zobrazuje zajemcum na "verejnem" internetu. Pri vytvareni smlouvy tato cena muze byt uzivatelem dodatecne zmenena (napr. snizeni ceny pri dlouhodobem pronajmu etc.).    

###2. Sprava klientu
Spravou klientu rozumime moznost pridani / editace / smazani udaju klienta.  
Pro potreby podepsani smlouvy je nutne evidovat jmeno, prijmeni, adresu trvaleho pobytu, rodne cislo (prip. jiny identifikator i.e. cislo pasu).     
Pro usnadneni komunikace je nutne ukladat mimo jine kontaktni adresu, kontaktni osobu, preferovany jazyk (pro rozesilani notifikace etc.), emailovou adresu a telefonni cislo (resp. vice kontaktu).   
   
System musi zabranit duplicitnimu ukladani udaju klientu. To znamena, ze pri vytvoreni noveho klienta system musi overit, ze udaje nove vytvareneho klienta se neshoduji s udaji zadneho jiz existujiciho klienta. V pripade mozne shody system musi upozornit uzivatele a novy klient bude ulozen pouze po potvrzeni uzivatele (prip. pri shode v RC smlouva bude vytvorena pro jiz existujiciho klienta s moznosti editace jiz neaktualnich udaju).  

###3. Sprava smluv
Smlouvou v systemu nazyvame vazbu mezi pronajimatelnou jednotkou a klientem s urcenym datem zacatku a ukonceni.     

Pod spravu smluv spadaji nasledujici cinnosti:  


1. **vytvoreni nove smlouvy** - pri vytvoreni smlouva funguje jako rezervace (dokud neni podepsana);  


2. **podepsani smlouvy** - tj. je vytistena a podepsana fyzicka (papirova) smlouva, jejiz podepsani je zaznamenavano v systemu. Podepsani smlouvy je podmineno slozenim vratne kauce;  
**Pozn.:** system umozni tisk smluv (prip. jinych casto tisknutych dokumentu) z predpripravenych sablon.


3. **nastehovani klienta**. Pri nastehovani jsou napr. predavany klice a jsou odecteny udaje z mericu spotreby, ktere jsou zapsany do smlouvy.   
4. **ukonceni smlouvy**. Pri ukonceni smlouvy jsou opet odecteny udaje z mericu, podle kterych se pozdeji prepocitavaji odebrane energie vs. zaplacene zalohy. System musi take respektovat vypovedni lhutu uvedenou ve smlouve - tj. operator ma mit moznost do systemu zaznamenat klientovu zadost o ukonceni smlouvy (v tomto pripade pronajimatelnou jednotku povazujeme za volnou od okamziku <podani_zadosti_o_ukonceni> + vypovedni lhuta (napr. 2 mesice).   

###4. Zpracovani plateb
1. System umozni evidovat platby prijate od klientu. Pricemz system umozni zadavani jak v hotovosti prijatych plateb (k dnesnimu dni naprosta vetsina plateb) tak i automaticke zpracovani bezhotovostnich plateb. Pri zadavani platby do systemu (resp. aut. zpracovani cashless plateb) platba je prirazena k urcite smlouve. Pricemz je nutne take umoznit klientovi zaplatit castku prevysujici mesicni najem (napr. vice plateb najednou).     
2. System umozni rozeslani pripomenuti o blizicim se datu splatnosti (rucne nebo automaticky).   
3. System umozni napocitavani pokut za platby provedene po datu splatnosti podle podminek uvedenych v konkretni smlouve.       
4. System umozni evidenci vratne kauce.    
etc.