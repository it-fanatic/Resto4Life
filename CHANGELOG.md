# Resto4Life Changelog

All notable changes to **Resto4Life** are documented in this file.

---

## [v0.3.6-beta] - 2026-12-05

### 🇩🇪 Deutsch

#### 🎨 UI-Verbesserungen (Reiter „Tastenbelegung“)
* **Überlappungsfreies Layout & vergrößertes Konfigurationsfenster:**
  * Das Konfigurationsfenster wurde leicht vergrößert (`720 × 620`), damit alle Bereiche im Reiter **„Tastenbelegung“** sauber getrennt und gut lesbar sind.
  * Gleichmäßige Abstände (`42 px` Zeilenabstand mit jeweils `4 px` Luft oberhalb und unterhalb der Feld-Beschriftungen) für alle Maus-, Mausrad- und Tastatur-Eingabefelder.
  * Der Bereich **„Tipps & Hinweise“** (rechts unter Taste 6) sowie **„Smart Battle Rez & Wiederbelebung“** und **„ALT-Selbstzauber deaktivieren“** wurden neu positioniert und übersichtlich ausgerichtet, sodass sich keine Texte oder Eingabefelder mehr überlappen.

---

### 🇬🇧 English

#### 🎨 UI Improvements (Key Bindings Tab)
* **Clean, Overlap-Free Layout & Expanded Options Window:**
  * Slightly increased the options window height (`720 × 620`) so all sections in the **"Key Bindings"** tab have ample breathing room.
  * Applied uniform spacing (`42 px` row spacing with equal `4 px` padding above and below each field label) across all mouse, scroll wheel, and keybinding input boxes.
  * Repositioned the **"Tips & Notes"** block below Key 6 alongside **"Smart Battle Rez & Resurrection"** and **"Disable ALT Self-Cast"** to completely eliminate overlapping text and fields.

---

## [v0.3.5-beta] - 2026-11-11

### 🇩🇪 Deutsch

#### 🔧 Dringliche Fehlerbehebung: Mausrad & Tastenbelegung im Kampf (In-Combat Hover)
* **Behebt unerwünschtes Zoomen im Kampf:**
  * Bisher konnte WoW bei Mausrad-Aktionen oder Zifferntasten im Kampf (`InCombatLockdown`) die Hover-Bindings nicht per Lua (`SetOverrideBindingClick`) setzen, da diese Funktion während des Kampfes von Blizzard geschützt und blockiert wird. Das Mausrad fiel dadurch beim Bewegen über Unit-Frames im Kampf auf den Standard-Kamerazoom zurück.
  * **Native SecureHandlerEnterLeaveTemplate-Integration:** Alle Unit-Frames erben nun Blizzards sicheres `SecureHandlerEnterLeaveTemplate` mit `_onenter` und `_onleave` Snippets.
  * Die Zuweisung von `MOUSEWHEELUP`, `MOUSEWHEELDOWN` und Tasten 1–6 (inkl. STRG, SHIFT, ALT) läuft nun **vollständig geschützt im C++-Combat-Environment** (`self:SetBindingClick(true, ...)` / `self:ClearBindings()`).
  * Zudem wurde `frame:EnableMouseWheel(true)` direkt auf allen Unit-Frames aktiviert, wodurch das Mausrad im Kampf nun zuverlässig Zauber auf das anvisierte Gruppenmitglied wirkt, ohne die Kamera zu verstellen.

---

### 🇬🇧 English

#### 🔧 Urgent Fix: Mouse Wheel & Hover Keybindings In Combat
* **Fixed In-Combat Camera Zooming:**
  * Standard Lua `SetOverrideBindingClick` calls are blocked by Blizzard's combat security lockdown (`InCombatLockdown`), causing mouse wheel scrolls over party frames to fall back to the game's default camera zoom behavior during combat.
  * **Native SecureHandlerEnterLeaveTemplate Support:** All unit frames now inherit Blizzard's secure `SecureHandlerEnterLeaveTemplate` with restricted `_onenter` and `_onleave` snippets.
  * Hover key and mouse wheel bindings (`MOUSEWHEELUP`, `MOUSEWHEELDOWN`, Keys 1–6 and modifiers) are now bound and cleared natively within Blizzard's **restricted combat execution environment** (`self:SetBindingClick(true, ...)` / `self:ClearBindings()`).
  * Explicitly enabled `frame:EnableMouseWheel(true)` on unit frames, ensuring that scrolling over a party frame in combat immediately casts the configured spell instead of zooming the camera.

