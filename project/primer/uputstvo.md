# Company Success – plan za MS Project (korak po korak)

Pretpostavka: početak **pon 16.11.2026**, radni dani pon–pet. 15.12.2026 je utorak, a 20.12. je nedelja.

## 0. Podešavanje projekta
1. **File > New > Blank Project**.
2. **Project > Project Information**: Start date = 16.11.2026, Status date = npr. 30.11.2026.
3. **File > Options > Schedule**: New tasks = *Auto Scheduled*, Duration in = Days.
4. **Project > Change Working Time > Exceptions**: dodaj izuzetak „Klijent nedostupan“ od 03.12. do 05.12.2026 i označi ga kao **Nonworking**.

## 1. Zadaci (Task Name / Duration / Predecessors)
Kucaj ih u Gantt Chart. Podzadatke uvuci sa **Alt+Shift+→** (Indent); faza tada postaje summary task.

| ID | Zadatak | Trajanje | Predecessor | Napomena |
|---|---|---|---|---|
| 1 | **1. Prostor, dobavljači i pozivnice** | | | summary |
| 2 | Izbor i rezervacija prostora | 3d | | **Note** |
| 3 | Angažovanje keteringa | 2d | 2 | |
| 4 | Angažovanje dekoracije | 2d | 3SS | **SS veza** |
| 5 | Angažovanje tehničke opreme | 2d | 3SS | |
| 6 | Izrada pozivnica | 2d | 2 | |
| 7 | Slanje pozivnica | 1d | 6FS+1d | **lag** (štampa) |
| 8 | ◆ Prostor i dobavljači potvrđeni | 0d | 3;4;5 | **milestone** |
| 9 | **2. Program događaja** | | | |
| 10 | Govori | 2d | 8 | |
| 11 | Zabavne aktivnosti | 3d | 10SS+1d | SS + lag |
| 12 | Nagradne igre | 2d | 10 | |
| 13 | Odobrenje programa (klijent) | 1d | 11;12 | |
| 14 | **3. Tehnička oprema i podrška** | | | |
| 15 | Ozvučenje i svetla | 2d | 13 | |
| 16 | Projektori i multimedijalne prezentacije | 2d | 15SS | **split** (vidi korak 4) |
| 17 | Testiranje tehnike | 1d | 15;16 | |
| 18 | Buffer – korekcije i prilagođavanja | 2d | 17 | **Note** („rezerva vremena“) |
| 19 | **4. Materijali, osoblje, logistika** | | | paralelno |
| 20 | Materijali za goste | 3d | 13 | |
| 21 | Koordinacija osoblja | 2d | 13 | |
| 22 | Logistika transporta | 2d | 13 | |
| 23 | Finalna proba i testiranje | 1d | 18;20;21;22 | **Deadline 10.12.** |
| 24 | **5. Ugostiteljstvo i ketering** | | | |
| 25 | Meni (obroci) | 2d | 8 | |
| 26 | Izbor pića | 1d | 25SS | |
| 27 | Specijalni zahtevi gostiju | 1d | 7;25 | **Note** (alergije, vegan…) |
| 28 | Finalna potvrda broja gostiju | 1d | 27 | |
| 29 | **6. Događaj i zatvaranje** | | | |
| 30 | ◆ Završni sastanak pred događaj | 0d | 23;28 | milestone, constraint *Start No Earlier Than* 14.12. |
| 31 | Proslava „Company Success“ | 1d | 30 | *Start No Earlier Than* 15.12. |
| 32 | Evaluacija događaja | 2d | 31 | |
| 33 | Izveštaj projekta | 1d | 32 | constraint **Finish No Later Than 20.12.** |
| 34 | ◆ Kraj projekta | 0d | 33 | milestone |

Ovo pokriva dve vrste veza (**FS** i **SS**) i lag (+1d). Ako želiš i **FF**, stavi za zadatak 26 predecessor `25FF`.

- **Deadline**: dvoklik na 23 > Advanced > Deadline = 10.12.2026.
- **Constraint**: dvoklik na 33 > Advanced > Constraint type = *Finish No Later Than*, datum 20.12.2026.

