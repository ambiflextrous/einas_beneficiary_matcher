# e-INAS Beneficiary Matcher

**[English](./README.md)** | [Português](./README.pt.md)

A browser bookmarklet that speeds up allocating beneficiaries to a payment post in Mozambique's **e-INAS / SISTAFE** system, by matching an Excel list of beneficiary IDs against e-INAS's on-screen list and ticking the right checkboxes automatically.

No installation, no admin rights, no browser extension — it's a single bookmark that runs a script inside the page.

> **Current version: v6.3**

---

## The problem

e-INAS lists beneficiaries for a district a handful at a time, with no way to search by name or ID and no way to sort. Allocating a post's worth of beneficiaries means paging through the list by hand, scanning each page for names that appear on a separate Excel sheet. For a district with dozens of pages, this takes a long time and is easy to get wrong.

## What this does

1. You copy the **ID** column from your Excel sheet for a given post.
2. You paste it into a small panel that floats over the e-INAS page.
3. You click **Iniciar Automático**.
4. It pages through e-INAS on its own, ticking the checkbox for every beneficiary that matches your list, and stops when it's done.

---

## Installation

1. Open [`einas_beneficiary_matcher.html`](./einas_beneficiary_matcher.html) in Firefox.
2. Make sure your bookmarks bar is visible (`Ctrl+Shift+B`).
3. Drag the blue **"Verificador de Beneficiários"** button onto your bookmarks bar.

That's it — nothing is installed on the machine, and no admin rights are required. If dragging doesn't work, right-click the bookmarks bar → *New Bookmark*, and paste in the raw code shown on the page.

## Usage

1. On the e-INAS beneficiary list page, filter to the correct district/bairro using e-INAS's own **Filtros de Pesquisa**, and click **Aplicar Filtros** as usual.
2. In Excel, select the `NUMERO IDENTIFICACAO` column for that post (one column — names are not needed, since matching is by ID only), and copy it (`Ctrl+C`).
3. Click the bookmark. A panel appears in the top-right corner of the page.
4. Paste (`Ctrl+V`) into the text box and click **Carrega Códigos AF**.
5. Choose a mode (see below).
6. Click **▶ Iniciar Automático**.

The panel shows a running log of every beneficiary found, and a status line tracking progress. Click **Limpar Código AF** before loading a new list for a different post.

### Modes

| Mode | Checkbox | Selects |
|---|---|---|
| Normal (default) | unchecked | Beneficiaries who **are** on the pasted list |
| Modo Inverso | checked | Beneficiaries who are **NOT** on the pasted list — useful for finding people at a post who need to be reallocated elsewhere |

Switching the checkbox only changes what the *next* automatic run will do — it does not scan or select anything by itself. **The only action that ever ticks a checkbox in e-INAS is clicking "Iniciar Automático."** Loading a list, clearing it, and switching modes are all inert.

---

## How it works

e-INAS is built on the [ZK Framework](https://www.zkoss.org/), a Java-based AJAX UI toolkit. The beneficiary table and its pagination controls are ZK `Listbox` and `Paging` widgets, which informed a few implementation details:

- **Matching** is an exact string comparison on the beneficiary ID (trimmed, uppercased), read from the first `<td>` of each row and compared against the pasted list. IDs are unique, so there's no ambiguity in what matches. Only IDs are pasted in — names were never part of the matching logic, so as of v6.3 the second column was dropped entirely. The log still shows each match's real name, read live from the e-INAS row itself.
- **Row scanning is scoped to a single table.** The page can contain multiple ZK list widgets sharing identical CSS classes (in testing, three were present, only one populated). The script locks onto the specific `<tbody>` that actually contains checkboxes, so it can't act on an unrelated list even if one happened to contain a matching ID.
- **Checkbox clicks** are dispatched via `.click()` on the ZK-rendered checkbox `<span>`, which triggers ZK's own client-side event handling and the resulting AJAX round-trip to the server — the same as a real user click.
- **Pagination** is automated by clicking the "next" button and waiting for the row content to genuinely change before scanning the next page, rather than a fixed delay.
- **Last-page detection** uses two layers: first, e-INAS's own page counter (`current page / total pages`, read from the paging widget) for an immediate, certain stop; if that's ever unavailable, it falls back to noticing that the row content stopped changing after a generous, adaptive wait.
- **Adaptive timeout**: the wait ceiling for a page to load starts at 20s and adjusts based on the median of recent successful loads (floor 15s, ceiling 45s), so one slow load doesn't get mistaken for "no more pages."
- **State** (the loaded list and match progress) is kept in `sessionStorage`, so it survives a page reload within the same browser tab.

## Safety properties

- Never un-ticks a checkbox, in either mode — it only ever adds selections.
- Never clicks anything without an explicit **Iniciar Automático** click.
- Built-in safety cap of 500 pages for automatic mode.
- Runs entirely client-side; nothing is sent to any server other than e-INAS itself.

## Known limitations

- Built against a specific ZK-based deployment of e-INAS; the CSS class names it relies on (`z-listitem`, `z-paging-next`, etc.) are specific to this system and version.
- `sessionStorage` is per-tab and cleared when the tab closes — it is not a permanent record.
- No automated test suite; changes have been verified manually against a captured snapshot of the real page.

## Version history

| Version | Change |
|---|---|
| v1 | Initial bookmarklet: paste list, dry-run preview, manual scan, live selection |
| v2 | Added automatic pagination (`Iniciar Automático`) |
| v3 | Scoped row-matching to a single table (safety fix) |
| v4 | Adaptive page-load timeout, replacing a fixed 8s wait |
| v5 | Added e-INAS page-counter check for certain, fast last-page detection |
| v6 | Removed dry-run and the missing-beneficiaries viewer; added Modo Inverso |
| v6.1 | Removed manual scan button; auto-scan on load/mode-switch |
| v6.2 | Reverted v6.1's auto-scan — configuration is now fully inert; only "Iniciar Automático" triggers selection. Renamed to Modo Inverso. |
| v6.3 | Pasted list is now ID-only (one column) — names were never used for matching, so the second column was dropped. |

## Disclaimer

This is an unofficial tool built for personal workflow use with Mozambique's e-INAS/SISTAFE system. It is not affiliated with INAS or the Ministério do Trabalho, Género, e Acção Social. Always verify results before relying on them for payment allocation.
