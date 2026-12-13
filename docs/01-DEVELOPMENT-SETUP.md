# gemispar-server – příprava vývojového prostředí

Stav: pracovní checklist  
Cílové prostředí: Windows 11 + WSL2 Ubuntu + RustRover  
Cílová produkce: Debian 13, Linux x86_64 a ARM64  
Jazyk: Rust

## 1. Windows a WSL2

- [ ] Ověřit, že je WSL2 nainstalováno a funkční.
- [ ] Ověřit distribuci Ubuntu a její verzi:
  ```bash
  cat /etc/os-release
  uname -a
  ```
- [ ] Aktualizovat Ubuntu:
  ```bash
  sudo apt update
  sudo apt full-upgrade
  ```
- [ ] Nainstalovat základní nástroje:
  ```bash
  sudo apt install -y build-essential pkg-config git curl ca-certificates
  ```
- [ ] Udržovat zdrojový kód v linuxovém filesystemu WSL, například `~/projects/gemispar-server`, nikoliv pod `/mnt/c`.

## 2. Rust toolchain

Doporučená instalace přes rustup:

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

Poté načíst prostředí:

```bash
source "$HOME/.cargo/env"
```

Ověření:

```bash
rustc --version
cargo --version
rustup show
```

Nainstalovat užitečné komponenty:

```bash
rustup component add rustfmt clippy
```

Doporučení:
- Používat stabilní Rust toolchain.
- Verzi toolchainu projektu později připnout souborem `rust-toolchain.toml`.
- Závislosti spravovat výhradně přes Cargo.
- Neinstalovat knihovny globálně, pokud to není nezbytné.

## 3. RustRover

- [ ] Nainstalovat aktuální RustRover ve Windows.
- [ ] Otevřít projekt z WSL filesystemu.
- [ ] V nastavení projektu vybrat WSL Ubuntu jako prostředí/toolchain, pokud jej IDE nenastaví automaticky.
- [ ] Ověřit detekci `rustc`, Cargo a rust-analyzer.
- [ ] Ověřit spouštění Cargo check, testů a debuggeru.
- [ ] Nastavit terminál projektu na WSL Ubuntu.
- [ ] Ověřit, že Git v IDE používá WSL Git a správnou konfiguraci.

Projektový adresář:

```bash
mkdir -p ~/projects/gemispar-server
cd ~/projects/gemispar-server
```

## 4. Git a GitHub – bez GitHub Copilotu

GitHub slouží jako hosting repozitáře; Git a SSH fungují nezávisle na GitHub Copilotu.

- [ ] Použít vlastní GitHub účet a vlastní repozitář.
- [ ] Vygenerovat samostatný SSH klíč, pokud již není k dispozici:
  ```bash
  ssh-keygen -t ed25519 -C "gemispar-development"
  ```
- [ ] Přidat veřejný klíč do vlastního GitHub účtu.
- [ ] Ověřit SSH přístup:
  ```bash
  ssh -T git@github.com
  ```
- [ ] Nastavit Git identitu:
  ```bash
  git config --global user.name "..."
  git config --global user.email "..."
  ```
- [ ] Zkontrolovat, že RustRover nepoužívá pracovní GitHub účet pro Copilot.
- [ ] GitHub Copilot plugin v RustRoveru neinstalovat, případně jej pro projekt deaktivovat.
- [ ] Necommitovat tokeny, privátní klíče, certifikáty ani lokální konfigurační soubory s tajnými údaji.

## 5. AI agent v RustRover

Doporučená výchozí konfigurace:
- RustRover jako IDE.
- JetBrains AI Assistant jako rozhraní/hostitel agenta.
- Codex jako primární implementační agent.
- Autentizace Codexem přes vlastní podporovaný účet nebo vlastní OpenAI API klíč podle aktuálně dostupné integrace a oprávnění.
- GitHub Copilot nepoužívat.

Postup:
- [ ] Nainstalovat/aktualizovat JetBrains AI Assistant.
- [ ] V AI Chat ověřit dostupné agenty.
- [ ] Zvolit Codex (integrovanou podporu nebo ACP variantu podle aktuální verze RustRoveru).
- [ ] Přihlásit Codex vlastním účtem; nepoužívat zapůjčenou pracovní Copilot licenci.
- [ ] Ověřit, že agent vidí pouze zamýšlený projektový kontext.
- [ ] Před agentními změnami vytvořit Git commit nebo checkpoint.
- [ ] Vyžadovat diff a vysvětlení změn před jejich přijetím.
- [ ] Nedávat agentovi produkční tajemství, privátní klíče ani přístupové tokeny.

Poznámka: Konkrétní možnosti autentizace a dostupnost Codexu závisejí na verzi JetBrains pluginů a účtu poskytovatele. Před zahájením práce ověřit aktuální obrazovku agentů a oficiální dokumentaci.

## 6. Linuxové buildy

Nejdříve ověřit nativní build v Ubuntu/WSL:

```bash
cargo new gemispar-server
cd gemispar-server
cargo build
cargo test
```

Pro produkční build:

```bash
cargo build --release
```

Zvážit dvě distribuční varianty:

1. GNU target: `x86_64-unknown-linux-gnu`
2. MUSL target: `x86_64-unknown-linux-musl`

Příprava MUSL targetu:

```bash
rustup target add x86_64-unknown-linux-musl
sudo apt install -y musl-tools
```

Build:

```bash
cargo build --release --target x86_64-unknown-linux-musl
```

Upozornění:
- MUSL build je vhodný pro přenositelnost, ale je nutné ověřit všechny nativní závislosti a TLS knihovnu.
- Preferovat Rustls před OpenSSL, pokud to zvolená architektura a požadavky dovolí.
- Ověřit výslednou binárku:
  ```bash
  file target/x86_64-unknown-linux-musl/release/gemispar-server
  ldd target/x86_64-unknown-linux-musl/release/gemispar-server
  ```
- Otestovat ji na skutečném Debianu 13, ideálně v kontejneru/VM nebo na testovacím VPS. WSL build sám o sobě nenahrazuje integrační test na cílovém systému.

## 7. Doporučené nástroje a kontroly

- [ ] `cargo fmt --check`
- [ ] `cargo clippy --all-targets --all-features -- -D warnings`
- [ ] `cargo test`
- [ ] `cargo audit` – kontrola známých zranitelností závislostí (po instalaci nástroje)
- [ ] `cargo deny` – případná kontrola licencí a závislostí
- [ ] Integrační testy protokolů a TLS.
- [ ] Testy na Debianu 13.
- [ ] Automatické CI workflow na GitHub Actions bez Copilotu.

## 8. Akceptační kritéria prostředí

- [ ] RustRover otevře projekt uložený ve WSL.
- [ ] Cargo build, test, fmt a clippy fungují z IDE i terminálu.
- [ ] Git push/pull funguje přes vlastní GitHub účet.
- [ ] Codex je dostupný přes vlastní autorizaci.
- [ ] GitHub Copilot není pro projekt používán.
- [ ] Lze sestavit Linuxovou release binárku.
- [ ] Lze ověřit kompatibilitu výsledku na Debianu 13.
