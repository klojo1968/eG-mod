# Patch-Zusammenfassung 


## 🇩🇪 Deutsch

### 1. Übersicht der Änderungen nach Ziel

#### A. Tripmine (`WP_TRIPMINE`)
* **Ziel:** Hinzufügen einer wandmontierten Laser-Tripmine für Engineers (inspiriert von NitMod / Dirty Double Jump).
* **Funktion:** Die Mine wird platziert, mit der Zange (Pliers) scharfgeschaltet und aktiviert nach einer einstellbaren Verzögerung (`g_tripmineArmTime`) einen Laserstrahl. Rauchgranaten blockieren den Strahl. Gegner sehen die Mine nur, wenn sie von einem Covert Ops gespottet wurde oder sie *Battle Sense Trap Awareness* besitzen (innerhalb von 256 Units).
* **Integration:** Eingebunden in HUD-Munitionsanzeige, Fadenkreuz-Erkennung, Shoutcast-Overlay, Teamlimit (`team_maxTripmines` / `w6`), Lua-Konstanten und Beschwerdefilter (`TKFL_TRIPMINES`).

#### B. Giftspritze (`WP_POISON_SYRINGE` & `EF_POISONED`)
* **Ziel:** Hinzufügen einer Giftspritze für anhaltenden Giftschaden (inspiriert von NitMod).
* **Funktion:** Nutzt Flag `EF_POISONED` (Bit 23). Mehrfache Injektionen stapeln den Schaden (`poisonStack`). Vergiftete Spieler tragen ein schwebendes Gift-Symbol über dem Kopf und können kein `/kill` ausführen.
* **Heilung:** Standardmäßig durch die Medic-Spritze. Mit `g_poison` Bit 2 heilen auch Health Packs und Health Cabinets. Bit 4 aktiviert langsames Gift (10 HP / 1,5 s statt 1 HP / 50 ms).
* **Testbefehl:** Neuer Cheat-Befehl `/poison [cure]` hinzugefügt.

#### C. Giftmine (`WP_POISON_MINE`) und Giftbombe (`WP_POISON_BOMB`)
* **Ziel:** Hinzufügen von NitMod-ähnlichen Giftwaffen für Engineer (`WP_POISON_MINE`) und Covert Ops (`WP_POISON_BOMB`).
* **Funktion:** Statt einer Explosion setzen beide eine halbtransparente grüne Gaswolke (`POISONGAS_COLOUR_*`) frei, die periodisch Schaden ohne Knockback (`DAMAGE_NO_KNOCKBACK`) verursacht.
* **Integration:** `WP_POISON_MINE` wird über die neuen Makros `IS_LANDMINE_WEAPON` und `IS_LANDMINE_MOD` weitgehend wie eine normale Landmine behandelt.

#### D. Wurfbombe (`WP_BOMB`)
* **Ziel:** Hinzufügen einer NitMod-ähnlichen werfbaren Bombe für Engineers (verfügbar ab Level 0).

#### E. Winchester M97 Schrotflinte (`WP_M97`)
* **Ziel:** Hinzufügen der Jaymod-ähnlichen Pump-Action-Schrotflinte.
* **Funktion:** Feuert 11 Schrotkugeln (`M97_COUNT`) mit eigener Streuung (`M97_SPREAD`) per Hitscan. Pro Schuss wird die Genauigkeit maximal als 1 Treffer gewertet.
* **Nachladen:** Wird Patrone für Patrone nachgeladen (`PM_BeginM97Reload` / `PM_M97Reload`) und kann durch Feuern unterbrochen werden. Beinhaltet eigene Animations-Events (`ANIM_ET_RELOAD_SG*`, `ANIM_ET_RELOADPRONE_SG*`), einen Pump-Sound (`EV_M97_PUMP`), Schrotflintenhülsen (`shotgun.md3`) sowie Unterstützung für `scaleFirstPerson`.

#### F. Double Jump
* **Ziel:** Hinzufügen eines konfigurierbaren Doppelsprungs.
* **Modi:** `1` (Jaymod-Stil, innerhalb von 850 ms), `2` (NitMod-Stil, unbegrenzt), `3` (ETPub-Stil, nur beim Aufsteigen).

#### G. NitMod-Kompatibilität (Minen, Friendly Fire & zerstörbare Waffen)
* **Ziel:** Feinere Steuerung von Minen und Friendly Fire ohne Aktivierung des globalen Friendly Fire.
* **`g_misc` Bit 16 (`G_MISC_COLOURED_MINES`):** Mit *Trap Awareness* erkannte gegnerische Minen erhalten einen roten (Axis) oder blauen (Allies) Shader statt Weiß.
* **`g_friendlyFire` Bits:** Nur Bit `1` aktiviert globales Friendly Fire. Neu: Bit `32` (Teamkameraden lösen keine Landminen aus), `64` (Minen verletzen Teamkameraden auch ohne FF), `128` (Teamkameraden lösen keine Tripmines aus), `256` (eigene Minen nicht auslösen) und `512` (Minen verletzen niemals Teamkameraden/Besitzer). Votes schalten nur noch Bit `1` um.
* **`n_preciseLandmineTrigger`:** Prüft exakte Bounding-Box-Überschneidung statt der Distanz.

