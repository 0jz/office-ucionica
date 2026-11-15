# Office Učionica

Ovo je paket besplatnih aplikacija za učenje. Rade u browseru i služe za fakultetske vežbe umesto Office programa. Nije potrebna instalacija ni nalog: otvoriš stranicu i radiš.

**Otvori:** https://0jz.github.io/office-ucionica/

| Aplikacija | Folder | Šta radi |
|---|---|---|
| Project Učionica | [`project/`](project/) | Planiranje u stilu MS Project-a: Gantt, veze FS/SS/FF/SF sa lead/lag, resursi Work/Material/Cost, rekurentni i splitovani zadaci, baseline, status datum, kritična putanja i Timeline. Ima tutorial korak po korak i import/export MS Project XML-a. |

## Project Učionica

- **File › Tutorial**: 15 koraka domaćeg „Company Success“. Za svaki korak dobiješ putanju kroz menije u pravom MS Project-u i proveru da li je korak urađen. Ako zapneš, dugme „Uradi umesto mene“ sam uradi korak.
- **File › Učitaj gotov primer**: odmah prikazuje ceo završen plan.
- **Task/View › Gantt Chart ▾** otvara sve ugrađene prikaze kao u MS Project-u: Calendar, Gantt Chart, Network Diagram, Resource Sheet, Resource Usage, Resource Form, Resource Graph, Task Usage, Task Form, Task Sheet, Team Planner, Timeline i Tracking Gantt.
- **View › Tables** (ili klik na gornji levi ugao tabele): bira tabelu pored Gantt-a, kao u MS Project-u.

  | Tabela | Kolone |
  |---|---|
  | Entry | trajanje, datumi, veze, resursi, trošak |
  | Cost | trošak, baseline, odstupanje, stvarno, preostalo |
  | Schedule | Late Start, Late Finish, Free Slack, Total Slack |
  | Work | rad u satima u odnosu na baseline |
  | Variance | odstupanje datuma od baseline-a |
  | Summary | pregled sa % Complete, troškom i radom |
  | Tracking | stvarni datumi i trajanja; % Complete se unosi dvoklikom |
  | Usage | rad, trajanje i datumi |
- **Export XML**: pravi fajl koji se otvara u pravom MS Project-u (File › Open › XML Format). Neradne dane, split, drugu cenu resursa i baseline posle toga treba podesiti ručno u Project-u.
- U [`project/primer/`](project/primer/) su gotov XML i pisano uputstvo za MS Project.
- Self-test: otvori `project/?test` (naslov kartice postaje „TEST OK“).

Plan se čuva samo u tvom browseru (localStorage). Za deljenje sa drugima koristi Export XML.

## Dodavanje nove aplikacije u paket

1. Napravi novi folder (npr. `slides/`) sa `index.html`. Neka to bude jedan fajl, bez build koraka.
2. Dodaj karticu za nju u glavni `index.html` i red u tabelu iznad.

---
Edukativni projekat, nije povezan sa Microsoft-om. Microsoft Project je zaštitni znak kompanije Microsoft.

## Licenca

MIT – vidi [LICENSE](LICENSE).
