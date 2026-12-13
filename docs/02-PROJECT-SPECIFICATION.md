# gemispar-server – projektové zadání

Stav: schválený základní rozsah; detailní provozní volby zůstávají otevřené
Verze: 1.0

## 1. Účel projektu

Vytvořit samostatně provozovatelný, modulární a bezpečný server pro minimalistické internetové protokoly Gemini a Spartan. Server bude implementován v Rustu a primárně určen pro Linux, zejména Debian 13.

Projekt má poskytovat:
- Gemini server včetně rozšíření Titan.
- Spartan server.
- Sdílenou, protokolově nezávislou obsahovou infrastrukturu.
- Oddělené bezpečnostní a provozní domény Gemini/Titan a Spartan.
- Jednoduchou instalaci a provoz jako systemd služby.

Nejde o HTTP server ani o obecný webový framework.

## 2. Technologie a cílové prostředí

### Odsouhlasené nebo preferované volby

- Programovací jazyk: Rust.
- Vývoj: RustRover ve Windows s WSL2 Ubuntu.
- Produkce: Linux, přednostně Debian 13.
- Zdrojový kód: GitHub, vlastní repozitář.
- AI asistence: Codex jako hlavní agent; GitHub Copilot nepoužívat.
- Distribuce: nativní Linuxová binárka; prověřit statický MUSL build.
- TLS: preferovat Rustls a minimalizovat systémové závislosti.

### Název projektu

`gemispar-server` (potvrzeno).

## 3. Podporované protokoly

### 3.1 Gemini

Implementovat protokol Gemini podle jeho aktuální specifikace:
- TCP listener, standardně port 1965.
- TLS.
- Parsování a validace Gemini URI.
- Správné stavové kódy a hlavičky odpovědí.
- Odesílání textového i binárního obsahu.
- Gemtext a statické soubory.
- MIME typy.
- Virtuální hosting/SNI: plánován do pozdější verze; první verze může obsluhovat jednu doménu/konfiguraci.

### 3.2 Titan

Titan je rozšíření Gemini pro upload dat přes zabezpečené Gemini spojení, nikoliv samostatný listener.

Požadavky:
- Implementovat Titan podle aktuální specifikace.
- Upload povolovat pouze na explicitně nakonfigurovaných cílech.
- Konfigurovatelné limity velikosti a typů dat.
- Bezpečné mapování cílové cesty.
- Ochrana proti path traversal, symlink útokům a přepsání nepovolených souborů.
- Bezpečné a pokud možno atomické ukládání.
- Oddělená oprávnění pro upload a čtení.
- Titan standardně vypnutý, dokud není povolen pro konkrétní host/cestu.

### 3.3 Spartan

Implementovat Spartan jako samostatnou protokolovou vrstvu:
- TCP listener, standardně port 300.
- Parsování požadavků podle specifikace Spartan.
- Odpovědi a stavové kódy Spartan.
- Statický obsah.
- Podpora uploadu podle specifikace.
- Limity požadavků, dat a souběžných spojení.
- Spartan nesmí získat přístup k datům Gemini/Titan, pokud to administrátor výslovně a bezpečně nenakonfiguruje.

Spartan nepoužívá TLS. Jeho provoz proto nesmí být považován za důvěryhodný ani vhodný pro přenos tajemství.

## 4. Provozní a bezpečnostní architektura

### Základní rozhodnutí

- Jeden Git repozitář.
- Jedna Rust codebase/Cargo workspace.
- Společné knihovny pro protokolově nezávislé funkce.
- Jeden distribuční build může obsahovat oba serverové režimy.
- Dvě samostatné systemd služby a dva procesy:
  - Gemini + Titan.
  - Spartan.
- Oddělené Unix uživatelské účty a oprávnění.
- Oddělené datové adresáře a konfigurace.
- Selhání nebo kompromitace Spartan procesu nesmí automaticky znamenat přístup k datům či procesu Gemini/Titan.

### Sdílené funkce

- Konfigurace a validace konfigurace.
- Mapování hostů a cest.
- MIME typy.
- Statický obsah.
- Gemtext.
- Protokolově nezávislé content handlery.
- Logování.
- Limity a obecné bezpečnostní utility.

Sdílení kódu neznamená sdílení oprávnění. Přístup k souborům musí být vynucen operačním systémem, nikoliv pouze konvencí v aplikaci.

### Oddělené funkce

- Síťové listenery.
- TLS a certifikáty.
- Parsování požadavků.
- Generování protokolových odpovědí.
- Upload handlery.
- Procesní a souborová oprávnění.

## 5. Obsah a dynamické funkce

### První fáze – pouze statický obsah

První implementační fáze bude obsluhovat výhradně statický obsah: Gemtext, textové a binární soubory a odpovídající MIME typy. Gemini/Titan a Spartan budou mít zcela oddělené dokumentové kořeny.

V první fázi se **nebude implementovat CGI, nativní dynamické handlery ani pluginové rozhraní**. Tím se omezí počáteční složitost a bezpečnostní plocha.

### Pozdější fáze – A + B

Po dokončení a stabilizaci statického serveru se plánuje doplnit obě možnosti:

A. **Nativní handlery v Rustu** – aplikační logika zkompilovaná do serveru a implementovaná proti definovanému rozhraní handlerů.