#### H. Goomba Stomp (`MOD_GOOMBA`) *(neu)*
* **Ziel:** Schaden durch Landen auf dem Kopf eines anderen Spielers (NitMod-kompatibel).
* **Funktion:** `G_Goomba()` prüft nach `Pmove`, ob der Spieler aus der Luft auf einem anderen Spieler landet. Beinhaltet einen Cooldown von 500 ms (`GOOMBA_REPEAT_TIME`) sowie eine Unterscheidung zwischen Hop (`<= 300`) und Sturz.
* **Integration:** Eingebunden in `modTable`, `CG_GetObituaryIcon` (`pmImageFall`), Lua-Konstanten und Fallschaden-Unterdrückung (`goombaSoftLanding`). In `G_AddKillSkillPoints` verhindert eine Prüfung auf `SK_NUM_SKILLS` Array-Overflows.

#### I. Class Stealing (`g_classChange`) *(neu)*
* **Ziel:** Übernahme der Klasse eines gefallenen Teamkameraden per Activate-Taste (NitMod-kompatibel).
* **Funktion:** `Do_ClassStealing()` funktioniert bei verwundeten Teamkameraden (noch nicht im Limbo) sowie Leichen (`ET_CORPSE`). Pro Spawn/Revive nur einmal möglich (`classStolen`). `latchPlayerType` bleibt unverändert; die Chargebar wird zurückgesetzt.

#### J. Scoped Headshot Kill (`g_scopedHeadshotKill`) *(neu)*
* **Ziel:** Sofortiger Kill oder Limbo bei einem Kopfschuss mit einem Zielfernrohrgewehr (`MOD_K43_SCOPE`, `MOD_GARAND_SCOPE`, `MOD_FG42SCOPE`).
* **Funktion:** In `G_DamageExt` wird nach allen Schadensreduktionen (Helm, Distanz, Adrenalin) der Schaden auf `targ->health` (Modus `1`: sofortiger Kill, wiederbelebbar) oder `targ->health + 200` (Modus `2`: direkt ins Limbo) gesetzt.

#### K. Erweiterung Syringe Healing (`g_syringeHealing 2`) *(neu)*
* **Ziel:** Medic-Spritze für jeden verletzten lebenden Teamkameraden mit vollständiger Heilung/Wiederbelebung.
* **Funktion:** In Modus `2` erscheint `HINT_REVIVE` für jeden lebenden Teamkameraden unter voller Gesundheit, es wird immer auf 100% geheilt/wiederbelebt und die XP skalieren mit der geheilten Gesundheit.

#### L. Sonstige Änderungen
* **Klassen-Balance:** Medics (und Field Ops in `.bak`) erhalten sowohl MP40 als auch Thompson in `bg_classes.c`.
* **Übersetzung & UI:** `legacy_eg` in `i18nTranslateMod` (`i18n.c`) ergänzt; einige globale Defines (`NON_RELEASE_BUILD`, `OLD_CLIENT`) aus `ui_main.c` entfernt.
* **Waffenbänke:** `MAX_WEAPS_IN_BANK_MP` von 18 auf 19 erhöht. `W_PART_8` zu `barrelType_t` hinzugefügt.
* **Backup-Dateien:** `bg_classes.c.bak` und `g_missile.c.bak` wurden als neue Dateien im Patch erfasst.

---

### 2. Geänderte Dateien und Funktionen

*(Die vollständige Zuordnung der Funktionen entspricht exakt der Tabelle im niederländischen Abschnitt oben.)*

* **Client-Game (`src/cgame/`):** `cg_draw.c`, `cg_draw_hud.c`, `cg_edv.c`, `cg_effects.c`, `cg_ents.c`, `cg_event.c`, `cg_local.h`, `cg_main.c`, `cg_players.c`, `cg_servercmds.c`, `cg_shoutcastoverlay.c`, `cg_view.c`, `cg_weapon_io.c`, `cg_weapons.c`
* **Game / Shared (`src/game/`):** `bg_animation.c`, `bg_classes.c`, `bg_misc.c`, `bg_pmove.c`, `bg_public.h`, `g_active.c`, `g_client.c`, `g_cmds.c`, `g_cmds_ext.c`, `g_combat.c`, `g_cvars.c`, `g_cvars.h`, `g_items.c`, `g_local.h`, `g_lua.c`, `g_main.c`, `g_misc.c`, `g_missile.c`, `g_mover.c`, `g_script.c`, `g_stats.c`, `g_team.c`, `g_teammapdata.c`, `g_trigger.c`, `g_utils.c`, `g_vote.c`, `g_weapon.c`
* **Engine / TVGame / UI:** `src/qcommon/i18n.c`, `src/qcommon/net_ip.c`, `src/qcommon/q_shared.h`, `src/server/sv_net_chan.c`, `src/tvgame/tvg_lua.c`, `src/ui/ui_main.c`

