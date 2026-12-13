# gemispar-server – technická analýza a plán

Stav: technický plán navazující na specifikaci 1.0  
Navazuje na `02-PROJECT-SPECIFICATION.md`.

## 1. Architektonické principy

1. Protokolové vrstvy Gemini, Titan a Spartan musí být oddělené.
2. Společný kód smí obsahovat pouze funkce, jejichž sémantika je skutečně společná.
3. Bezpečnostní hranice se musí opírat o procesní a souborová oprávnění OS, nikoliv jen o aplikační kontroly.
4. Nedůvěryhodný síťový vstup nesmí způsobit panic.
5. Každý zdroj musí mít explicitní limity.
6. Závislosti vybírat konzervativně; preferovat Rustls před OpenSSL.
7. Specifikace protokolů mají přednost před intuicí nebo chováním existujících serverů.

## 2. Navrhovaná struktura repozitáře

```text
gemispar-server/
├── Cargo.toml
├── Cargo.lock
├── rust-toolchain.toml
├── AGENTS.md
├── README.md
├── LICENSE
├── docs/
│   ├── 01-DEVELOPMENT-SETUP.md
│   ├── 02-PROJECT-SPECIFICATION.md
│   └── 03-TECHNICAL-PLAN.md
├── crates/
│   ├── core/
│   ├── config/
│   ├── content/
│   ├── handlers/
│   ├── cgi-adapter/
│   ├── gemini-protocol/
│   ├── titan/
│   ├── spartan-protocol/
│   ├── server-runtime/
│   └── cli/
├── src/
│   └── main.rs
├── tests/
│   ├── gemini/
│   ├── titan/
│   ├── spartan/
│   └── security/
├── packaging/
│   ├── systemd/
│   └── debian/
└── examples/
    └── config/
```

Struktura je návrh, nikoliv závazek. Cargo workspace může být zpočátku jednodušší; crates rozdělovat až tam, kde to pomůže oddělení odpovědností a závislostí.

## 3. Procesní model

Distribuční executable může podporovat dva režimy:

```text
gemispar-server gemini --config /etc/gemispar/gemini.toml
gemispar-server spartan --config /etc/gemispar/spartan.toml
```

Systemd spustí každý režim samostatně.

### Gemini/Titan proces

- Bind na nakonfigurovaný TLS endpoint.
- TLS akceptace a SNI.
- Parsování Gemini požadavků.
- Rozlišení běžného Gemini požadavku a Titan uploadu podle specifikace.
- Předání požadavku obsahové vrstvě.
- Vygenerování odpovědi a korektní uzavření TLS.

### Spartan proces

- Bind na nakonfigurovaný TCP endpoint.
- Parsování Spartan požadavků.
- Validace délek a obsahu vstupu.
- Vynucení limitů uploadu a souběžnosti.
- Předání požadavku do obsahové vrstvy.
- Odpověď podle Spartan specifikace.

## 4. Bezpečnostní model

### 4.1 Unix účty a adresáře

Příklad cílového rozložení:

```text
/etc/gemispar/
    gemini.toml
    spartan.toml

/srv/gemispar/
    gemini/
        public/
        uploads/
    spartan/
        public/
        uploads/

/var/log/...
```

Příklad účtů:
- `gemispar-gemini`
- `gemispar-spartan`

Spartan účet nesmí mít právo číst ani zapisovat do Gemini dat. Gemini účet nesmí mít přístup k Spartan uploadům, pokud to není výslovně vyžadováno.

### 4.2 Upload

Upload handler musí:
- přijmout pouze cíle povolené konfigurací;
- odmítnout absolutní cesty a path traversal;
- bezpečně pracovat se symlinky;
- omezit maximální velikost;
- nepoužívat klientský název souboru jako bezpodmínečně důvěryhodnou cestu;
- zapisovat do dočasného souboru a dokončit atomickým přejmenováním, pokud to cílový filesystem umožňuje;
- definovat chování při kolizi názvů;
- definovat oprávnění a případné následné zpracování;
- nikdy automaticky nespouštět uploadovaný obsah.

