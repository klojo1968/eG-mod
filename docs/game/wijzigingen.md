# Patch Samenvatting 

---

## 🇳🇱 Nederlands

### 1. Overzicht van wijzigingen per doel

#### A. Tripmine (`WP_TRIPMINE`)
* **Doel:** Toevoegen van een laser-tripmine voor Engineers die op muren geplaatst kan worden (geïnspireerd door NitMod / Dirty Double Jump).
* **Werking:** De mijn wordt geplaatst, gewapend met een tang (pliers) en activeert na een instelbare tijd (`g_tripmineArmTime`) een laserstraal. De straal wordt onderbroken door rookgranaten en is voor vijanden alleen zichtbaar als hij gespot is door een Covert Ops of met *Battle Sense Trap Awareness* binnen 256 units.
* **Integratie:** Toegevoegd aan HUD-munitietelling, crosshair-herkenning, shoutcast-overlay, teamlimieten (`team_maxTripmines` / `w6`), Lua-constanten en klachtenfilter (`TKFL_TRIPMINES`).

#### B. Gifspuit (`WP_POISON_SYRINGE` & `EF_POISONED`)
* **Doel:** Toevoegen van een gifspuit waarmee spelers langdurig vergiftigd kunnen worden (geïnspireerd door NitMod).
* **Werking:** Gebruikt flag `EF_POISONED` (bit 23). Meerdere injecties stapelen de schade (`poisonStack`). Spelers met gif krijgen een zwevend gif-icoon boven hun hoofd en kunnen geen `/kill` gebruiken.
* **Genezing:** Standaard door een Medic-spuit. Met `g_poison` bit 2 genezen health packs en health cabinets ook. Bit 4 schakelt langzame schade in (10 HP / 1,5 s i.p.v. 1 HP / 50 ms).
* **Testcommando:** Nieuw cheat-commando `/poison [cure]` toegevoegd.

#### C. Gifmijn (`WP_POISON_MINE`) en Gifbom (`WP_POISON_BOMB`)
* **Doel:** Toevoegen van NitMod-stijl gifwapens voor Engineer (`WP_POISON_MINE`) en Covert Ops (`WP_POISON_BOMB`).
* **Werking:** In plaats van te exploderen verspreiden beide een half-transparante groene gaswolk (`POISONGAS_COLOUR_*`). De gaswolk deelt periodiek schade uit zonder knockback (`DAMAGE_NO_KNOCKBACK`).
* **Integratie:** `WP_POISON_MINE` wordt via de nieuwe macro's `IS_LANDMINE_WEAPON` en `IS_LANDMINE_MOD` grotendeels behandeld als een normale landmijn (wapenen, ontwapenen, tellen, opruimen).

#### D. Werpbom (`WP_BOMB`)
* **Doel:** Toevoegen van een NitMod-stijl werpbare bom voor Engineers (beschikbaar vanaf level 0).

#### E. Winchester M97 Shotgun (`WP_M97`)
* **Doel:** Toevoegen van de Jaymod-stijl pump-action shotgun.
* **Werking:** Vuurt 11 hagelkorrels (`M97_COUNT`) met eigen spreiding (`M97_SPREAD`) via hitscan. Per schot telt de nauwkeurigheid maximaal als 1 treffer.
* **Herladen:** Wordt patroon voor patroon herladen (`PM_BeginM97Reload` / `PM_M97Reload`), met onderbreking mogelijk door te schieten. Bevat eigen animatie-events (`ANIM_ET_RELOAD_SG*`, `ANIM_ET_RELOADPRONE_SG*`), een pompgeluid (`EV_M97_PUMP`), shotgun-hulzen (`shotgun.md3`) en ondersteuning voor `scaleFirstPerson` in wapenconfiguraties.

#### F. Double Jump
* **Doel:** Toevoegen van instelbare dubbelsprong-ondersteuning.
* **Modi:** `1` (Jaymod-stijl, binnen 850 ms), `2` (NitMod-stijl, onbeperkt), `3` (ETPub-stijl, alleen tijdens stijgen).