---

## [v0.3.4-beta] - 2026-11-11

### 🇩🇪 Deutsch

#### 🔧 Dringliche Fehlerbehebung: Zauberränge & Automatischer Höchster Rang
* **Automatische Erkennung des höchsten Rangs:**
  * Behebt das Problem in WoW Classic / WotLK / WoW Forever, bei dem Makros mit Ziel-Konditionen (`/cast [@party1] Zauber`) ohne Rangangabe standardmäßig auf **Rang 1** zurückfallen.
  * Das Addon scannt nun beim Login, Zonenwechsel sowie bei jedem Erlernen neuer Ränge (`SPELLS_CHANGED`) automatisch das Zauberbuch und hängt bei allen Zaubern ohne explizite Rangangabe automatisch den **höchsten erlernten Rang** an (z. B. `/cast [@party1] Nachwachsen(Rang 5)`). Bestehende Tastenbelegungen funktionieren sofort ohne manuelle Anpassung mit maximaler Heilkraft!
  * Auch Smart Battle Rez (`Wiedergeburt`, `Wiederbeleben`) nutzt nun automatisch den höchsten Rang.
* **Unterstützung für manuelle Ränge (Downranking):**
  * Spieler können nun gezielt mana-sparende Ränge eingeben oder auswählen, z. B. `Nachwachsen (Rang 3)` oder `Heilende Berührung (Rang 4)`.
  * Leerzeichen vor Klammern werden für die WoW-Makro-Engine automatisch normalisiert (`Nachwachsen(Rang 3)`), sodass Makros immer fehlerfrei auslösen.

#### ✨ Neue Funktion: Interaktives Zauberauswahl-Dropdown `[ ▼ ]` & Ingame-Hilfen
* **Dropdown-Button an jedem Belegungsfeld:**
  * Neben jedem Eingabefeld für Mausklicks, Mausrad, Zifferntasten 1 bis 6 und Wiederbelebung befindet sich nun ein kompakter `[ ▼ ]`-Button.
  * Ein Klick öffnet ein aufgeräumtes Menü mit allen relevanten **Heil-, Schild- und Support-Zaubern der eigenen Klasse**.
  * **Rang-Untermenüs:** Besitzt ein Zauber im Zauberbuch mehrere Ränge, öffnet sich ein Untermenü mit:
    * `★ [Höchster Rang]` (wählt den Zauber dynamisch auf Max-Rang)
    * Allen erlernten Rängen einzeln (z. B. `Rang 1`, `Rang 2`, `Rang 3`...) zum gezielten Downranking.
  * **Feld leeren:** Enthält am Ende eine praktische rote Option zum schnellen Löschen der Belegung.
* **Automatisches Bereinigen von Zauberbuch-Links:**
  * Wird ein Zauber per Shift-Klick aus dem Zauberbuch in das Textfeld eingefügt, werden WoW-Farb- und Hyperlink-Codes (`|Hspell:...`) automatisch herausgefiltert und der reine Zaubername gespeichert.
* **Sichtbare Ingame-Hinweise & Tooltips:**
  * Direkter Hinweiskasten im Reiter „Tastenbelegung“ sowie im Tooltip des `[ ▼ ]`-Buttons mit Erklärungen zum automatischen höchsten Rang und zum Downranking.

---

### 🇬🇧 English

#### 🔧 Urgent Fix: Spell Ranks & Automatic Highest Rank Resolution
* **Automatic Highest Rank Detection:**
  * Fixes the WoW Classic / WotLK / WoW Forever engine behavior where conditional macros (`/cast [@party1] Spell`) default to **Rank 1** when no rank is specified.
  * The addon now automatically scans the spellbook on login, zone changes, and spell learned events (`SPELLS_CHANGED`), dynamically appending the player's **highest known rank** (e.g. `/cast [@party1] Regrowth(Rank 5)`). Existing profiles immediately cast at max rank without needing re-configuration!
  * Smart Battle Rez (`Rebirth`, `Revive`) now also automatically casts at highest rank.