## 2. Rekurentni zadatak
**Task > Task (strelica) > Recurring Task…**
- Name „Nedeljni statusni sastanak“, Duration 1h, Weekly, **Thursday**, od 19.11. do 10.12.2026.
- Sastanak 03.12. pada u neradni period. Project će pitati šta da radi s njim; izaberi da ga preskoči (ili ga pomeri na 02.12.) i to objasni u Note-u.

## 3. Resursi (View > Resource Sheet) – sva tri tipa
| Resurs | Type | Cena | Max/napomena |
|---|---|---|---|
| Projektni menadžer | Work | 30 €/h | 100% |
| Event koordinator | Work | 22 €/h | 100% |
| Asistent | Work | 15 €/h | 100% |
| Tehničar | Work | **Std 25 €/h, Ovt 35 €/h**, od 01.12. 40 €/h | **Max 50%** + **Note** |
| Osoblje | Work | 12 €/h | 300% (3 osobe) |
| Pozivnice | Material, label „kom“ | 2 € | |
| Dekoracija (paket) | Material | 1.500 € | |
| Zakup prostora | **Cost** | – | |
| Ketering usluga | **Cost** | – | |
| Najam tehnike | **Cost** | – | |

- **Dve cene i opterećenje (tehničar)**: dvoklik > General: Max units 50%. Na tabu Costs, Rate table A: Standard 25, Overtime 35, a u drugi red upiši Effective Date 01.12.2026 sa 40 / 50 €/h. Tab **Notes**: „Spoljni saradnik, dostupan pola radnog vremena; prekovremeni rad 35 €/h.“
- **Dodela**: Resource > Assign Resources (Alt+F10). Raspored je takav da niko nije preopterećen:
  - Projektni menadžer → 2, 6, 10, 12, 13, 21, 32, 33
  - Event koordinator → 3, 11, 20, 23, 31
  - Asistent → 16, 25, 27, 28
  - Tehničar (50%) → 5, 15, 17, 18
  - Osoblje → 4, 7, 22, 26 (100%), 23 (200%), 31 (300%)
  - Pozivnice (150) → 7; Dekoracija (1) → 4
  - Zakup prostora → 2 (7.000 € u koloni Cost), Ketering usluga → 28 (10.000 €), Najam tehnike → 5 (2.500 €)
- Ukupno ispada **29.316 €** (proverio sam u aplikaciji `ProjectClone.html`).
- Ako se pojavi crveni overallocation indikator, reši ga sa **Resource > Level All** ili smanji Units.
- **Budžet**: Project > Project Information > **Statistics** → Cost mora biti ≤ 30.000 €.

## 4. Splitovan zadatak
Klikni **Task > Split Task** (ikonica makaza) i prevuci deo trake zadatka 16 udesno za 1 dan. Na traci će se pojaviti isprekidan prekid.

## 5. Notes (minimum 3)
Zadaci 2, 18, 27 (i rekurentni sastanak): desni klik > **Notes**.

## 6. Pregled, kritična putanja, baseline
- **Kritične aktivnosti**: Gantt Chart Format > ☑ **Critical Tasks** (crvene trake). Ovo su delovi plana čije kašnjenje pomera ceo projekat.
- **Timeline**: View > ☑ Timeline. Desni klik na faze/milestone-ove > *Add to Timeline*.
- **Ukupni troškovi**: dodaj kolonu **Cost** (desni klik na zaglavlje > Insert Column > Cost) i uključi Format > ☑ **Project Summary Task**.
- **Baseline**: Project > Set Baseline > Set baseline (Baseline) > Entire project. Proveri: View > Tracking Gantt.
- **Grid i status datum**:
  - Gantt Chart Format > **Gridlines > Gridlines…**: uključi linije za *Gantt Rows* i **Status Date** (npr. crvena isprekidana).
  - Project > **Status Date** = 30.11.2026.
- Sačuvaj kao `.mpp`.

## Brza provera zahteva
- [ ] 2+ tipa veza (FS, SS) + lag
- [ ] Work + Material + Cost resursi
- [ ] Rekurentni zadatak, split, milestone
- [ ] Notes na ≥3 zadatka
- [ ] Baseline, gridlines, status date
- [ ] Resurs sa 2 cene + Max units + Note
- [ ] Neradni 03–05.12, deadline 10.12, constraint 20.12, završni sastanak (milestone)
- [ ] Ukupni trošak ≤ 30.000 €, kritična putanja vidljiva