#### G. NitMod-compatibiliteit (Mijnen, Friendly Fire & Schietbare wapens)
* **Doel:** Betere controle over mijnen en friendly fire zonder globale friendly fire aan te zetten.
* **`g_misc` bit 16 (`G_MISC_COLOURED_MINES`):** Vijandelijke mijnen die met *trap awareness* gezien worden, krijgen een rode (Axis) of blauwe (Allies) shader in plaats van wit.
* **`g_friendlyFire` bits:** Alleen bit `1` schakelt globale friendly fire in. Bits `32` (teamgenoten activeren geen landmijnen), `64` (mijnen schaden teamgenoten ook zonder FF), `128` (teamgenoten activeren geen tripmines), `256` (eigen mijnen niet activeren) en `512` (mijnen schaden nooit teamgenoten/eigenaar) toegevoegd. Votes schakelen voortaan alleen bit `1` om.
* **`n_preciseLandmineTrigger`:** Controleert op exacte bounding-box-overlap in plaats van afstand.

#### H. Goomba Stomp (`MOD_GOOMBA`) *(nieuw)*
* **Doel:** Schade toebrengen door op het hoofd van een andere speler te landen (NitMod-compatibel).
* **Werking:** `G_Goomba()` controleert na `Pmove` of de speler uit de lucht komt en op een andere speler landt. Bevat een cooldown van 500 ms (`GOOMBA_REPEAT_TIME`) en onderscheid tussen een gewone sprong/hop (`<= 300`) en een val.
* **Integratie:** Toegevoegd aan `modTable`, `CG_GetObituaryIcon` (gebruikt `pmImageFall`), Lua-constanten en valschade-onderdrukking (`goombaSoftLanding`). In `G_AddKillSkillPoints` is een controle toegevoegd zodat kills zonder skill (`SK_NUM_SKILLS`) geen XP-array-overflow veroorzaken.

#### I. Class Stealing (`g_classChange`) *(nieuw)*
* **Doel:** De klasse van een overleden teamgenoot overnemen door op de activate-toets te drukken (NitMod-compatibel).
* **Werking:** `Do_ClassStealing()` werkt op zowel gewonde teamgenoten (nog niet in limbo) als lijken (`ET_CORPSE`). Elke speler/lijk kan maar één keer per spawn/revive beroofd worden (`classStolen`). `latchPlayerType` blijft ongewijzigd, zodat je bij de volgende spawn weer je eigen gekozen klasse hebt. De chargebar wordt gereset.

#### J. Scoped Headshot Kill (`g_scopedHeadshotKill`) *(nieuw)*
* **Doel:** Directe kill of limbo bij een headshot met een scoped rifle (`MOD_K43_SCOPE`, `MOD_GARAND_SCOPE`, `MOD_FG42SCOPE`).
* **Werking:** In `G_DamageExt` wordt na alle schadereducties (helm, afstand, adrenaline) de schade op `targ->health` (modus `1`: directe kill, revivebaar) of `targ->health + 200` (modus `2`: direct naar limbo) gezet.

#### K. Uitbreiding Syringe Healing (`g_syringeHealing 2`) *(nieuw)*
* **Doel:** Medic-spuit laten werken op elke gewonde levende teamgenoot met volledige genezing/revive.
* **Werking:** In modus `2` toont de cursorhint `HINT_REVIVE` voor elke levende teamgenoot onder max health, wordt er altijd tot 100% genezen/gerevived (ongeacht Medic-level) en schaalt de verdiende XP mee met de herstelde health om XP-farming te voorkomen.

#### L. Overige aanpassingen
* **Klassenbalans:** Medics (en Field Ops in `.bak`) krijgen zowel MP40 als Thompson toegewezen in `bg_classes.c`.
* **Vertaling & UI:** `legacy_eg` toegevoegd aan `i18nTranslateMod` in `i18n.c`; enkele globale defines (`NON_RELEASE_BUILD`, `OLD_CLIENT`) verwijderd uit `ui_main.c`.
* **Wapenbanken:** `MAX_WEAPS_IN_BANK_MP` verhoogd van 18 naar 19. `W_PART_8` toegevoegd aan `barrelType_t`.
* **Backupbestanden:** `bg_classes.c.bak` en `g_missile.c.bak` zijn als nieuwe bestanden in de patch opgenomen.

---

### 2. Gewijzigde bestanden en functies