### 4.3 CGI a dynamické handlery

Požadovány jsou obě varianty:

1. Nativní handler API pro handlery implementované v Rustu a sestavené do aplikace.
2. CGI adaptér pro spouštění externích programů jako samostatných procesů.

Nativní API má být protokolově neutrální, pokud to dává smysl. Protokolové adaptéry musí převést požadavek do společného modelu a výsledek do odpovědi konkrétního protokolu. Je nutné definovat, které vlastnosti požadavku jsou společné a které jsou specifické pro Gemini/Titan nebo Spartan.

Nedoporučuje se dynamické načítání Rust `.so` pluginů kvůli nestabilnímu ABI a bezpečnostním komplikacím. Nativní handlery budou v první fázi součástí kompilovaného executable.

CGI procesy musí:
- spouštět procesy s omezenými oprávněními a nikdy je nevykonávat uvnitř hlavního serverového procesu;
- definovat timeout, limity výstupu a počet souběžných procesů;
- předávat pouze přesně definované proměnné prostředí;
- nepředávat tajemství serveru;
- kontrolovat cesty ke skriptům;
- oddělit CGI pracovní adresáře;
- definovat, zda CGI smí zapisovat a kam.

Preferovat explicitní allowlist skriptů/handlerů před automatickým spouštěním libovolného souboru.

### 4.4 Síťové limity

Konfigurovat:
- maximální počet souběžných spojení;
- timeout pro navázání a čtení požadavku;
- maximální délku řádku/URI;
- maximální velikost uploadu;
- maximální počet CGI procesů;
- maximální velikost odpovědi nebo výstupu dynamického handleru, pokud je relevantní.

Přesné výchozí hodnoty stanovit po analýze specifikací a testování.

### 4.5 systemd hardening

Prověřit a postupně zapnout vhodné direktivy:
- `User=`, `Group=`
- `NoNewPrivileges=true`
- `PrivateTmp=true`
- `ProtectSystem=strict`
- `ProtectHome=true`
- `ReadWritePaths=`
- `RestrictSUIDSGID=true`
- `LockPersonality=true`
- `MemoryMax=`
- `TasksMax=`
- `CapabilityBoundingSet=`
- `AmbientCapabilities=`

Pokud se použijí privilegované porty, preferovat systemd socket activation nebo cílené capability místo běhu jako root. Konkrétní model vybrat až po rozhodnutí o portech a socket activation.

## 5. TLS a certifikáty

Předběžná volba:
- Rustls.
- TLS 1.2 a 1.3 podle aktuálních možností a požadavků protokolu.
- SNI pro virtuální hosting.
- Oddělená konfigurace certifikátů pro hosty.
- Bezpečné čtení privátních klíčů s omezenými oprávněními.

Automatická ACME správa je otevřená otázka. Pokud bude požadována, oddělit získávání/obnovování certifikátů od obsluhy požadavků a ošetřit obnovu bez neplánovaného výpadku.

Titan používá zabezpečené Gemini spojení; jeho uploadová logika musí být oddělena od běžného statického GET/čtení.

## 6. Konfigurace

Potvrzený formát: TOML.

Konfigurace by měla obsahovat:
- globální limity;
- listenery a porty;
- hosty a jejich kořenové adresáře;
- MIME mapování;
- povolené indexové soubory;
- přesměrování;
- upload cíle a limity;
- povolené dynamické handlery;
- cesty k certifikátům;
- logovací nastavení.

Požadavky:
- validovat při startu;
- při chybě uvést konkrétní položku;
- žádné tiché ignorování neznámých bezpečnostně významných voleb;
- tajemství neukládat do repozitáře;
- případný reload musí být atomický a nesmí vytvořit nekonzistentní konfiguraci.

## 7. Rust knihovny – předběžný shortlist

Konečný výběr až po ověření aktuální údržby, licencí, bezpečnostních záznamů a kompatibility s MUSL.

