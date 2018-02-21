# Omniva Modulio prestashop 1.7 sistemai diegimo instrukcijos.

Modulis skirtas prestashop sistemai pridėti omniva kurjerio ir paštomatų siuntimo galimybes elektroninėje parduotuvėje.


Modulis diegiamas naudojant vqmod https://github.com/vqmod/vqmod/wiki failų redagavimo ir perašymo sistemą, kuri nepažeidžia prestashop sisteminių bei susijusių failų. Taip rekomenduotina naudoti prestashop vqmod valdymo modulį.

### Diegimui reikmenys 

* ftp, ar susieta programinė įranga, leidžianti pasiekti serverį ir jame esančius parduotuvės failus (FileZilla,WinSCP ar kitos.) 
* OmnivaLT  įskiepis (zip formatu) 
* Prestashop administratoriaus teises (įdiegti, redaguoti puslapio prieinamumą ir taip toliau)

### Diegimo instrukcijos
**Svarbu!!! Neperašinėkite serveryje esančiu failų neįsitikinus, jog tai nepažeis sistemos.**

* Išarchyvuoti OmnivaLt modulio programą. 
* Įkelti failus į parduotuvės ftp serverį.
* Jei jūs jau turite įdiegtą vqmod įskiepį, įkelkite tik admin, catalog ir system aplankus su esančiais failais, o vqmod/xml aplanko failus į atitinkamą jūsų parduotuvės serverio direktoriją. 
* Jei jūs neturite įdiegto vqmod, įkelkite visus modulio failus.
* Suteikite write permisions vqmod/cache aplankui, ir checked.cache, mods.cashe failams. 
* Naršyklėje atverkite yourshop.com/vqmod/install - tai įdiegs vqmod į jūsų sistemą. 
* Dabar omnivalt modulis yra įdiegtas, nueikite  Sistema/Vartotojai/Vartotojų Grupės ir pritaikykite teises omnivalt modulio puslapiams. Įdiekite modulį ir suveskite reikalingą informaciją Omnivalt nustatymuose. 
* Svarbu!!! Padarykite bandomąjį užsakymą įsitikinti, kad viskas tinkamai veikia. 
* Jei, kur atsiranda klaidų susijusių su vqmod ar pan, patikrinkite, ar vqmod sukonfiguruotas tinkamai. Pašalinkite vqmod/cache aplanke esančius failus, perkraukite puslapį. 
* Jei modulis įdiegtas kartu su vqmod, jis turi cache aplanke ir jos kraunamos. Kad klausytumėte xml failų pasikeitimų, išsiųskite xml aplanką vėliausiai, arba redaguokite bet kuri xml kataloge esantį xml faila pridedant space/enter ir išsaugokite.Tai informuoja vqmod, jog failai pasikeite ir cache bus automatiskai perkrauti su naujiausiais parduotuvės duomenimis.
        
**Iškilus klausimams rašykite elektroniniu paštu su jūsų svarstoma problema.**
