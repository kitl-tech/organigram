# Organigram - Kitl s.r.o.

Organizační schéma firmy Kitl s.r.o. Načítá se živě z Microsoft Entra ID (uživatelé i organizační kontakty)
po přihlášení firemním účtem Microsoft 365. Žádná data nejsou uložená v tomto repozitáři.

Adresa: https://kitl-tech.github.io/organigram/

## Co se ve schématu zobrazí

- **Uživatelé**: aktivní členové tenanta s vyplněnou firmou `Kitl s.r.o.` (pole Společnost).
- **Kontakty** (centrum pro správu → Kontakty): ty, které mají vyplněnou funkci **a** nadřízeného.
- **Oddělení** (šedé pruhy) se berou z pole Oddělení u vedoucích přímo pod jednatelem.
- Lidé se stejnou funkcí pod stejným nadřízeným jsou sloučení do jedné bubliny.

Kdo ve schématu chybí, nemá v Entra ID vyplněnou firmu, funkci nebo nadřízeného.

## Jednorázové nastavení

### 1. Registrace aplikace v Entra ID (správce M365)

1. https://entra.microsoft.com → **Aplikace → Registrace aplikací → Nová registrace**.
2. Název `Organigram - Kitl s.r.o.`, typ účtů **Pouze jeden tenant**.
3. URI pro přesměrování: platforma **Jednostránková aplikace (SPA)**:
   - `https://kitl-tech.github.io/organigram/`
   - `https://kitl-tech.github.io/organigram/redirect.html` (přihlášení ve vyskakovacím okně, když je schéma vložené na SharePointu)
4. **Oprávnění rozhraní API → Microsoft Graph → Delegovaná oprávnění**: `User.Read.All`, `OrgContact.Read.All`.
   Pak **Udělit souhlas správce pro Kitl**.
5. ID aplikace (klienta) doplňte do `config.js`.

Aplikace nemá žádný tajný klíč ani certifikát.

### 2. GitHub Pages

Repozitář → **Settings → Pages** → Source **Deploy from a branch**, větev `main`, složka `/ (root)` → Save.

### 3. Vložení na SharePoint

1. Web SharePoint → **Nastavení → Informace o webu → Zobrazit všechna nastavení webu → Zabezpečení pole HTML**
   → přidat doménu `kitl-tech.github.io`.
2. Na stránku přidat webovou část **Vložit** (Embed) s kódem:
   `<iframe src="https://kitl-tech.github.io/organigram/" width="100%" height="1200" style="border:0"></iframe>`

Ve vložené stránce se přihlašuje přes vyskakovací okno – prohlížeč ho nesmí blokovat.