---

### 3. Hinzugefügte und geänderte CVARs

| CVAR | Standard | Flags | Beschreibung |
| :--- | :--- | :--- | :--- |
| `g_tripmines` | `"1"` | `CVAR_SERVERINFO \| CVAR_LATCH` | `0` = aus, `1` = Engineers spawnen mit einer Tripmine. |
| `g_tripmineTimeout` | `"1"` | `0` | `1` = entfernt Tripmines eines Spielers bei Disconnect oder Teamwechsel. |
| `g_tripmineArmTime` | `"3000"` | `0` | Zeit (ms) zwischen Scharfschalten und Aktivierung des Lasers (min. 250). |
| `team_maxTripmines` | `"5"` | `0` | Maximale Anzahl scharfgeschalteter Tripmines pro Team. |
| `g_poisonmine` | `"1"` | `CVAR_ARCHIVE` | `0` = Engineers erhalten keine Giftmine (`WP_POISON_MINE`). |
| `g_poison` | `"2"` | `CVAR_SERVERINFO` | Bitflags (`0` = aus). `1`: Giftspritze an, Medic heilt. `2`: Health Packs/Cabinets heilen ebenfalls. `4`: langsames Gift (10 HP / 1,5 s). `8`: eigene Health Packs des Vergifters heilen nicht. `16`: Teamkameraden können vergiftet werden. |
| `g_poisonClasses` | `"0"` | `CVAR_SERVERINFO` | Bitflags für Klassen mit Giftspritze (`1` Soldier, `2` Medic, `4` Engineer, `8` Field Ops, `16` Covert Ops, `0` = alle). |
| `g_poisonLevel` | `"0"` | `CVAR_SERVERINFO` | Benötigtes *Light Weapons*-Level für die Giftspritze (`0` = alle). |
| `g_m97` | `"1"` | `CVAR_SERVERINFO` | `0` = aus, `1` = Winchester M97 Schrotflinte an. |
| `g_m97Classes` | `"6"` | `CVAR_SERVERINFO` | Bitflags für Klassen mit M97 (Standard `6` = Medic + Engineer). |
| `g_m97Level` | `"0"` | `CVAR_SERVERINFO` | Benötigtes *Light Weapons*-Level für die M97 (`0` = alle). |
| `g_weapons` | `"0"` | `CVAR_SERVERINFO` | NitMod-kompatible Bitflags (`32768` = Tripmines an). |
| `g_damageweapons` | `"32"` | `0` | NitMod-kompatible Bitflags (`32` = Tripmines können zerstört/angeschossen werden). |
| `n_preciseLandmineTrigger` | `"0"` | `0` | `1` = Landmine löst nur bei exakter Bounding-Box-Berührung aus. |
| `g_doubleJump` | `"0"` | `CVAR_SERVERINFO` | `0` = aus, `1` = Jaymod, `2` = NitMod, `3` = ETPub. |
| `g_doubleJumpHeight` | `"1.4"` | `CVAR_SERVERINFO` | Höhenmultiplikator für den Doppelsprung. |
| `g_misc` *(geändert)* | `"0"` | `CVAR_SERVERINFO` | Nun `CVAR_SERVERINFO`, damit cgame Bit `16` (farbige gegnerische Minen) lesen kann. |
| `g_goomba` *(neu)* | `"0"` | `0` | Schaden durch Landen auf einem Spieler (`0` = aus, NitMod-kompatibel). |
| `g_goombaFlags` *(neu)* | `"25"` | `0` | Bitflags: `1` nur Gegner, `2` kein Schaden durch Hops, `4` kein Hop-Schaden bei Teamkameraden, `8` kein Fallschaden für den Stomper, `16` Instagib. |
| `g_classChange` *(neu)* | `"0"` | `0` | `1` = Activate bei einem toten Teamkameraden drücken, um dessen Klasse zu übernehmen (NitMod-kompatibel). |
| `g_scopedHeadshotKill` *(neu)* | `"0"` | `CVAR_ARCHIVE` | Kopfschuss mit Zielfernrohrgewehr am Gegner: `1` = sofortiger Kill (wiederbelebbar), `2` = direkt ins Limbo. |
| `g_syringeHealing` *(erweitert)* | `"0"` | `CVAR_ARCHIVE` | Spritze an lebenden Teamkameraden: `1` = bei 25% HP oder weniger, `2` = jeder verletzte Teamkamerad auf 100% HP (belebt auch mit 100% wieder). |