- TLS: `rustls`.
- Asynchronní runtime: rozhodnout mezi Tokio a jednodušším synchronním/thread-per-connection modelem.
- Konfigurace: `serde` + `toml`.
- CLI: `clap`.
- Logování: `tracing` a `tracing-subscriber`.
- MIME: `mime_guess` nebo vlastní omezená mapa.
- Chyby: `thiserror` pro knihovny; `anyhow` případně na hranici aplikace.
- Testování: standardní Rust testy a integrační testy.
- HTTP knihovny nepřidávat; projekt není HTTP server.

### Důležitá volba: async versus threads

Gemini je jednoduchý protokol a typické požadavky jsou malé. Není nutné automaticky zavádět Tokio.

Porovnat:
- Tokio: dobré pro mnoho souběžných spojení a async I/O; větší konceptuální a dependency footprint.
- Blokující I/O s omezeným thread poolem: jednodušší, ale nutno hlídat počet vláken a pomalé klienty.

Rozhodnutí udělat na základě očekávaného provozu a benchmarku. Nepřidávat runtime jen ze zvyku.

## 8. Testovací strategie

### Unit testy
- parsování URI a požadavků;
- validace hlaviček;
- mapování cest;
- MIME typy;
- stavové kódy;
- konfigurace;
- upload pravidla.

### Integrační testy
- Gemini přes TLS;
- SNI a více hostů, pokud budou podporovány;
- Titan upload;
- Spartan požadavek a upload;
- správné ukončení spojení;
- chybové odpovědi;
- souběžné požadavky.

### Bezpečnostní testy
- path traversal;
- symlinky;
- nulové a extrémní délky;
- neplatné kódování;
- pomalé/neúplné požadavky;
- příliš velké uploady;
- kolize názvů;
- pokusy o čtení cizího datového adresáře;
- pokusy Spartan procesu o přístup k Gemini souborům;
- CGI timeout a nadměrný výstup, pokud bude CGI podporováno.

### Kvalita a CI
Při každém pull requestu:
```bash
cargo fmt --check
cargo clippy --all-targets --all-features -- -D warnings
cargo test --all-targets
cargo build --release
```

Dále zvážit:
- `cargo audit`;
- `cargo deny`;
- test MUSL targetu;
- test na Debianu 13;
- fuzzing parserů (např. cargo-fuzz) před stabilním vydáním.

## 9. Etapy implementace

### Doporučené pořadí dynamického obsahu

Doporučuji nejprve navrhnout a implementovat nativní handler API, protože určí čisté rozhraní mezi protokolem a aplikační logikou. Následně přidat CGI adaptér jako samostatný procesní backend. Pokud bude CGI kompatibilita pro uživatele zásadní, lze obě části vyvíjet souběžně, ale až po schválení společného request/response modelu.

CGI není jen obecné spuštění programu: je nutné definovat přesné mapování Gemini, Titan a Spartan požadavků do CGI proměnných, standardního vstupu a výstupu. CGI/1.1 vzniklo pro HTTP prostředí, proto je třeba zdokumentovat protokolově specifické rozšíření nebo omezení a neprezentovat je jako univerzální kompatibilitu bez výhrad.


### Fáze 0 – rozhodnutí a bootstrap
- Uzavřít otevřené otázky v projektovém zadání, zejména CGI rozsah a pořadí.
- Vytvořit GitHub repo.
- Založit Cargo workspace.
- Přidat `AGENTS.md`.
- Nastavit CI a základní kontroly.

### Fáze 1 – protokolové základy Gemini
- TLS listener.
- Parser požadavku.
- Response writer.
- Stavové kódy.
- Testovací klientské scénáře.
- Bezpečné statické soubory.

### Fáze 2 – virtuální hosting a provoz
- SNI, pokud potvrzeno.
- Konfigurace hostů.
- Logování.
- systemd jednotka.
- Debian test.

### Fáze 3 – Titan
- Parser a validace Titan požadavků podle specifikace.
- Upload handler.
- Limity a bezpečné ukládání.
- Testy útoků na cesty a oprávnění.