B. **Externí CGI programy** – adaptér pro spouštění samostatných procesů podle dohodnutého CGI rozhraní.

Návrh má umožnit sdílení protokolově nezávislé aplikační logiky tam, kde to dává smysl. Gemini/Titan a Spartan však budou mít samostatné protokolové adaptéry a bezpečnostní hranice. CGI procesy musí mít omezená oprávnění, timeouty a limity prostředků.

### Poslední fáze – C

Až po zavedení a provozním ověření A + B se zváží **pluginové rozhraní** umožňující načítat externí moduly bez rekompilace serveru. Konkrétní mechanismus se vybere až po samostatné analýze ABI, izolace, verzování a bezpečnosti.

### Další funkce

- Klientské TLS certifikáty a autentizace: požadováno.
- Virtuální hosting: odložen do pozdější verze.
- Automatická správa certifikátů (ACME) i možnost externě spravovaných certifikátů: obojí požadováno.
- Konfigurovatelné přístupové politiky.

## 6. Provoz a distribuce

Cílový systém:
- Debian 13 na x86_64 a ARM64.
- systemd.
- Samostatné služby pro Gemini/Titan a Spartan.
- Konfigurace mimo adresář binárky.
- Datové adresáře s minimálními oprávněními.
- Logování do journald a/nebo souborů – rozhodnout.
- Distribuce samostatných release binárek a také `.deb` balíčků.
- Release buildy pro GNU a prověřený MUSL build, pro x86_64 i ARM64.

Předpokládané výchozí porty:
- Gemini/Titan: TCP 1965.
- Spartan: TCP 300.

Porty musí být konfigurovatelné.

## 7. Kvalitativní požadavky

- Bezpečné parsování nedůvěryhodného vstupu.
- Žádné paniky při běžných chybných požadavcích.
- Omezení velikosti požadavků, uploadů, počtu spojení a spotřeby prostředků.
- Korektní ukončování spojení.
- Bezpečné zacházení se souborovými cestami a symlinky.
- Srozumitelné logování bez úniku citlivých dat.
- Automatizované unit, integrační a bezpečnostní testy.
- Žádné nepotřebné runtime nebo systémové závislosti.
- Přehledná konfigurace a dokumentace.
- Kompatibilita s aktuálními specifikacemi protokolů.

## 8. Co není cílem

- Implementace HTTP/HTTPS.
- Provozování obecného webového frameworku.
- Závislost na Java runtime.
- Závislost na GitHub Copilotu.
- Automatické zpřístupnění uploadů nebo CGI bez explicitní konfigurace.
- Sdílení bezpečnostních oprávnění mezi Spartan a Gemini/Titan.

## 9. Potvrzená rozhodnutí a otevřené otázky

### Potvrzeno

| Oblast | Rozhodnutí |
|---|---|
| Název | `gemispar-server` |
| CGI/dynamický obsah | První fáze pouze statická; později A+B (nativní handlery + CGI); nakonec C (pluginy) |
| Virtuální hosting | Odložit do pozdější verze |
| Certifikáty | Externě spravované certifikáty i automatická správa (ACME) |
| Klientské certifikáty | Ano |
| Obsah Gemini/Spartan | Zcela oddělené datové kořeny a uploady |
| Distribuce | Samostatné binárky i `.deb` balíčky |
| Architektury | x86_64 a ARM64 |
| Konfigurace | TOML |

### Otevřené otázky

1. **CGI a nativní handlery:** Má být v první stabilní verzi nejprve nativní API a CGI až následně, nebo mají být obě varianty dostupné už v první verzi? Jakou přesnou úroveň CGI kompatibility požadujeme (např. CGI/1.1 a jaké proměnné prostředí/protokolové mapování)?
2. **Upload:** Má být upload dostupný pouze přes Titan/Spartan, nebo požadujeme také administrátorské rozhraní mimo protokoly?
3. **Logování:** Preferovat journald, samostatné log soubory, nebo podporovat obojí?
4. **ACME:** Má ACME klienta provozovat přímo server, nebo má server spolupracovat s externím nástrojem (např. certbot/acme.sh)? Zatím je požadována možnost obou cest, konkrétní odpovědnost není určena.
5. **ARM64 build:** Má být ARM64 vydáván pro GNU i MUSL, nebo stačí jedna varianta podle cílové distribuce?

### Další předpoklady pro první verzi

- Jedna doména/konfigurace na instanci; více virtuálních hostů až v pozdější verzi.
- Samostatné datové kořeny a uploady pro Gemini/Titan a Spartan.
- Klientská certifikátová autentizace bude součástí požadovaného rozsahu; detaily mapování certifikátu na oprávnění se dopracují v technickém návrhu.
- Konfigurace bude v TOML.

## 10. Kritérium dokončení první verze

První stabilní verze musí:
- korektně implementovat Gemini a Titan;
- implementovat Spartan;
- podporovat TOML konfiguraci, klientské TLS certifikáty a zvolený způsob správy serverových certifikátů;
- podporovat x86_64 a ARM64;
- poskytovat binární distribuci i `.deb` balíčky;
- provozovat protokolové služby v oddělených procesech;
- bezpečně obsluhovat statický obsah;
- mít automatizované testy protokolů a bezpečnostních hranic;
- být instalovatelná a provozovatelná na Debianu 13;
- mít dokumentovaný build, konfiguraci, instalaci, aktualizaci a obnovu.