* **Downranking Support:**
  * Players can explicitly specify ranks to conserve mana (e.g., `Regrowth (Rank 3)`).
  * Automatically normalizes spaces before parentheses for WoW's macro parser (`Regrowth(Rank 3)`).

#### ✨ New Feature: Interactive Spell Picker Dropdown `[ ▼ ]` & In-Game Hints
* **Dropdown Button on Every Binding Field:**
  * Every spell input box (Mouse Clicks, Mouse Wheel, Keys 1–6, Smart Rez) now features a compact `[ ▼ ]` button.
  * Displays a curated list of all **healing, shielding, and support spells for the player's class**.
  * **Rank Submenus:** Spells with multiple learned ranks expand into a submenu containing:
    * `★ [Highest Rank]` (automatically casts max rank)
    * Each learned rank (`Rank 1`, `Rank 2`...) for precise downranking.
    * A quick `[Clear Field]` button to reset the binding.
* **Spellbook Link Sanitizer:**
  * Shift-clicking a spell from the spellbook into an input field automatically strips WoW hyperlink formatting (`|Hspell:...`) leaving only the clean spell name.
* **In-Game Tips & Tooltips:**
  * Added visible notes in the Key Bindings tab and hover tooltips explaining automatic max rank behavior and how to downrank.

---

## [v0.3.2-beta] - 2026-11-11

### 🇩🇪 Deutsch

#### ✨ Neue Funktionen
* **Zusätzlicher Modifikator `SHIFT +`:**
  * Im Konfigurationsmenü unter **„Tastenbelegung“** gibt es nun neben `[Standard]`, `[STRG +]` und `[ALT +]` auch den neuen Umschalter **`[SHIFT +]`**.
  * Vollständig unabhängig belegbar für alle Maustasten 1 bis 5 (Linksklick, Rechtsklick, Mitteltaste, Daumentasten 4 & 5), das Mausrad (Hoch & Runter) sowie die Schnelltasten 1 bis 6.
  * Voll integriert in die Click-Cast-Engine inklusive Hover-Overrides (`SHIFT-MOUSEWHEELUP`, `SHIFT-1`..`6`).
* **Blizzard-Frames ausblenden (Reiter „Frames“):**
  * Der frühere Reiter „Raid“ wurde in **„Frames“** umbenannt.
  * Neue Einstellung zum Ausblenden der Standard-Spieler- und Gruppenanzeigen von Blizzard (`CompactRaidFrameContainer`, `CompactPartyFrame`, `PartyFrame`, `PartyMemberFrame1..4`).
  * **Seitenmenü bleibt erhalten:** Das ausklappbare Blizzard-Schlachtzugsmenü (`CompactRaidFrameManager` auf der linken Bildschirmseite mit Bereitschaftscheck, Rollenabfrage, Ziel- und Weltmarkierungen) bleibt vollständig erhalten und nutzbar.
  * **Sofortige Wiederherstellung:** Beim Entfernen des Hakens werden die Blizzard-Frames sofort ohne `/reload` wieder live angezeigt.

#### 🔧 Fehlerbehebungen & Verbesserungen
* **Buff-Bar Reichweiten-Priorisierung:**
  * Das Klick-Makro der Buff-Bar wählt nun **garantiert nur Einheiten aus, die sich tatsächlich in Zauberreichweite befinden** (`inRangeMissing[1]`).
  * Einheiten an anderen Orten oder außerhalb der Reichweite (selbst mit höherer Rollenpriorität wie ein entfernter Tank) blockieren nicht mehr das Buffen naher Gruppenmitglieder.
  * Direkte Reichweitenprüfung pro Buff mit dem echten lokalisierten Zaubernamen (`IsSpellInRange(castSpell, unit)`).
  * Der Tooltip jedes Buff-Buttons zeigt nun bei allen fehlenden Spielern übersichtlich an, ob sie `(in Reichweite)` oder `(außer Reichweite)` sind, sowie das genaue nächste Klickziel.