### Fáze 4 – Spartan
- Samostatný listener a parser.
- Statický obsah.
- Upload.
- Samostatný proces a Unix účet.
- Testy izolace proti Gemini/Titan.

### Fáze 5 – stabilizace statického serveru
- Dokončit a otestovat pouze statický obsah.
- Ověřit bezpečnostní hranice Gemini/Titan a Spartan.
- Ověřit nasazení na Debianu 13.
- Vydat stabilní verzi bez CGI a dynamických handlerů.

### Fáze 6 – dynamický obsah A + B
- Navrhnout společné rozhraní nativních handlerů.
- Implementovat nativní Rust handlery.
- Implementovat CGI adaptér pro externí procesy.
- Definovat rozsah CGI kompatibility.
- Zajistit omezení oprávnění, timeoutů, paměti, počtu procesů a velikosti výstupu.
- Přidat bezpečnostní a integrační testy.

### Fáze 7 – pluginové rozhraní C
- Samostatně analyzovat požadavky na pluginy.
- Porovnat procesové pluginy a dynamické knihovny.
- Vyhodnotit ABI, verzování, kompatibilitu, izolaci a bezpečnost.
- Implementovat až po výslovném schválení návrhu.

### Fáze 8 – stabilizace a distribuce
- GNU a MUSL buildy pro x86_64 a ARM64.
- systemd hardening.
- Binární distribuce a `.deb` balíčky.
- Dokumentace administrace.
- Bezpečnostní a kompatibilitní testy.
- Stabilní release.


## 10. Závazné pořadí implementace dynamického obsahu

1. První verze: pouze statický obsah. Žádné CGI, nativní handlery ani pluginy.
2. Pozdější fáze A+B: nativní Rust handlery a externí CGI.
3. Poslední fáze C: pluginové rozhraní.

AI agent nesmí začít implementovat pozdější fázi před dokončením a výslovným schválením předchozí fáze. Nesmí do první verze zavádět abstrakce nebo závislosti určené výhradně pro budoucí pluginový systém, pokud nejsou nezbytné pro současné požadavky.

## 11. Pravidla pro AI agenty

Doporučený obsah budoucího `AGENTS.md`:
- Před změnou nejprve přečíst specifikaci a tento plán.
- Neměnit protokolovou sémantiku bez odkazu na specifikaci a testu.
- Nedělat velké refaktoringy mimo zadání.
- Každá nová závislost musí mít zdůvodnění, licenci a kontrolu údržby.
- Žádné `unsafe` bez předchozího zdůvodnění a lidského schválení.
- Žádné unwrap/expect na nedůvěryhodném síťovém vstupu.
- Každá oprava parseru musí přidat regresní test.
- Bezpečnostní hranice mezi Spartan a Gemini/Titan nesmí být oslabena.
- Agent nesmí měnit CI, workflow, oprávnění nebo publikační nastavení GitHubu bez výslovného souhlasu.
- Před dokončením úkolu spustit fmt, clippy a relevantní testy.
- Uvést seznam změněných souborů, příkazy a výsledky testů.
- Nikdy nevkládat tajemství do kódu, testovacích fixture ani logů.

## 12. Potvrzená projektová rozhodnutí

- Název: `gemispar-server`.
- Konfigurace: TOML.
- Virtuální hosting odložen do pozdější verze.
- Certifikáty: externí správa i automatická správa požadována; způsob integrace k rozhodnutí.
- Klientské TLS certifikáty požadovány.
- Datové kořeny Gemini/Titan a Spartan zcela oddělené.
- Distribuce: binárky i `.deb`.
- Architektury: x86_64 a ARM64.

## 13. Referenční specifikace

Před implementací ověřit aktuální primární specifikace:
- Gemini: https://geminiprotocol.net/docs/specification.gmi
- Titan: https://geminiprotocol.net/docs/titan.gmi
- Spartan: https://spartanprotocol.org/

Pokud se URL specifikací změní, aktualizovat odkazy a zaznamenat použitou verzi/datum revize. Testy musí vycházet z normativních požadavků specifikace, nikoliv pouze z chování jedné existující implementace.
