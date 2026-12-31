# BackCut Studio

Kosárlabda-meccsvideó klipvágó Macre (Apple Silicon és Intel). A videók, a klipek és a projektek mind a saját gépeden maradnak.

## Letöltés és telepítés
1. Töltsd le a `BackCut-Studio-1.1.0.dmg` fájlt a [Releases](https://github.com/ktamas4/backcut-studio-download/releases/latest) oldalról.
2. Nyisd meg, és húzd a **BackCut Studio** ikont az Alkalmazások mappába.
3. Első indításkor: jobb klikk az appon › **Megnyitás** › Megnyitás. (Ha a Mac így is letiltja, Terminálban: `xattr -cr "/Applications/BackCut Studio.app"`)

## Rövid használati útmutató

### 1. Meccs megnyitása
A **Meccs** fülön nyisd meg a meccs videófájlját a gépedről. Hosszú, több GB-os felvétel is mehet, nem kell sehova feltölteni.

### 2. Klipek vágása
Nézd a meccset, és amikor történt valami, nyomd meg az egyik klipgombot:
- **4 mp** (billentyű: `1`), **6 mp** (`2`), **9 mp** (`3`)
- A gomb a megnyomás előtti utolsó 4 / 6 / 9 másodpercet menti el klipnek, azonnal.
- Mentés után rögtön rátehetsz címkéket: **Esemény** (pl. Dobás, Védekezés, Eladott labda), **Játékos** és **Figura**.

### 2b. Csak időpont mód
A **Meccs** fülön a **Mód** kapcsolóval választhatsz: **Klip mentése** vagy **Csak időpont**.

- **Csak időpont** módban az `1` / `2` / `3` gomb vagy billentyű nem vág videót, csak feljegyzi a megnyomás előtti szakasz kezdetét és végét, a címkékkel együtt. Ez YouTube-videónál is működik.
- Az **Időpontlista** fülön látod a feljegyzett szakaszokat. Egy bejegyzést kijelölve a **Kezdés −/+** és **Vég −/+** gombokkal arrébb tolhatod az elejét és a végét, átcímkézheted (Esemény, Játékos, Figura), vagy törölheted (**Időpont törlése**).
- A **Másolás** gomb szöveges listát tesz a vágólapra. Az első sorban a forrás (a fájl neve vagy a YouTube-link) áll, utána soronként egy szakasz, például:
  `00:12:34–00:12:43 · Dobás · 7 Kovács · Horns`
- YouTube-videónál minden sor végén ott van az adott pillanatra ugró link is.
- A listát fájlba is mentheted: **TXT**, **CSV**, vagy helyi fájlnál **ffmpeg parancsok** (ezekkel a parancsokkal a gép kivágja a szakaszokat).
- A **Klipek készítése** gomb a bejegyzésekből valódi klipeket csinál, ha helyi fájl van megnyitva.
- Tipp: a kimásolt listát odaadhatod egy AI-nak vagy egy vágóprogramnak, és az összevágja belőle a videót.

### 3. Klipek rendezése
A **Klipek** fülön:
- Szűrhetsz és csoportosíthatsz hossz, esemény, játékos és figura szerint.
- Rákattintva a klip helyben lejátszódik.
- A két fogantyúval rövidítheted vagy hosszabbíthatod (a hosszabbítás a meccsvideó folytatását is behúzza).
- **Mappákat** hozhatsz létre, és a klipeket húzással pakolhatod köztük.
- Egy klipet, több kijelöltet vagy egy egész mappát exportálhatsz, mindegyik külön MP4 lesz.

### 4. Összeállítás egy videóvá
Az **Összeállítás** fülön:
- Tedd a klipeket az idővonalra (egy egész mappát is küldhetsz ide), és húzással rendezd sorba.
- A klipek közé átmenetet választhatsz: Nincs, Áttűnés, Elsötétítés.
- Bárhova tehetsz feliratot a képre, választható időtartamra.
- **Exportálás MP4-be**: egyetlen videó készül az egészből.

### 5. Automatikus felirat
A megnyomott címkék neve (pl. „Dobás · 7 Kovács · Horns”) automatikusan felirat lesz a klipen. Exportálásnál egy kapcsolóval döntöd el, hogy rákerüljön-e.

### 6. Beállítások
A **Beállítások** fülön átírhatod a három klipgomb hosszát (pl. a 9-et 15-re), és szerkesztheted az események, a játékosok (keret) és a figurák listáját.
