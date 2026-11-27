# Magazinul Slatina

Proiect universitar realizat cu WordPress, WooCommerce și tema Storefront. Am folosit un magazin local pentru a arăta cum pot schimba din cod aspectul paginilor și ce se întâmplă când clientul adaugă un produs în coș.

## Ce am urmărit în proiect

- **Filtre PHP.** Exemplele schimbă textul butonului, trimit clientul la coș după adăugare și dezactivează cupoanele.
- **Acțiuni PHP.** Exemplele adaugă un mesaj lângă zona de cumpărare și o taxă de 10 lei pentru un coș cu subtotal sub 100 lei.
- **CSS.** Regulile schimbă aspectul prețului, al butonului și al cardurilor din catalog.
- **Șabloane WooCommerce.** Șablonul de titlu controlează cum este afișat numele produsului.

Documentația prezintă atât modificări din proiect, cât și exemple de personalizare. Pentru fiecare indică fișierul de pornire, codul modificat și efectul în pagină.

## Unde se află codul

| Cale în proiectul local | Ce găsesc acolo |
|---|---|
| `app/public/wp-content/themes/storefront/functions.php` | Funcțiile și legăturile lor cu hook-urile WordPress și WooCommerce |
| `app/public/wp-content/themes/storefront/style.css` | Regulile de aspect |
| `app/public/wp-content/themes/storefront/woocommerce/` | Șabloanele WooCommerce din temă |

În copia pentru GitHub, `wp-content/` poate fi pus direct în rădăcina repository-ului, lângă acest README. Liniile din documentație se referă la copia folosită la prezentare.

## Cum deschid proiectul

Pentru a reface magazinul cu produsele și paginile sale, folosesc un export Local care conține `wp-content` și baza de date SQL. În Local aleg **Import** sau trag arhiva ZIP în aplicație. După import, pornesc site-ul și deschid o pagină de produs.

Codul din repository poate fi consultat direct pe GitHub. Exportul complet se păstrează separat sau se include în predare dacă a fost verificat pentru date sensibile. Baza de date conține, printre altele, produsele și setările magazinului.

Pentru o demonstrație rapidă, deschid un produs simplu, în stoc, apăs **Adaugă în coș** și urmăresc dacă ajung pe pagina coșului.

Instrucțiuni de import și export: [Local](https://localwp.com/help-docs/getting-started/how-to-import-a-wordpress-site-into-local/).

**Autor:** Diaconescu Rareș Theodor
