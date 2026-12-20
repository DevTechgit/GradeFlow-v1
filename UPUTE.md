# GradeFlow – SQLite i IndexedDB

Otvori index.html preko Live Servera. Internet je potreban za sql.js CDN.

Svi predmeti, ocjene i postavke nalaze se u SQLite tabelama. IndexedDB čuva binarnu kopiju baze u GradeFlow / baze / gradeflow-db. F12 > Storage > Indexed DB. Koristi isti preglednik, adresu i port. Ne koristi više otvorenih kartica za istovremeno uređivanje.

Prije prelaska iz stare verzije izvezi JSON kopiju u staroj aplikaciji i uvezi je u novoj. Stari ključevi se ne čitaju niti brišu automatski. Nova baza počinje s tri testna predmeta. Uvoz zamjenjuje sve podatke; reset prazni predmete i ocjene. Ako si unosio podatke direktno u staru SQL bazu koji nisu u JSON kopiji, sačuvaj ih zasebno prije prelaska.

Podaci.js upravlja bazom; aplikacija.js čeka asinhrone funkcije i prikazuje podatke. HTML i CSS ostaju isti.