* **Allgemeine Reichweitenprüfung (`Core/Init.lua`):**
  * Der Fallback nutzt nun die tatsächlichen Zaubernamen der Klassen, wodurch `IsSpellInRange` auf WotLK / WoW Forever nicht mehr fehlschlägt. Bei nicht bestätigter Reichweite meldet das System nun verlässlich `false`.

---

### 🇬🇧 English

#### ✨ New Features
* **Additional Modifier Key `SHIFT +`:**
  * Added a dedicated **`[SHIFT +]`** toggle button under the **"Key Bindings"** options tab alongside `[Standard]`, `[CTRL +]`, and `[ALT +]`.
  * Fully independently configurable for Mouse Buttons 1–5, Mouse Wheel Up/Down, and Hover Keys 1–6.
  * Fully registered in the secure click-cast engine with hover key overrides.
* **Hide Default Blizzard Player Frames (Tab "Frames"):**
  * Renamed the "Raid" options tab to **"Frames"**.
  * Added option to hide default Blizzard unit & party frames (`CompactRaidFrameContainer`, `CompactPartyFrame`, `PartyFrame`, `PartyMemberFrame1..4`).
  * **Sidebar Menu Preserved:** The slide-out manager bar (`CompactRaidFrameManager` with Ready Check, Role Check, and Ground/Target Markers) remains fully visible and usable.
  * **Instant Restoration:** Unchecking the option immediately restores Blizzard frames without requiring a `/reload`.

#### 🔧 Fixes & Improvements
* **Buff-Bar In-Range Targeting Priority:**
  * Buff-Bar click-to-cast macros now **strictly target units that are within spell range** (`inRangeMissing[1]`). Out-of-range players (e.g. at another location) will no longer block you from buffing nearby party members.
  * Direct range checking per buff spell using localized spell names (`IsSpellInRange(castSpell, unit)`).
  * Button tooltips now show whether each missing party member is `(in range)` or `(out of range)` as well as the active click target.
* **Core Range Check (`Core/Init.lua`):**
  * Fixed spellbook string resolution for WotLK / WoW Forever clients so friendly spell checks evaluate correctly and unconfirmed units return `false`.

---

## [v0.3.1-beta] - 2026-11-11

### 🇩🇪 Deutsch
* **Begleiter-Frames (Pets) für 5er-Gruppe und Solo-Modus:**
  * Der Begleiter-Container kann nun flexibel auch in 5-Spieler-Gruppen und beim Solo-Spiel aktiviert und angezeigt werden.
  * Einheitliche Skalierungs-, Drag- und Mover-Logik.

### 🇬🇧 English
* **Pet Frame Support in 5-Man Party & Solo:**
  * Pet frames can now be enabled and positioned during 5-man dungeon groups and solo play.

---

## [v0.3.0-beta] - 2026-10-13

### 🇩🇪 Deutsch
* **Native C++ `AuraContainer` für eigene HoTs & Schilde im Kampf:**
  * Nutzt Blizzards natives `CustomAuraContainerTemplate` zur fehlerfreien HoT- und Schild-Darstellung im Kampf unter WoW Forever (Interface 16001).
  * Entfernung der fehleranfälligen Fremd-HoT-Schätzung.
* **Native C++ Heal Prediction & Absorbs:**
  * Anbindung von `CreateUnitHealPredictionCalculator` an `StatusBar`-Widgets ohne Lua-Taint oder Secret-Value-Abstürze.
* **Freie Dispel-Mausbelegung:**
  * Starres "Smart-Dispel" entfernt; Reinigungs- und Bannzauber können nun völlig frei auf beliebige Tasten und Mausklicks gelegt werden.

### 🇬🇧 English
* **Native C++ `AuraContainer` & Heal Prediction:**
  * Secure in-combat HoT and absorb tracking using Blizzard's forbidden table C++ engine for WoW Forever (`Interface: 16001`).
  * Replaced rigid Smart-Dispel with standard, fully customizable key/mouse bindings.