| Bestand | Gewijzigde / toegevoegde functies & elementen |
| :--- | :--- |
| `src/cgame/cg_draw.c` | `CG_ScanForCrosshairEntity`, `CG_DrawCrosshairNames` (ondersteuning nieuwe wapens/mijnen) |
| `src/cgame/cg_draw_hud.c` | `CG_PlayerAmmoValue` (`IS_LANDMINE_WEAPON`, `WP_TRIPMINE` teamlimiet) |
| `src/cgame/cg_edv.c` | `CG_EDV_WeaponCam` (`WP_POISON_BOMB` toegevoegd) |
| `src/cgame/cg_effects.c` | `CG_SpawnSmokeSprite` (groene gifgas-sprites) |
| `src/cgame/cg_ents.c` | `CG_SpottedMineShader` (nieuw), `CG_Tripmine` (nieuw), `CG_Missile` |
| `src/cgame/cg_event.c` | `CG_EntityEvent` (`EV_M97_PUMP`), `CG_GetObituaryIcon` (`MOD_GOOMBA`) |
| `src/cgame/cg_local.h` | `barrelType_t`, `weaponInfo_t`, `cg_t`, `cgs_t`, `MAX_WEAPS_IN_BANK_MP` |
| `src/cgame/cg_main.c` | `CG_RegisterGraphics` (`shotgunBrassModel`, `poisonedShader`) |
| `src/cgame/cg_players.c` | `CG_PlayerSprites` (`EF_POISONED` icoon) |
| `src/cgame/cg_servercmds.c` | `CG_ParseServerinfo`, `CG_TeamRestrictionsChanged` |
| `src/cgame/cg_shoutcastoverlay.c` | `CG_ShoutcastPlayerAmmoValue` |
| `src/cgame/cg_view.c` | `CG_DemoRewindFixEffects` |
| `src/cgame/cg_weapon_io.c` | `CG_ParseWeaponConfig`, `CG_RW_ParseClient` (`scaleFirstPerson`) |
| `src/cgame/cg_weapons.c` | `weapBanksMultiPlayer`, `CG_MachineGunEjectBrass`, `CG_PyroSmokeTrail`, `CG_GrenadeTrail`, `CG_DefaultAnimFrameForWeapon`, `CG_AddPlayerWeapon`, `CG_AddViewWeapon`, `CG_WeaponBank_f`, `CG_OutOfAmmoChange` |
| `src/game/bg_animation.c` | `animEventTypesStr` (`RELOAD_SG_*`, `RELOADPRONE_SG_*`) |
| `src/game/bg_classes.c` | `bg_playerClasses` (nieuwe wapens voor Engineer, Covert Ops, Medic) |
| `src/game/bg_misc.c` | `weaponTable`, `modTable` (o.a. `MOD_GOOMBA`), `bg_itemlist`, `eventnames`, `aWeaponInfo` |
| `src/game/bg_pmove.c` | `PM_CheckDoubleJump` (nieuw), `PM_CheckProne`, `PM_AirMove`, `PM_GroundTrace`, `PM_BeginWeaponReload`, `PM_ReloadClip`, `PM_BeginM97Reload` (nieuw), `PM_M97Reload` (nieuw), `PM_FinishWeaponReload`, `PM_CheckForReload`, `PM_Weapon` |
| `src/game/bg_public.h` | Flags (`PMF_DOUBLEJUMPING`, `EF_POISONED`, `G_MISC_COLOURED_MINES`), enums (`WP_*`, `MOD_*` incl. `MOD_GOOMBA`, `EV_*`, `WS_*`, `ITEM_*`, `ANIM_ET_*`), macro's (`IS_LANDMINE_*`), M97/Tripmine defines |
| `src/game/g_active.c` | `G_M97Allowed`, `G_PoisonSyringeAllowed`, `G_PoisonPlayer`, `G_CurePoison`, `G_PoisonCuredBy`, `G_PoisonThink`, `G_Goomba` (allen nieuw), `G_FallDamage`, `ClientThink_real` |
| `src/game/g_client.c` | `CopyToBodyQue` (`classStolen`), `AddWeaponToPlayer`, `SetWolfSpawnWeapons`, `ClientSpawn` (`classStolen` reset), `ClientDisconnect` |
| `src/game/g_cmds.c` | `Cmd_Poison_f` (nieuw), `Cmd_Kill_f`, `SetTeam`, `Do_ClassStealing` (nieuw), `Cmd_Activate2_f` |
| `src/game/g_cmds_ext.c` | `aCommandInfo` (`poison`), `cQualifyingShots` |
| `src/game/g_combat.c` | `G_CheckComplaint`, `player_die`, `G_DamageExt` (o.a. `g_scopedHeadshotKill`), `G_RadiusDamage`, `etpro_RadiusDamage` |
| `src/game/g_cvars.c` / `.h` | Nieuwe CVARs en `G_UpdateCvars` (`w6`) |
| `src/game/g_items.c` | `Pickup_Health` (gif genezen) |
| `src/game/g_local.h` | Flags (`TKFL_*`, `FF_*`, `WPF_*`, `DMGW_*`, `POISON_*`, `GOOMBA_*`), velden in `gentity_s` en `gclient_s`, functiedeclaraties |
| `src/game/g_lua.c` | `registerWeaponConstants`, `registerModConstants` (incl. `MOD_GOOMBA`) |
| `src/game/g_main.c` | `G_SnapshotCallbackExt`, `G_CheckForCursorHints` (`g_syringeHealing == 2`), `G_InitGame`, `G_RunEntity`, `G_RunFrame` |
| `src/game/g_misc.c` | `G_TempTraceRealHitBox` |
| `src/game/g_missile.c` | `G_ExplodeMissile`, `G_RunMissile`, `G_BurnTarget`, `G_CountTeamLandmines`, `G_SweepForLandmines`, `G_ExplodeMines`, `LandMineTrigger`, `G_PoisonMineGasThink` (nieuw), `sEntWillTriggerMine`, `G_LandmineThink`, `G_CountTeamTripmines`, `G_RemoveTripmines`, `G_TripmineBeamInSmoke`, `G_TripmineThink`, `G_TripmineExpire`, `G_TripmineDie`, `G_TripminePrime` |
| `src/game/g_mover.c` | `G_MoverPush`, `func_constructible_explode` |
| `src/game/g_script.c` | `SP_script_multiplayer` (tripmine-teller in `gameManager`) |
| `src/game/g_stats.c` | `G_UpgradeSkill` (vrijgeven van Poison Syringe en M97), `G_AddKillSkillPoints` (`skillType < SK_NUM_SKILLS` check) |
| `src/game/g_team.c` | `G_shuffleTeamsXP`, `G_shuffleTeamsSR` |
| `src/game/g_teammapdata.c` | `G_CheckSpottedLandMines`, `G_UpdateTeamMapData` |
| `src/game/g_trigger.c` | `heal_touch` (gif genezen bij health cabinet) |
| `src/game/g_utils.c` | `G_SetEntState`, `G_GetTeamFromEntity` |
| `src/game/g_vote.c` | `G_FriendlyFire_v` (behoudt mijn-bits bij vote) |
| `src/game/g_weapon.c` | `ReviveEntity` (`g_syringeHealing == 2`), `G_TrySyringeHeal` (modus `2` & XP-schaling), `Weapon_PoisonSyringe` (nieuw), `Weapon_Syringe`, `HandleEntsThatBlockConstructible`, `G_RecoverLandmine`, `G_ArmLandmine`, `G_DisarmLandmine`, `G_TripmineRefundCharge`, `weapon_tripmine_fire`, `G_ArmTripmine`, `G_DisarmTripmine` (nieuw), `Weapon_Engineer`, `weapon_checkAirStrike`, `weapon_poisonBombExplode` (nieuw), `Weapon_M97` (nieuw), `weapon_grenadelauncher_fire`, `weapFireTable` |
| `src/qcommon/i18n.c` | `I18N_RefreshLanguage` (`legacy_eg`) |
| `src/qcommon/net_ip.c` | `NET_SetMulticast6` (uitlijning waarschuwing) |
| `src/qcommon/q_shared.h` | Witregel in `entityState_s` |
| `src/server/sv_net_chan.c` | `SV_Netchan_Transmit` (uitlijning waarschuwing) |
| `src/tvgame/tvg_lua.c` | `TVG_RegisterWeaponConstants`, `TVG_RegisterModConstants` (incl. `MOD_GOOMBA`) |
| `src/ui/ui_main.c` | `UI_LoadMenus` (defines verwijderd) |

