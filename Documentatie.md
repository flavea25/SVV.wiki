# WebServer
Creaţi un web server prin care clienţii pot vizualiza într-un browser, paginile web aflate într-o locaţie prestabilită de către administratorul serverului. Paginile pot avea linkuri relative unele la altele cât şi fişiere css separate. În acelaşi timp acesta trebuie să fie capabil să servească fişiere organizate arboreşcent relativ la locaţia prestabilită.
<br><br>
Pentru a facilita administrarea serverului, acesta va dispune de o interfaţă grafică care să indice starea curentă a serverului precum şi opţiuni de configurare şi management. Totodată, web serverul trebuie să poată funcţiona în modul standalone (fără interfaţă grafică).
<br>

***

### <b>Specificaţii:</b>

* <b><i>WebServer:</i></b> Web serverul trebuie să servească pagini html precum şi css-urile aferente acestora, stocate relativ la un director rădăcină (usual www, htdocs sau public_html), configurabil şi persistent. Web serverul se poate afla în oricare din cele trei stări posibile: Stopped, Running şi Maintenance. Starea Stopped este starea iniţială a serverului, când acesta este oprit (orice request făcut la adresa maşini pe care rulează serverul în această stare, va rezulta într-un connection timeout). Serverul se va afla în starea Running când este corect configurat şi rulează (în această stare, la orice request primit, serverul va răspunde cu pagina solicitată, dacă aceasta este găsită, sau cu mesajul standard de eroare 404: Not Found, în caz contrar. Deasemenea dacă în request nu este specificată nici o resursă, atunci serverul va încerca să răspundă cu una din paginile default: index.html, index.htm, default.html). Atunci când administratorul serverului doreşte efectuarea unor modificări în structura sitului, serverul poate trece în starea de Maintenance, unde în acest caz el va răspunde tuturor cererilor cu o pagina predefinită aflată la o locaţie setată în prealabil de către administrator. La pornirea serverului se mai poate specifica şi portul pe care acesta să accepte noi conecţiuni. Toate setările serverului trebuie să fie persistente de la o sesiune la alta.

Pentru accesare lansaţi proiectul şi scrieţi în browser http://locahost:10008 (sau http://127.0.0.1:10008).

* <b><i>GUI (WebServerGUI):</i></b> Creaţi o interfaţă grafică, pentru pornirea/oprirea şi configurarea serverului. Interfaţa grafică mai trebuie să indice şi starea în care se alfă serverul (oprit/pornit/maintenance), portul la care ascultă şi adresa IP (sau host name). Din interfaţa grafică se pot configura portul pe care porneşte serverul, directorul radacină al site-ului, directorul de mentenanţă şi controalele de pornire/oprire şi cele de comutare în starea de mentenanţă (mai multe informaţii găsiţi: [aici](http://loose.upt.ro/vvswiki/serverGUI)):
 

***
### Faza de dezvoltare
Proiectul se va dezvolta incremental în patru etape (incremente).

* Inc 1: Faza de analiză şi definirea unit testelor (TDD) - 1 săptămână;
* Inc 2: Implementarea serverului - 2 săptămâni;
* Inc 3: Atingerea nivelului de acoperire cerut şi analiză statică + dinamică - 1 săptămână;
* Inc 4: Implementare interfaţă grafică şi testare UI + testare web - 1 săptămână;

***

<b>Proiectul se predă cu:</b>

* unit testing (inclusiv mock testing dacă e cazul);
* teste GUI (starea widget-urilor: enable/disable, validatoarele, etc ...);
* teste web (incarcarea paginilor, linkuri functionale, css activ);
* raport de acoperire a testelor (acoperirea de teste >= 70% (pentru mai puţin trebuie justificat de ce));
* prin selecţie se va verifica:
1. analiza variaţiei de memorie între două puncte ale utilizării aplicaţiei;
2. analiza statică al cărei rezultat să fie un cod fără probleme (justificaţi în caz contrar);