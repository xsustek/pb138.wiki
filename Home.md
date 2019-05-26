# Kriminalita v Brně

Cílem projektu je ze zdrojů, které jsme si vybrali (viz. níže) vhodně extrahovat a připravit data, které budou později použity pro vizualizaci. 
Cílem vizualizace bude především poukázat na kriminalitu v Brně a jeho městských částech. S přihlédnutím k dostupnosti dat se budeme opírat o data z roku 2016. Vzhledem k rozdílnosti městských oblastí, které řeší kriminalitu (8 subjektů) v Brně a rozdílnosti údajů, které máme o populaci v jednotlivých oblastech (29 městských oblastí) bude potřeba najít společný klíč pro tyto data, abychom je mohli dále využívat.

Finální produkt by měl poukázat na rozdíly nejen napříč městskými oblastmi a spáchanými zločiny s ohledem na jejich velikost, ale i rozdílnost jednotlivých OOP, například z pohledu rychlosti s jakou řeší jednotlivý OOP různé přestupky a trestné činy. Tyto informace budou prezentovány v textové podobě, která bude doplněna grafikou (mapa města Brno). 

Řešitelský tým:
1. Bc. Matěj Kavka, učo 433677, ESF N-SI POIN 
2. Matúš Jarkovič, učo 456441, FI B-IN PSZD
3. Kristián Kosorín, učo 456620, FI B-IN PSZD
4. Bc. Milan Šůstek, učo 433724, FI N-AP SSME 


V prvním kroku byl zdroj dat převeden z formátu XLSX do formátu CSV z důvodu jednoduššího zpracování. Po analýze dat z datových sad byl vytvořen **XML** návrh, ke kterému bylo také vytvořeno **XSD**. Data jsou z CSV parsována pomocí knihovny **Opencsv**.
Také byla vytvořena XML REST API metoda pro AJAXou aktualizaci informací, které jsou na webu. Frontend aplikace je vytvořen ve značkovacím jazyku **HTML5** s pomocí **CSS**, který využívá framework **Bootstrap**. 

Samotná aplikace je pak vizuálně rozdělena na oblast s mapou Brna a oblast s faktickými údaji. Po výběru oblasti se  barevně podbarvuje oblast, která odpovídá tomuto výběru. Druhou část aplikace tvoří 14 údajů, které projektový tým shledal jako nejužitečnější. Tyto informace jsou vytahovány z **XML** za pomocí **xPath** dotazů, pro které bylo nutné vytvořit v programu třídu. Všechny tyto třídy byly zdokumentovány pomocí **Javadoc**.

Na závěr byla provedena optimalizace rychlosti aplikace. Původní jeden XML dokument byl rozdělen na více menších, které odpovídají zmíněným městským částem. Toto mělo pozitivní vliv na rychlost aplikace při provádění **xPath** dotazů. 

Použitá data:

[Obyvatelé v jednotlivých městských částech Brna](https://kod.brno.cz/dataset/1ab900d0-0401-4760-9f1d-e76ace6be5b9/resource/2636375b-c89f-4b08-be97-0a8d53380567/download/vyrocni_zprava_2016_web.pdf)

[Obyvatelé v Brně](https://data.brno.cz/en/dataset/?id=vyvoj-poctu-obyvatel-v-brne&fbclid=IwAR3i0q10ZwIkXVSSTakc73FQ3I-4ZFnm9YxvYNSzVWQP-CrHvwPMDN2uzBE)

[Kriminalita](https://data.brno.cz/en/dataset/?id=kriminalita-v-brne&fbclid=IwAR28CGsiUtIeWGyykThfQHYe4sMsu1aFw1ZAo_SZkVI0G4vc8v1cCk-yKF0)