---

### 3. Toegevoegde en gewijzigde CVARs

| CVAR | Standaard | Flags | Beschrijving |
| :--- | :--- | :--- | :--- |
| `g_tripmines` | `"1"` | `CVAR_SERVERINFO \| CVAR_LATCH` | `0` = uit, `1` = Engineers spawnen met een tripmine. |
| `g_tripmineTimeout` | `"1"` | `0` | `1` = verwijder tripmines van een speler bij disconnect of teamwissel. |
| `g_tripmineArmTime` | `"3000"` | `0` | Tijd (ms) tussen het wapenen van een tripmine en het activeren van de laser (min. 250). |
| `team_maxTripmines` | `"5"` | `0` | Maximaal aantal gewapende tripmines per team. |
| `g_poisonmine` | `"1"` | `CVAR_ARCHIVE` | `0` = Engineers krijgen geen gifmijn (`WP_POISON_MINE`). |
| `g_poison` | `"2"` | `CVAR_SERVERINFO` | Bitflags (`0` = uit). `1`: gifspuit aan, Medic geneest. `2`: health packs/cabinets genezen ook. `4`: langzaam gif (10 HP / 1,5 s). `8`: eigen health packs van vergiftiger genezen niet. `16`: teamgenoten kunnen vergiftigd worden. |
| `g_poisonClasses` | `"0"` | `CVAR_SERVERINFO` | Bitflags voor klassen met gifspuit (`1` Soldier, `2` Medic, `4` Engineer, `8` Field Ops, `16` Covert Ops, `0` = alle). |
| `g_poisonLevel` | `"0"` | `CVAR_SERVERINFO` | Benodigd *Light Weapons*-level voor de gifspuit (`0` = iedereen). |
| `g_m97` | `"1"` | `CVAR_SERVERINFO` | `0` = uit, `1` = Winchester M97 shotgun aan. |
| `g_m97Classes` | `"6"` | `CVAR_SERVERINFO` | Bitflags voor klassen met M97 (standaard `6` = Medic + Engineer). |
| `g_m97Level` | `"0"` | `CVAR_SERVERINFO` | Benodigd *Light Weapons*-level voor de M97 (`0` = iedereen). |
| `g_weapons` | `"0"` | `CVAR_SERVERINFO` | NitMod-compatibele bitflags (`32768` = tripmines aan). |
| `g_damageweapons` | `"32"` | `0` | NitMod-compatibele bitflags (`32` = tripmines kunnen kapotgeschoten worden). |
| `n_preciseLandmineTrigger` | `"0"` | `0` | `1` = landmijn gaat pas af bij exact contact tussen bounding boxes. |
| `g_doubleJump` | `"0"` | `CVAR_SERVERINFO` | `0` = uit, `1` = Jaymod, `2` = NitMod, `3` = ETPub. |
| `g_doubleJumpHeight` | `"1.4"` | `CVAR_SERVERINFO` | Hoogtevermenigvuldiger voor de dubbelsprong. |
| `g_misc` *(gewijzigd)* | `"0"` | `CVAR_SERVERINFO` | Nu `CVAR_SERVERINFO` zodat cgame bit `16` (gekleurde vijandelijke mijnen) kan lezen. |
| `g_goomba` *(nieuw)* | `"0"` | `0` | Schade door op een speler te landen (`0` = uit, NitMod-compatibel). |
| `g_goombaFlags` *(nieuw)* | `"25"` | `0` | Bitflags: `1` alleen vijanden, `2` geen schade door hops, `4` geen hop-schade op teamgenoten, `8` geen valschade voor de stomper, `16` instagib. |
| `g_classChange` *(nieuw)* | `"0"` | `0` | `1` = druk op activate bij een dode teamgenoot om zijn klasse over te nemen (NitMod-compatibel). |
| `g_scopedHeadshotKill` *(nieuw)* | `"0"` | `CVAR_ARCHIVE` | Scoped rifle headshot op vijand: `1` = directe kill (revivebaar), `2` = direct naar limbo. |
| `g_syringeHealing` *(uitgebreid)* | `"0"` | `CVAR_ARCHIVE` | Spuit op levende teamgenoten: `1` = bij 25% HP of minder, `2` = elke gewonde teamgenoot naar 100% HP (revivet ook op 100%). |
