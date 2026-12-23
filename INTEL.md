# Intel Mac grana

Neslužbeni fork projekta [vorssaint/vorssaint-utils](https://github.com/vorssaint/vorssaint-utils), za vlastitu upotrebu na Intel Macu. Službena verzija podržava samo Apple Silicon. Nije povezan s autorom projekta i ne objavljuje gotove aplikacije (vidi [TRADEMARKS.md](TRADEMARKS.md)).

- Grana: `intel-mac`
- Osnova: `v3.4.7`
- Građeno i pokrenuto na: MacBookPro16,1 (i9-9880H), macOS 26.7.4, Xcode 26.5

## Promjene

### 1. Gradnja za Intel - `build.sh`
`TARGET` je `x86_64-apple-macosx14.0` umjesto `arm64-apple-macosx14.0`.

### 2. Temperature CPU-a i GPU-a - `Sources/Vorssaint/Services/SystemMonitor/SystemMonitor.swift`
Original traži samo senzore Apple čipova (`Tp*`, `Te*`, `Tg*`), kojih na ovom Macu nema, pa temperature ostaju prazne.

- `isIntelCPUCoreKey`: senzori jezgri `TC1C` do `TC9C`, prikazuje se najtoplija jezgra
- `isGPUTemperatureKey`: uz `Tg*` i `TG*`, prikazuje se najtopliji senzor
- obje su iza `#if arch(x86_64)`, pa se gradnja za Apple Silicon ne mijenja
- koriste se na tri mjesta u `prepareIfNeeded`: popis `all`, `cpuKeys` i `gpuKeys`

Očitano na ovom Macu pod opterećenjem: jezgre 77 do 93 °C, GPU (`TGDD`) 72 °C.

## Što na Intelu i dalje ne radi
- Upravljanje ventilatorima nije prilagođeno ni provjereno. Ima vlastito traženje senzora (`FanControlHardware.swift`), koje namjerno nije mijenjano.
- `--selftest` javlja `no SMC temperature keys`: i on traži samo Apple senzore. Upozorenje je očekivano.

## Nadogradnja na novu verziju
Ažuriranja iz aplikacije ne prihvaćati: službena verzija ne radi na Intelu.

`origin` je službeni repo, `fork` je ovaj.

```bash
git fetch origin --tags
git switch intel-mac
git merge vX.Y.Z
grep '^TARGET=' build.sh                                             # mora pisati x86_64
grep -n 'isIntelCPUCoreKey\|isGPUTemperatureKey' Sources/Vorssaint/Services/SystemMonitor/SystemMonitor.swift   # 2 definicije i 4 poziva
./build.sh --install
lipo -archs /Applications/Vorssaint.app/Contents/MacOS/Vorssaint     # x86_64
git push fork intel-mac
```

Zatim u aplikaciji provjeriti temperature i ovdje upisati novu osnovu. Ako je autor u međuvremenu dodao podršku za Intel, ova grana više ne treba.
