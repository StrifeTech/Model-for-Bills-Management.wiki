# Specificația de Business a Modulului de Management al Facturilor

**Data ultimei actualizări:** 2024-10-27

**Versiunea:** 1.0

## Cuprins

*   [Rezumat](#rezumat)
*   [1. Introducere](#1-introducere)
    *   [1.1 Scopul documentului](#11-scopul-documentului)
    *   [1.2 Publicul țintă](#12-publicul-țintă)
    *   [1.3 Domeniul de aplicare](#13-domeniul-de-aplicare)
    *   [1.4 Referințe](#14-referințe)
*   [2. Descrierea generală a modulului](#2-descrierea-generală-a-modulului)
    *   [2.1 Obiectivele modulului](#21-obiectivele-modulului)
    *   [2.2 Beneficiile pentru business](#22-beneficiile-pentru-business)
    *   [2.3 Contextul general în cadrul aplicației](#23-contextul-general-în-cadrul-aplicației)
*   [3. Cerințe funcționale](#3-cerințe-funcționale)
    *   [3.1 Crearea unei facturi](#31-crearea-unei-facturi)
    *   [3.2 Vizualizarea și editarea facturilor](#32-vizualizarea-și-editarea-facturilor)
    *   [3.3 Stocarea facturilor](#33-stocarea-facturilor)
    *   [3.4 Căutarea facturilor](#34-căutarea-facturilor)
    *   [3.5 Raportarea facturilor](#35-raportarea-facturilor)
    *   [3.6 Anularea facturilor și note de credit](#36-anularea-facturilor-și-note-de-credit)
    *   [3.7 Integrarea cu alte module](#37-integrarea-cu-alte-module)
*   [4. Cerințe non-funcționale](#4-cerințe-non-funcționale)
    *   [4.1 Performanță](#41-performanță)
    *   [4.2 Securitate](#42-securitate)
    *   [4.3 Utilizabilitate](#43-utilizabilitate)
    *   [4.4 Fiabilitate](#44-fiabilitate)
    *   [4.5 Scalabilitate](#45-scalabilitate)
*   [5. Dependențe și integrări](#5-dependențe-și-integrări)
*   [6. Matricea RACI](#6-matricea-raci)
*   [7. Glosar](#7-glosar)

## Rezumat

Acest document definește cerințele de business pentru modulul de management al facturilor. Modulul va gestiona facturile emise și primite de companie, acoperind funcționalități precum crearea, vizualizarea, editarea, stocarea, căutarea, raportarea și integrarea cu alte module cheie, cum ar fi e-Factura, managementul încasărilor și raportările contabile. Scopul principal este de a automatiza și eficientiza procesul de gestionare a facturilor, reducând erorile umane și oferind o imagine clară asupra situației financiare a companiei.

## 1. Introducere

### 1.1 Scopul documentului

Acest document descrie cerințele de business pentru modulul de management al facturilor. Scopul său principal este de a oferi o înțelegere clară și detaliată a funcționalităților și așteptărilor de la acest modul, servind ca bază pentru dezvoltarea ulterioară a specificației tehnice și implementarea propriu-zisă.

### 1.2 Publicul țintă

Acest document este destinat următorilor stakeholderi:

*   Manageri de proiect
*   Arhitecți de soluții
*   Dezvoltatori software
*   Testeri software
*   End Users 

### 1.3 Domeniul de aplicare

Acest document acoperă funcționalitățile de management al facturilor emise și primite de companie, incluzând crearea, vizualizarea, editarea, stocarea, căutarea, raportarea și integrarea cu alte module ale aplicației.

### 1.4 Referințe

*   [Diagrama de arhitectură Qlarp](Qlarp-arhitectura.drawio) (accesibilă live în Draw.io)


## 2. Descrierea generală a modulului

### 2.1 Obiectivele modulului

*   Automatizarea și eficientizarea procesului de gestionare a facturilor.
*   Reducerea erorilor umane în procesarea facturilor.
*   Îmbunătățirea trasabilității și a controlului asupra facturilor.
*   Facilitarea integrării cu alte sisteme contabile și financiare.
*   Oferirea unei viziuni clare asupra situației financiare a companiei.

### 2.2 Beneficiile pentru business

*   Economie de timp și resurse prin automatizarea proceselor.
*   Reducerea costurilor asociate cu erorile de facturare.
*   Îmbunătățirea relațiilor cu clienții și furnizorii prin procese clare și transparente.
*   Luarea deciziilor financiare pe baza unor date precise și actualizate.

### 2.3 Contextul general în cadrul aplicației

Modulul de management al facturilor este integrat cu alte module cheie ale aplicației, precum e-Factura, managementul încasărilor, raportări contabile, managementul plăților și capturi facturi primite. Diagrama [Qlarp-arhitectura.drawio](Qlarp-arhitectura.drawio) oferă o reprezentare vizuală a acestor dependențe.

Absolut! Iată versiunea extinsă și detaliată a secțiunilor 3 (Cerințe funcționale) și 4 (Cerințe non-funcționale), cu exemple concrete și criterii de acceptare mai precise, pentru a oferi o imagine completă a specificației de business:

Markdown

# Specificația de Business a Modulului de Management al Facturilor

...(Restul documentului rămâne la fel ca în versiunea anterioară)...

## 3. Cerințe funcționale

### 3.1 Crearea unei facturi

*   **Descriere:** Sistemul trebuie să permită utilizatorilor autorizați să creeze facturi noi, manual sau automat, pe baza comenzilor, contractelor sau a altor documente justificative.

*   **Flux de lucru (creare manuală):**

    1.  Utilizatorul accesează modulul și selectează "Creare factură nouă".
    2.  Sistemul afișează un formular cu câmpurile necesare:
        *   Date client (nume, adresă, cod fiscal, etc.) - cu posibilitatea de a selecta un client existent din baza de date.
        *   Date factură (număr, dată, scadență, monedă).
        *   Linie de produse/servicii (descriere, cantitate, preț unitar, cotă TVA, valoare).
        *   Total factură (subtotal, TVA, total general).
        *   Informații suplimentare (ex: număr comandă, referință contract).
    3.  Utilizatorul completează câmpurile.
    4.  Sistemul validează datele (ex: formate, câmpuri obligatorii, sume).
    5.  Utilizatorul salvează factura (în stadiu de "draft" sau "emisă").
    6.  Sistemul generează un număr unic și stochează factura în baza de date.

*   **Criterii de acceptare:**

    *   Crearea unei facturi cu toate informațiile necesare, cu validări pe fiecare câmp.
    *   Generarea automată a unui număr unic pentru factură, conform unui format prestabilit.
    *   Calcularea automată a totalurilor (subtotal, TVA, total general).
    *   Stocarea corectă a facturii în baza de date, cu posibilitatea de a reveni la ea ulterior.

*   **Exemple de utilizare:**

    *   Crearea unei facturi pentru un client nou cu mai multe produse, aplicând discounturi pe anumite produse.
    *   Crearea unei facturi recurente pentru un abonament lunar, cu generare automată la data scadentă.

### 3.2 Vizualizarea și editarea facturilor

*   **Descriere:** Sistemul trebuie să permită vizualizarea și editarea facturilor existente, cu respectarea regulilor de validare și menținerea unui istoric al modificărilor.

*   **Flux de lucru:**

    1.  Utilizatorul caută factura dorită (după număr, dată, client, sumă, status etc.).
    2.  Sistemul afișează detaliile complete ale facturii.
    3.  Utilizatorul poate edita câmpurile permise, în funcție de stadiul facturii (ex: nu se pot edita facturile deja plătite sau trimise la e-Factura).
    4.  Sistemul validează modificările efectuate.
    5.  Utilizatorul salvează modificările.
    6.  Sistemul generează un istoric al modificărilor, cu data, ora și utilizatorul care a efectuat modificarea.

*   **Criterii de acceptare:**

    *   Căutarea eficientă a facturilor după diverse criterii, cu posibilitatea de filtrare și sortare.
    *   Afișarea corectă a tuturor detaliilor facturii, într-un format lizibil și ușor de înțeles.
    *   Editarea câmpurilor permise, cu validarea datelor introduse.
    *   Generarea și stocarea unui istoric complet al modificărilor, cu informații despre utilizator și data/ora modificării.

*   **Exemple de utilizare:**

    *   Modificarea adresei de facturare a unui client înainte de trimiterea facturii.
    *   Corectarea unei erori de cantitate pe o factură aflată în stadiul de "draft".
    *   Vizualizarea istoricului modificărilor pentru o factură.

### 3.3 Stocarea facturilor

*   **Descriere:** Sistemul trebuie să stocheze facturile într-un format digital securizat, permițând accesul controlat, recuperarea facilă și arhivarea pe termen lung.

*   **Criterii de acceptare:**

    *   Stocarea facturilor în format PDF/A (standard pentru arhivare pe termen lung), cu posibilitatea de a genera și descărca facturi în alte formate (PDF, XML, etc.).
    *   Indexarea metadatelor facturilor (număr, dată, client, sumă, status) pentru căutare rapidă și eficientă.
    *   Asigurarea integrității datelor stocate prin mecanisme de control al versiunilor, backup periodic și restaurare în caz de nevoie.
    *   Respectarea legislației privind arhivarea electronică a documentelor contabile.

### 3.4 Căutarea facturilor

*   **Descriere:** Sistemul trebuie să permită căutarea rapidă și eficientă a facturilor după diverse criterii, cu opțiuni avansate de filtrare și sortare.

*   **Criterii de acceptare:**

    *   Căutare full-text după diverse câmpuri (ex: număr factură, nume client, descriere produs/serviciu).
    *   Filtrare după intervale de date, status plată (plătit, neplătit, parțial plătit, etc.), tip factură (emisă, primită), etc.
    *   Sortare a rezultatelor căutării după diverse criterii (ex: dată, sumă, client).
    *   Afișarea rezultatelor căutării într-un format clar și concis, cu posibilitatea de a accesa detaliile complete ale facturii.

### 3.5 Raportarea facturilor

*   **Descriere:** Sistemul trebuie să genereze rapoarte personalizabile privind facturile emise și primite, oferind o imagine clară asupra situației financiare și permițând analiza detaliată a datelor.

*   **Criterii de acceptare:**

    *   Rapoarte standard predefinite:
        *   Vânzări pe perioadă (zilnic, săptămânal, lunar, anual).
        *   Încasări pe perioadă.
        *   Facturi restante (cu detalii despre termenele de plată depășite).
        *   Rapoarte TVA (cu detalierea bazei impozabile și a TVA-ului colectat/deductibil).
        *   Rapoarte pe client/furnizor.
    *   Posibilitatea de a personaliza rapoartele prin selectarea câmpurilor, a filtrelor și a perioadelor de timp.
    *   Posibilitatea de a exporta rapoartele în diverse formate (CSV, Excel, PDF) pentru analiză ulterioară.

### 3.6 Anularea facturilor și note de credit

*   **Descriere:** Sistemul trebuie să permită anularea facturilor și emiterea de note de credit, cu respectarea legislației în vigoare, menținerea unui istoric complet al modificărilor și actualizarea automată a datelor contabile.

*   **Criterii de acceptare:**

    *   Anularea unei facturi este posibilă doar dacă aceasta nu a fost încă plătită integral și nu a fost trimisă la e-Factura (sau se gestionează corect și aceste scenarii).
    *   Emiterea de note de credit pentru corectarea facturilor (ex: erori de preț, cantitate).
    *   Generarea automată de documente justificative pentru anulări și note de credit.
    *   Actualizarea automată a soldului clientului și a rapoartelor contabile în urma anulării sau emiterii unei note de credit.
    *   Menținerea unui istoric complet al anulărilor și notelor de credit, cu informații despre utilizator, data/ora și motivul anulării/emiterii.

### 3.7 Integrarea cu alte module

*   **Descriere:** Modulul trebuie să se integreze cu alte module ale aplicației (e-Factura, managem

## 4. Cerințe non-funcționale

Cerințele non-funcționale descriu calitățile și constrângerile sistemului, cum ar fi performanța, securitatea, utilizabilitatea, fiabilitatea și scalabilitatea. Acestea sunt la fel de importante ca și cerințele funcționale pentru succesul proiectului.

### 4.1 Performanță

*   **Descriere:** Sistemul trebuie să ofere timpi de răspuns rapizi și să gestioneze un volum mare de date și tranzacții, asigurând o experiență fluentă pentru utilizatori.

*   **Criterii de acceptare:**

    *   **Timp de răspuns:**
        *   Timpul de răspuns pentru încărcarea unei pagini (ex: lista facturilor, detaliile unei facturi) să fie sub 2 secunde în 95% din cazuri, cu o conexiune la internet standard.
        *   Timpul de răspuns pentru operațiuni complexe (ex: generarea rapoartelor pe perioade mari) să fie sub 5 secunde.
    *   **Capacitate de procesare:**
        *   Sistemul trebuie să poată gestiona cel puțin 1000 de facturi pe oră în condiții normale de utilizare.
        *   Sistemul trebuie să poată gestiona un vârf de trafic de X utilizatori simultani, fără degradarea semnificativă a performanței (X va fi definit în funcție de estimările de utilizare).
    *   **Utilizarea resurselor:**
        *   Utilizarea CPU și a memoriei serverului să se mențină sub praguri acceptabile (ex: sub 70% în condiții normale de utilizare).

*   **Exemple:**

    *   Generarea unui raport lunar cu 10000 de facturi trebuie să dureze mai puțin de 5 secunde.
    *   Căutarea unei facturi după număr trebuie să returneze rezultatele în mai puțin de 1 secundă.

### 4.2 Securitate

*   **Descriere:** Sistemul trebuie să protejeze datele sensibile ale companiei și ale clienților, respectând standardele de securitate și legislația în vigoare (ex: GDPR).

*   **Criterii de acceptare:**

    *   **Autentificare și autorizare:**
        *   Autentificare bazată pe nume de utilizator și parolă, cu politici de complexitate a parolelor și expirare periodică.
        *   Autorizare bazată pe roluri, cu control granular al accesului la date și funcționalități (ex: un utilizator cu rol de "vizualizator" nu poate edita facturi).
    *   **Criptarea datelor:**
        *   Criptarea datelor sensibile (ex: datele de plată, datele personale, informații financiare) atât în tranzit (folosind HTTPS), cât și în repaus (folosind algoritmi de criptare puternici).
    *   **Audit trail:**
        *   Menținerea unui audit trail detaliat pentru toate operațiunile relevante (ex: creare, editare, anulare factură, acces la date, logare utilizator), cu informații despre utilizator, data/ora și acțiunea efectuată.
    *   **Protecție împotriva atacurilor:**
        *   Implementarea de măsuri de protecție împotriva atacurilor comune (ex: SQL injection, Cross-Site Scripting, brute-force).
    *   **Conformitate cu GDPR:**
        *   Respectarea prevederilor GDPR privind protecția datelor personale.

*   **Exemple:**

    *   Accesul la datele financiare ale companiei este permis doar utilizatorilor cu rol de "contabil" sau "administrator".
    *   Parolele utilizatorilor trebuie să conțină cel puțin 8 caractere, litere mari și mici, cifre și simboluri.

### 4.3 Utilizabilitate

*   **Descriere:** Sistemul trebuie să fie ușor de utilizat și intuitiv, oferind o experiență plăcută și eficientă pentru utilizatori, indiferent de nivelul lor de experiență tehnică.

*   **Criterii de acceptare:**

    *   **Interfață intuitivă:**
        *   Navigare clară și logică, cu meniuri și butoane ușor de înțeles.
        *   Elemente de interfață (ex: formulare, tabele) consistente și ușor de utilizat.
        *   Utilizarea unui design responsive, adaptabil la diverse dimensiuni de ecran (desktop, tabletă, mobil).
    *   **Feedback și asistență:**
        *   Mesaje de eroare clare și informative, care să ofere utilizatorului indicații despre cum să corecteze problema.
        *   Documentație online (ex: manual de utilizare, FAQ) și suport pentru utilizatori (ex: email, telefon).
    *   **Accesibilitate:**
        *   Respectarea standardelor de accesibilitate web (WCAG) pentru a asigura utilizarea sistemului și de către persoanele cu dizabilități.

*   **Exemple:**

    *   Un utilizator nou trebuie să poată crea o factură fără a consulta manualul de utilizare.
    *   Mesajele de eroare trebuie să specifice exact câmpul care conține o eroare și tipul erorii.

### 4.4 Fiabilitate

*   **Descriere:** Sistemul trebuie să fie stabil și să funcționeze corect în mod constant, minimizând downtime-ul și asigurând integritatea datelor.

*   **Criterii de acceptare:**

    *   **Disponibilitate:**
        *   Disponibilitate de 99.9% (excluzând perioadele de mentenanță programată).
    *   **Toleranță la erori:**
        *   Sistemul trebuie să gestioneze corect erorile și excepțiile, fără a afecta integritatea datelor sau funcționarea generală.
    *   **Backup și recuperare:**
        *   Implementarea unui sistem de backup automat și periodic al datelor, cu posibilitatea de restaurare rapidă în caz de nevoie.
    *   **Monitorizare:**
        *   Monitorizare continuă a performanței și a disponibilității sistemului, cu alerte automate în caz de probleme.

*   **Exemple:**

    *   Sistemul trebuie să funcționeze corect chiar și în cazul unei creșteri bruște a numărului de utilizatori.
    *   În cazul unei erori, sistemul trebuie să afișeze un mesaj informativ și să nu piardă date.

### 4.5 Scalabilitate

*   **Descriere:** Sistemul trebuie să poată gestiona o creștere a volumului de date, a numărului de utilizatori și a numărului de tranzacții, fără a afecta performanța sau fiabilitatea.

*   **Criterii de acceptare:**

    *   **Scalabilitate verticală:** Posibilitatea de a crește resursele serverului (ex: CPU, memorie, spațiu de stocare) pentru a face față unui volum mai mare de date și tranzacții.
    *   **Scalabilitate orizontală:** Posibilitatea de a adăuga servere suplimentare pentru a distribui load-ul și a asigura o performanță constantă.
    *   **Testare de stres:** Testarea sistemului sub condiții de load maxim, pentru a identifica eventualele puncte slabe și a asigura scalabilitatea.

*   **Exemple:**

    *   Sistemul trebuie să poată gestiona o creștere cu 50% a numărului de facturi procesate lunar, fără a afecta timpii de răspuns.

## 5. Dependențe și integrări

Modulul de management al facturilor depinde de următoarele module:

*   **e-Factura:** [Descriere succintă a integrării]
*   **Managementul încasărilor:** [Descriere succintă a integrării]
*   **Rapoartări contabile:** [Descriere succintă a integrării]
*   **Managementul plăților:** [Descriere succintă a integrării]
*   **Capturi facturi primite:** [Descriere succintă a integrării]

Consultați diagrama [Qlarp-arhitectura.drawio](Qlarp-arhitectura.drawio) pentru o reprezentare vizuală.

## 6. Matricea RACI

Matricea RACI definește rolurile și responsabilitățile diferitelor părți implicate în proiectul modulului de management al facturilor. Acesta clarifică cine este Responsabil (R), cine Aprobă (A), cine este Consultat (C) și cine este Informat (I) pentru fiecare activitate cheie.

| Activitate                                     | Responsabil         | Aprobă          | Consultat                                      | Informat                                         |
| --------------------------------------------- | ------------------- | --------------- | --------------------------------------------- | ------------------------------------------------ |
| Crearea specificației de business            | Scriere Tehnică     | Arhitect        | Business Owner, Manager de Proiect              | Echipa de Dezvoltare, Echipa de Testare          |
| Aprobarea specificației de business           | Business Owner      | Manager de Proiect | Arhitect, Scriere Tehnică                      | Echipa de Dezvoltare, Echipa de Testare          |
| Crearea specificației tehnice                 | Arhitect            | Manager de Proiect | Echipa de Dezvoltare, Scriere Tehnică          | Business Owner                                   |
| Dezvoltarea modulului                         | Echipa de Dezvoltare | Arhitect        | Echipa de Testare, Scriere Tehnică             | Business Owner, Manager de Proiect              |
| Testarea modulului                            | Echipa de Testare   | QA Manager      | Dezvoltatori, Scriere Tehnică                 | Business Owner, Manager de Proiect              |
| Implementarea modulului în producție           | Echipa DevOps       | Manager de Proiect | Arhitect, Echipa de Dezvoltare, Echipa de Testare | Business Owner                                   |
| Training utilizatori finali                   | Echipa de Training/Suport | Manager de Proiect | Scriere Tehnică                            | Business Owner                                   |
| Menținerea și suportul modulului               | Echipa de Suport    | Manager de Proiect | Echipa de Dezvoltare                         | Business Owner, Utilizatori Finali               |
| Integrarea cu modulul e-Factura               | Echipa de Dezvoltare | Arhitect        | Echipa care gestionează e-Factura             | Business Owner, Manager de Proiect              |
| Integrarea cu modulul Managementul Încasărilor | Echipa de Dezvoltare | Arhitect        | Echipa care gestionează Managementul Încasărilor | Business Owner, Manager de Proiect              |
| Gestionarea incidentelor și a bug-urilor       | Echipa de Suport/Dezvoltare | Manager de Proiect | Arhitect                                      | Business Owner, Utilizatori Finali               |

