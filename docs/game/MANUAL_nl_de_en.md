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

#### H. Goomba Stomp (`MOD_GOOMBA`)
* **Doel:** Schade toebrengen door op het hoofd van een andere speler te landen (NitMod-compatibel).
* **Werking:** `G_Goomba()` controleert na `Pmove` of de speler uit de lucht komt en op een andere speler landt. Bevat een cooldown van 500 ms (`GOOMBA_REPEAT_TIME`) en onderscheid tussen een gewone sprong/hop (`<= 300`) en een val.
* **Geluid (`goomba-sound.patch`):**
  * Nieuwe macro `GOOMBA_SOUND` (`"sound/hitsounds/goomba.wav"`) gedefinieerd in `g_local.h`.
  * Wordt vroeg geregistreerd via `G_SoundIndex(GOOMBA_SOUND)` in `G_InitGame` zodat clients het geluid al tijdens het laden van de map binnenhalen.
  * In `G_Goomba()` wordt de health van het slachtoffer vóór `G_Damage` opgeslagen; het geluid wordt alleen afgespeeld (`G_Sound`) als de stomp daadwerkelijk schade heeft gedaan (`victim->health < health`).
* **Integratie:** Toegevoegd aan `modTable`, `CG_GetObituaryIcon` (gebruikt `pmImageFall`), Lua-constanten en valschade-onderdrukking (`goombaSoftLanding`). In `G_AddKillSkillPoints` is een controle toegevoegd zodat kills zonder skill (`SK_NUM_SKILLS`) geen XP-array-overflow veroorzaken.

#### I. Class Stealing (`g_classChange`)
* **Doel:** De klasse van een overleden teamgenoot overnemen door de activate-toets vast te houden (NitMod-compatibel).
* **Werking:** De aparte helperfunctie `G_CanStealClass()` controleert of de klasse overgenomen kan worden van zowel gewonde teamgenoten (nog niet in limbo) als lijken (`ET_CORPSE`). Elke speler/lijk kan maar één keer per spawn/revive beroofd worden (`classStolen`). `latchPlayerType` blijft ongewijzigd, zodat je bij de volgende spawn weer je eigen gekozen klasse hebt. De chargebar wordt gereset.
* **Voortgangsbalk & feedback (`classchange-progress.patch`):**
  * Werkt nu net als uniform stealing: de activate-toets moet worden vastgehouden en vult `classProgress` in stappen van `5` per `50 ms` tot `250`.
  * `G_CheckForCursorHints` toont de `HINT_UNIFORM` cursorhint met de voortgangsbalk (`classProgress`, begrensd op `255`). Een Medic met een spuit in de hand behoudt de revive-hint.
  * Bij voltooiing wordt `EV_DISGUISE_SOUND` afgespeeld, wordt `lastTaskAchievedTime` bijgewerkt en wordt het lijk als *stripped* gemarkeerd (`BODY_TEAM += 4`, `EF_HEADSHOT` om de helm te verwijderen, `s.time2 = 1`). Als de klasse al tijdens het gewond-zijn is afgenomen, past `CopyToBodyQue` deze status direct toe op het lijk.
  * Bij `ClientSpawn` en `CopyToBodyQue` worden `classProgress` en `classProgressTime` gereset naar `0`.

#### J. Scoped Headshot Kill (`g_scopedHeadshotKill`)
* **Doel:** Directe kill of limbo bij een headshot met een scoped rifle (`MOD_K43_SCOPE`, `MOD_GARAND_SCOPE`, `MOD_FG42SCOPE`).
* **Werking:** In `G_DamageExt` wordt na alle schadereducties (helm, afstand, adrenaline) de schade op `targ->health` (modus `1`: directe kill, revivebaar) of `targ->health + 200` (modus `2`: direct naar limbo) gezet.

#### K. Uitbreiding Syringe Healing (`g_syringeHealing 2`)
* **Doel:** Medic-spuit laten werken op elke gewonde levende teamgenoot met volledige genezing/revive.
* **Werking:** In modus `2` toont de cursorhint `HINT_REVIVE` voor elke levende teamgenoot onder max health, wordt er altijd tot 100% genezen/gerevived (ongeacht Medic-level) en schaalt de verdiende XP mee met de herstelde health om XP-farming te voorkomen.

#### L. Play Dead (`/playdead` & `g_playDead`)
* **Doel:** Spelers in staat stellen zich dood te houden op de grond en weer op te staan met hetzelfde commando.
* **Werking:**
  * Gebruikt de vrijgekomen flag `PMF_PLAYDEAD` (`8192`) in `bg_public.h`.
  * Het commando `/playdead` (`Cmd_PlayDead_f`) schakelt de status aan/uit. Kan niet gebruikt worden in de lucht, in diep water, op een ladder, prone, in een tank, met een zwaar/mounted/scoped wapen, met een actieve granaat, tijdens pauze/freeze of bij opstaan.
  * Terwijl `PMF_PLAYDEAD` actief is: wordt `EF_DEAD` gezet (`BG_PlayerStateToEntityState`), wordt de bounding box en viewheight verlaagd naar lijkhoogte (`PM_CheckDuck`), wordt alle invoer en camera-draaiing genegeerd (`PmoveSingle`, `PM_UpdateViewAngles`), wordt het first-person wapen verborgen (`CG_AddViewWeapon`) en koelen wapens alleen af (`PM_CoolWeapons`).
  * Bij opstaan (`G_PlayDeadStop`) wordt `EF_DEAD` eerst verwijderd, wordt `ANIM_ET_REVIVE` afgespeeld en is de speler `2100 ms` (`PLAYDEAD_GETUP_TIME`) vergrendeld, net als na een echte revive. Als de speler onder water raakt of `g_playDead` wordt uitgezet, staat hij automatisch op. Bij echt overlijden wordt `PMF_PLAYDEAD` gewist.

#### M. Werpmessen (`g_throwingKnives`, `g_throwKnifeEffects`, `MOD_THROWKNIFE`, `WS_THROWKNIFE`) 
* **Doel:** Toevoegen van werpbare messen met alternatief vuur (`+attack2` / `WBUTTON_ATTACK2`) terwijl je een mes (`WP_KNIFE` of `WP_KNIFE_KABAR`) vasthoudt.
* **Werking & physics:**
  * **Richten en loslaten:** `G_ThrowKnife()` houdt het mes klaar zolang `+attack2` wordt ingedrukt (`throwKnifeHoldTime`, `THROWKNIFE_HOLDTIME = 500 ms`) zonder te steken. Pas bij loslaten start `G_ThrowKnifeRelease()` een wind-up van `250 ms` (`THROWKNIFE_WINDUP`) en stuurt `"tknife 1"` naar de client voor de first-person animatie (`CG_ThrowKnifeOffset`, totale duur `550 ms`).
  * **Annuleren:** Wapen wisselen, sterven, pauzeren of een camera gebruiken annuleert de worp, stuurt `"tknife 0"` en laat je het mes houden.
  * Het mes wordt gespawnd met snelheid `1800` (`THROWKNIFE_SPEED`) en tuimelrotatie. Cooldown van `1000 ms` (`THROWKNIFE_DELAY`), vliegtijd `3000 ms` (`THROWKNIFE_LIFETIME`), max `64` messen in de wereld (`THROWKNIFE_MAXWORLD`).
  * Een vliegend mes (`KNIFE_FLYING`) blijft bij muren steken (`KNIFE_RESTING`, `30000 ms` op te pakken). Na een treffer valt het onschadelijk (`KNIFE_FALLING`) op de grond. Bij opruimen/bewegen van de deur/ondergrond valt het mes naar beneden.
  * **HUD-teller:** `ClientEndFrame` schrijft `throwingKnives + 1` in `ps.ammoclip[THROWKNIFE_HUD_SLOT]` (`WP_NONE`), zodat `CG_DrawAmmoCount` het resterende aantal werpmessen onder het mes-icoon toont.
  * **Schade & effecten (`g_throwKnifeEffects`):** Standaard `35` schade (`THROWKNIFE_DAMAGE`). De bitmask-CVAR `g_throwKnifeEffects` vervangt de drie losse CVARs: bit `1` (`THROWKNIFE_POISON`) vergiftigt bij een echte treffer (`MOD_THROWKNIFE_POISON`, te genezen met de Medic-spuit), bit `2` (`THROWKNIFE_INSTANTKILL`) doodt direct (heeft voorrang op bit `4`), en bit `4` (`THROWKNIFE_HALFHP`) neemt de helft van de maximale health weg.
  * **Bevoorrading & statistieken:** Volle spawn vult de voorraad bij (`g_throwingKnives`), revive niet. Ammo packs vullen ontbrekende werpmessen ook aan (`G_NeedsThrowingKnives` in `AddMagicAmmo` / `Touch_Item`). Toegevoegd als `WS_THROWKNIFE` (bit 31, laatste vrije bit in de 32-bits stats mask); `dwWeaponMask` gebruikt nu `1u << i`. Gif-ticks tellen niet mee als extra treffers of schoten.

#### N. Dynamiet-klikgeluid 
* **Doel:** Audiofeedback geven terwijl een speler dynamiet vasthoudt om te gooien/leggen.
* **Werking:** Omdat dynamiet in de hand geen lopende lont heeft (`grenadeTimeLeft` blijft `0`), speelt `CG_AddSoundWeapon()` nu elke `1000 ms` het geluid `cgs.media.grenadePulseSound[3]` af via `trap_S_StartLocalSound` zolang `WP_DYNAMITE` wordt vastgehouden (`weaponstate == WEAPON_FIRING` en `weaponDelay > 0`). De timestamp wordt bijgehouden in `cg.dynamiteClickTime` en gereset naar `0` zodra het dynamiet niet meer vastgehouden wordt.

#### O. Dynamiet-aftelteller op de HUD 
* **Doel:** Een overzichtelijke aftelteller tonen op de HUD voor alle gewapende objective-dynamieten op de kaart.
* **Werking:**
  * Nieuwe gedeelde constant `DYNAMITE_FUSE_TIME` (`30000 ms`) in `bg_public.h`, gebruikt door zowel `G_ArmDynamite` als de client-teller.
  * In `G_DynamitePlantedAnnoucement` wordt `traceEnt->s.effect3Time = pm->s.effect3Time + 1` gezet om de objective-index door te geven aan clients (`0` = niet bij een objective).
  * Nieuwe HUD-component `dynamitecounter` (`HUD_COMPONENTS_NUM` verhoogd van `63` naar `64`) met de functies `CG_DrawDynamiteCounter`, `CG_DynamiteCounterCollect`, `CG_DynamiteCounterSort` en `CG_DynamiteCounterAvoid`.
  * Verzamelt tot `8` (`DYNAMITE_COUNTER_MAX_ROWS`) gewapende dynamieten uit de huidige snapshot, sorteert ze op resterende tijd (meest urgente eerst) en kleurt de tijd rood bij `<= 10` seconden.
  * Verschuift automatisch onder `spectatortext` of `votetext` als deze zouden overlappen. Bevat voorbeelddata voor de HUD-editor (`cg.generatingNoiseHud`).

#### P. Overige aanpassingen
* **Klassenbalans:** Medics (en Field Ops in `.bak`) krijgen zowel MP40 als Thompson toegewezen in `bg_classes.c`.
* **Vertaling & UI:** `legacy_eg` toegevoegd aan `i18nTranslateMod` in `i18n.c`; enkele globale defines (`NON_RELEASE_BUILD`, `OLD_CLIENT`) verwijderd uit `ui_main.c`.
* **Wapenbanken:** `MAX_WEAPS_IN_BANK_MP` verhoogd van 18 naar 19. `W_PART_8` toegevoegd aan `barrelType_t`.
* **Backupbestanden:** `bg_classes.c.bak` en `g_missile.c.bak` zijn als nieuwe bestanden in de patch opgenomen.

### 2. Gewijzigde bestanden en functies

| Bestand | Gewijzigde / toegevoegde functies & elementen |
| ----- | ----- |
| `src/cgame/cg_draw.c` | `CG_ScanForCrosshairEntity`, `CG_DrawCrosshairNames` (ondersteuning nieuwe wapens/mijnen) |
| `src/cgame/cg_draw_hud.c` | `hudComponentFields`, `CG_setDefaultHudValues`, `CG_PlayerAmmoValue` (`IS_LANDMINE_WEAPON`, `WP_TRIPMINE` teamlimiet), `CG_DrawAmmoCount` (`THROWKNIFE_HUD_SLOT`), `CG_DynamiteCounterSort`, `CG_DynamiteCounterCollect`, `CG_DynamiteCounterAvoid`, `CG_DrawDynamiteCounter` (nieuw) |
| `src/cgame/cg_edv.c` | `CG_EDV_WeaponCam` (`WP_POISON_BOMB` toegevoegd) |
| `src/cgame/cg_effects.c` | `CG_SpawnSmokeSprite` (groene gifgas-sprites) |
| `src/cgame/cg_ents.c` | `CG_SpottedMineShader` (nieuw), `CG_Tripmine` (nieuw), `CG_Missile` |
| `src/cgame/cg_event.c` | `CG_EntityEvent` (`EV_M97_PUMP`), `CG_GetObituaryIcon` (`MOD_GOOMBA`) |
| `src/cgame/cg_local.h` | `barrelType_t`, `weaponInfo_t`, `cg_t` (`throwKnifeTime`, `dynamiteClickTime`), `cgs_t`, `MAX_WEAPS_IN_BANK_MP`, `HUD_COMPONENTS_NUM` (`64`), `hudStucture_t` (`dynamitecounter`), `CG_DrawDynamiteCounter` |
| `src/cgame/cg_main.c` | `CG_RegisterGraphics` (`shotgunBrassModel`, `poisonedShader`) |
| `src/cgame/cg_players.c` | `CG_PlayerSprites` (`EF_POISONED` icoon) |
| `src/cgame/cg_servercmds.c` | `CG_ParseServerinfo`, `CG_TeamRestrictionsChanged`, `CG_parseWeaponStatsGS_cmd` & `CG_parseWeaponStats_cmd` (`1u << i`), `CG_ServerCommand` (`tknife 1`/`0`) |
| `src/cgame/cg_shoutcastoverlay.c` | `CG_ShoutcastPlayerAmmoValue` |
| `src/cgame/cg_view.c` | `CG_DemoRewindFixEffects` |
| `src/cgame/cg_weapon_io.c` | `CG_ParseWeaponConfig`, `CG_RW_ParseClient` (`scaleFirstPerson`) |
| `src/cgame/cg_weapons.c` | `weapBanksMultiPlayer`, `CG_MachineGunEjectBrass`, `CG_PyroSmokeTrail`, `CG_GrenadeTrail`, `CG_DefaultAnimFrameForWeapon`, `CG_AddPlayerWeapon`, `CG_ThrowKnifeOffset` (nieuw), `CG_AddViewWeapon` (verbergt wapen bij `PMF_PLAYDEAD`), `CG_AddSoundWeapon` (dynamiet-klikgeluid), `CG_WeaponBank_f`, `CG_OutOfAmmoChange` |
| `src/game/bg_animation.c` | `animEventTypesStr` (`RELOAD_SG_*`, `RELOADPRONE_SG_*`) |
| `src/game/bg_classes.c` | `bg_playerClasses` (nieuwe wapens voor Engineer, Covert Ops, Medic) |
| `src/game/bg_misc.c` | `weaponTable`, `modTable` (o.a. `MOD_GOOMBA`, `MOD_THROWKNIFE`, `MOD_THROWKNIFE_POISON`), `bg_itemlist`, `eventnames`, `aWeaponInfo` (`WS_THROWKNIFE`), `BG_PlayerStateToEntityState` (`PMF_PLAYDEAD`) |
| `src/game/bg_pmove.c` | `PM_CheckDoubleJump` (nieuw), `PM_CheckProne`, `PM_CheckDuck` (`PMF_PLAYDEAD`), `PM_AirMove`, `PM_GroundTrace`, `PM_BeginWeaponReload`, `PM_ReloadClip`, `PM_BeginM97Reload` (nieuw), `PM_M97Reload` (nieuw), `PM_FinishWeaponReload`, `PM_CheckForReload`, `PM_UpdateViewAngles` (`PMF_PLAYDEAD`), `PmoveSingle` (`PMF_PLAYDEAD`), `PM_Weapon` |
| `src/game/bg_public.h` | Flags (`PMF_DOUBLEJUMPING`, `PMF_PLAYDEAD`, `EF_POISONED`, `G_MISC_COLOURED_MINES`), enums (`WP_*`, `MOD_*` incl. `MOD_GOOMBA`, `MOD_THROWKNIFE*`, `EV_*`, `WS_*` incl. `WS_THROWKNIFE`, `ITEM_*`, `ANIM_ET_*`), macro's (`IS_LANDMINE_*`, `IS_POISON_MOD`, `THROWKNIFE_HUD_SLOT`, `DYNAMITE_FUSE_TIME`), M97/Tripmine defines |
| `src/game/g_active.c` | `SpectatorThink` (`PMF_PLAYDEAD`), `G_M97Allowed`, `G_PoisonSyringeAllowed`, `G_PoisonPlayer` (`poisonMod`), `G_CurePoison`, `G_PoisonCuredBy`, `G_PoisonThink` (`poisonMod`), `G_Goomba` (incl. `G_Sound` bij schade), `G_FallDamage`, `ClientThink_real` (`G_ThrowKnife`, `G_ThrowKnifeRelease`), `ClientEndFrame` (`THROWKNIFE_HUD_SLOT`) |
| `src/game/g_client.c` | `CopyToBodyQue` (`classStolen`, `classProgress`/`classProgressTime` reset, stripped lijkstatus), `AddWeaponToPlayer`, `SetWolfSpawnWeapons`, `ClientSpawn` (`classStolen`, `classProgress`/`classProgressTime`, `throwingKnives`, `throwKnifeHoldTime`), `ClientDisconnect` |
| `src/game/g_cmds.c` | `Cmd_Poison_f` (nieuw), `G_PlayDeadStop` (nieuw), `Cmd_PlayDead_f` (nieuw), `Cmd_Kill_f`, `SetTeam`, `G_CanStealClass` (nieuw), `Do_ClassStealing`, `Cmd_Activate2_f` |
| `src/game/g_cmds_ext.c` | `aCommandInfo` (`poison`, `playdead`), `cQualifyingShots` (`WS_THROWKNIFE`) |
| `src/game/g_combat.c` | `G_CheckComplaint`, `player_die` (wist `PMF_PLAYDEAD`), `G_DamageExt` (`g_scopedHeadshotKill`, `g_throwKnifeEffects`, `IS_POISON_MOD`), `G_RadiusDamage`, `etpro_RadiusDamage` |
| `src/game/g_cvars.c` / `.h` | Nieuwe CVARs en `G_UpdateCvars` (`w6`) |
| `src/game/g_items.c` | `AddMagicAmmo` (`G_NeedsThrowingKnives`), `Pickup_Health` (gif genezen), `Touch_Item` (werpmessen aanvullen via ammo packs) |
| `src/game/g_local.h` | Flags (`TKFL_*`, `FF_*`, `WPF_*`, `DMGW_*`, `POISON_*`, `GOOMBA_*`, `THROWKNIFE_*`), `GOOMBA_SOUND` macro, velden in `gentity_s` en `gclient_s` (`poisonMod`, `throwingKnives`, `throwKnife*`), declaraties (`G_CanStealClass`, `Cmd_PlayDead_f`, `G_PlayDeadStop`, `G_ThrowKnife*`, `G_NeedsThrowingKnives`) |
| `src/game/g_lua.c` | `registerWeaponConstants`, `registerModConstants` (incl. `MOD_GOOMBA`, `MOD_THROWKNIFE`, `MOD_THROWKNIFE_POISON`) |
| `src/game/g_main.c` | `G_SnapshotCallbackExt`, `G_CheckForCursorHints`, `G_InitGame` (`G_SoundIndex(GOOMBA_SOUND)`), `G_RunEntity`, `G_RunFrame` |
| `src/game/g_match.c` | `G_addStats` (uitzondering `MOD_THROWKNIFE_POISON`), `G_createStats` (`1u << i`) |
| `src/game/g_misc.c` | `G_TempTraceRealHitBox` |
| `src/game/g_missile.c` | `G_ExplodeMissile`, `G_RunMissile`, `G_BurnTarget`, `G_CountTeamLandmines`, `G_SweepForLandmines`, `G_ExplodeMines`, `LandMineTrigger`, `G_PoisonMineGasThink` (nieuw), `sEntWillTriggerMine`, `G_LandmineThink`, `G_CountTeamTripmines`, `G_RemoveTripmines`, `G_TripmineBeamInSmoke`, `G_TripmineThink`, `G_TripmineExpire`, `G_TripmineDie`, `G_TripminePrime` |
| `src/game/g_mover.c` | `G_MoverPush`, `func_constructible_explode` |
| `src/game/g_script.c` | `SP_script_multiplayer` (tripmine-teller in `gameManager`) |
| `src/game/g_stats.c` | `G_UpgradeSkill`, `G_AddKillSkillPoints` (`skillType < SK_NUM_SKILLS` check) |
| `src/game/g_team.c` | `G_shuffleTeamsXP`, `G_shuffleTeamsSR` |
| `src/game/g_teammapdata.c` | `G_CheckSpottedLandMines`, `G_UpdateTeamMapData` |
| `src/game/g_trigger.c` | `heal_touch` (gif genezen bij health cabinet) |
| `src/game/g_utils.c` | `G_SetEntState`, `G_GetTeamFromEntity` |
| `src/game/g_vote.c` | `G_FriendlyFire_v` (behoudt mijn-bits bij vote) |
| `src/game/g_weapon.c` | `G_ThrowKnifeFall`, `G_ThrowKnifeRest`, `G_ThrowKnifePickup`, `G_ThrowKnifeThink`, `G_NeedsThrowingKnives`, `G_CanThrowKnife`, `G_ThrowKnife`, `G_ThrowKnifeRelease` (nieuw), `ReviveEntity`, `G_TrySyringeHeal`, `Weapon_PoisonSyringe` (nieuw), `Weapon_Syringe` (`THROWKNIFE_POISON`), `HandleEntsThatBlockConstructible`, `G_RecoverLandmine`, `G_ArmLandmine`, `G_DisarmLandmine`, `G_TripmineRefundCharge`, `weapon_tripmine_fire`, `G_ArmTripmine`, `G_DisarmTripmine` (nieuw), `Weapon_Engineer`, `weapon_checkAirStrike`, `weapon_poisonBombExplode` (nieuw), `Weapon_M97` (nieuw), `weapon_grenadelauncher_fire`, `weapFireTable`, `G_DynamitePlantedAnnoucement` (`effect3Time`), `G_ArmDynamite` (`DYNAMITE_FUSE_TIME`) |
| `src/qcommon/i18n.c` | `I18N_RefreshLanguage` (`legacy_eg`) |
| `src/qcommon/net_ip.c` | `NET_SetMulticast6` (uitlijning waarschuwing) |
| `src/qcommon/q_shared.h` | Witregel in `entityState_s` |
| `src/server/sv_net_chan.c` | `SV_Netchan_Transmit` (uitlijning waarschuwing) |
| `src/tvgame/tvg_lua.c` | `TVG_RegisterWeaponConstants`, `TVG_RegisterModConstants` |
| `src/ui/ui_main.c` | `UI_LoadMenus` (defines verwijderd) |

### 3. Toegevoegde en gewijzigde CVARs

| CVAR | Standaard | Flags | Beschrijving |
| ----- | ----- | ----- | ----- |
| `g_tripmines` | `"1"` | `CVAR_SERVERINFO \| CVAR_LATCH` | |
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
| `g_goomba` | `"0"` | `0` | Schade door op een speler te landen (`0` = uit, NitMod-compatibel). |
| `g_goombaFlags` | `"25"` | `0` | Bitflags: `1` alleen vijanden, `2` geen schade door hops, `4` geen hop-schade op teamgenoten, `8` geen valschade voor de stomper, `16` instagib. |
| `g_playDead` | `"0"` | `CVAR_SERVERINFO` | `1` = `/playdead` aan (nogmaals typen om op te staan). |
| `g_throwingKnives` *(bijgewerkt)* | `"0"` | `CVAR_SERVERINFO` | Aantal werpmessen per leven (`0` = uit). Houd `+attack2` vast met een mes om te richten, laat los om te gooien. |
| `g_throwKnifeEffects` *(nieuw)* | `"0"` | `CVAR_SERVERINFO` | Bitmask voor werpms-effecten (vervangt de 3 losse CVARs): `1` gif (`MOD_THROWKNIFE_POISON`), `2` directe kill (heeft voorrang op `4`), `4` helft van max health. |
| `g_classChange` | `"0"` | `0` | `1` = houd activate vast bij een dode teamgenoot om zijn klasse over te nemen (NitMod-compatibel). |
| `g_scopedHeadshotKill` | `"0"` | `CVAR_ARCHIVE` | Scoped rifle headshot op vijand: `1` = directe kill (revivebaar), `2` = direct naar limbo. |
| `g_syringeHealing` *(uitgebreid)* | `"0"` | `CVAR_ARCHIVE` | Spuit op levende teamgenoten: `1` = bij 25% HP of minder, `2` = elke gewonde teamgenoot naar 100% HP (revivet ook op 100%). |

---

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

#### H. Goomba Stomp (`MOD_GOOMBA`)
* **Ziel:** Schaden durch Landen auf dem Kopf eines anderen Spielers (NitMod-kompatibel).
* **Funktion:** `G_Goomba()` prüft nach `Pmove`, ob der Spieler aus der Luft auf einem anderen Spieler landet. Beinhaltet einen Cooldown von 500 ms (`GOOMBA_REPEAT_TIME`) sowie eine Unterscheidung zwischen Hop (`<= 300`) und Sturz.
* **Sound (`goomba-sound.patch`):**
  * Neues Makro `GOOMBA_SOUND` (`"sound/hitsounds/goomba.wav"`) in `g_local.h` definiert.
  * Wird frühzeitig über `G_SoundIndex(GOOMBA_SOUND)` in `G_InitGame` registriert, damit Clients den Sound bereits beim Laden der Map herunterladen/laden.
  * In `G_Goomba()` wird die Gesundheit des Opfers vor `G_Damage` gespeichert; der Sound wird nur abgespielt (`G_Sound`), wenn der Stomp tatsächlich Schaden verursacht hat (`victim->health < health`).
* **Integration:** Eingebunden in `modTable`, `CG_GetObituaryIcon` (`pmImageFall`), Lua-Konstanten und Fallschaden-Unterdrückung (`goombaSoftLanding`). In `G_AddKillSkillPoints` verhindert eine Prüfung auf `SK_NUM_SKILLS` Array-Overflows.

#### I. Class Stealing (`g_classChange`)
* **Ziel:** Übernahme der Klasse eines gefallenen Teamkameraden durch Gedrückthalten der Activate-Taste (NitMod-kompatibel).
* **Funktion:** Die Hilfsfunktion `G_CanStealClass()` prüft, ob die Klasse von verwundeten Teamkameraden (noch nicht im Limbo) oder Leichen (`ET_CORPSE`) übernommen werden kann. Pro Spawn/Revive nur einmal möglich (`classStolen`). `latchPlayerType` bleibt unverändert; die Chargebar wird zurückgesetzt.
* **Fortschrittsbalken & Feedback (`classchange-progress.patch`):**
  * Funktioniert nun wie das Stehlen einer Uniform: Activate gedrückt halten füllt `classProgress` in Schritten von `5` alle `50 ms` bis `250`.
  * `G_CheckForCursorHints` zeigt den `HINT_UNIFORM`-Hinweis mit Fortschrittsbalken (`classProgress`, begrenzt auf `255`). Ein Medic mit Spritze in der Hand behält den Revive-Hinweis.
  * Bei Abschluss wird `EV_DISGUISE_SOUND` abgespielt, `lastTaskAchievedTime` aktualisiert und die Leiche als *stripped* markiert (`BODY_TEAM += 4`, `EF_HEADSHOT` entfernt den Helm, `s.time2 = 1`). Wurde die Klasse bereits im verwundeten Zustand gestohlen, übernimmt `CopyToBodyQue` diesen Status auf die Leiche.
  * In `ClientSpawn` und `CopyToBodyQue` werden `classProgress` und `classProgressTime` auf `0` zurückgesetzt.

#### J. Scoped Headshot Kill (`g_scopedHeadshotKill`)
* **Ziel:** Sofortiger Kill oder Limbo bei einem Kopfschuss mit einem Zielfernrohrgewehr (`MOD_K43_SCOPE`, `MOD_GARAND_SCOPE`, `MOD_FG42SCOPE`).
* **Funktion:** In `G_DamageExt` wird nach allen Schadensreduktionen (Helm, Distanz, Adrenalin) der Schaden auf `targ->health` (Modus `1`: sofortiger Kill, wiederbelebbar) oder `targ->health + 200` (Modus `2`: direkt ins Limbo) gesetzt.

#### K. Erweiterung Syringe Healing (`g_syringeHealing 2`)
* **Ziel:** Medic-Spritze für jeden verletzten lebenden Teamkameraden mit vollständiger Heilung/Wiederbelebung.
* **Funktion:** In Modus `2` erscheint `HINT_REVIVE` für jeden lebenden Teamkameraden unter voller Gesundheit, es wird immer auf 100% geheilt/wiederbelebt und die XP skalieren mit der geheilten Gesundheit.

#### L. Play Dead (`/playdead` & `g_playDead`)
* **Ziel:** Spielern ermöglichen, sich totzustellen und mit demselben Befehl wieder aufzustehen.
* **Funktion:** Nutzt Flag `PMF_PLAYDEAD` (`8192`). Das Kommando `/playdead` (`Cmd_PlayDead_f`) schaltet den Zustand um. Während `PMF_PLAYDEAD` aktiv ist, wird `EF_DEAD` gesetzt, Hitbox/Augenhöhe werden auf Leichenhöhe reduziert (`PM_CheckDuck`), Eingaben und Blickwinkel werden ignoriert (`PmoveSingle`, `PM_UpdateViewAngles`) und die Egoperspektiv-Waffe wird ausgeblendet (`CG_AddViewWeapon`). Beim Aufstehen (`G_PlayDeadStop`) läuft `ANIM_ET_REVIVE` mit `2100 ms` Sperrzeit (`PLAYDEAD_GETUP_TIME`).

#### M. Wurfmesser (`g_throwingKnives`, `g_throwKnifeEffects`, `MOD_THROWKNIFE`, `WS_THROWKNIFE`) 
* **Ziel:** Hinzufügen von Wurfmessern über `+attack2` (`WBUTTON_ATTACK2`) mit gehaltenem Messer (`WP_KNIFE` / `WP_KNIFE_KABAR`).
* **Funktion:** `G_ThrowKnife()` hält das Messer zum Zielen bereit, solange `+attack2` gedrückt ist (`throwKnifeHoldTime`, `THROWKNIFE_HOLDTIME = 500 ms`). Erst beim Loslassen startet `G_ThrowKnifeRelease()` die `250 ms`-Ausholphase (`THROWKNIFE_WINDUP`) und sendet `"tknife 1"` an den Client (`CG_ThrowKnifeOffset`, `550 ms`). Waffenwechsel, Tod, Pause usw. brechen den Wurf ab (`"tknife 0"`), das Messer bleibt erhalten.
* **HUD-Anzeige:** `ClientEndFrame` speichert `throwingKnives + 1` in `ps.ammoclip[THROWKNIFE_HUD_SLOT]` (`WP_NONE`); `CG_DrawAmmoCount` zeigt die verbleibenden Wurfmesser unter dem Waffen-Icon an.
* **Schaden, Effekte & Munition:** Standard `35` Schaden. Die neue Bitmask-CVAR `g_throwKnifeEffects` ersetzt die drei einzelnen CVARs: Bit `1` Gift (`MOD_THROWKNIFE_POISON`), Bit `2` sofortiger Kill (überschreibt Bit `4`), Bit `4` halbe maximale Gesundheit. Volle Spawns und Ammo Packs füllen fehlende Wurfmesser wieder auf (`G_NeedsThrowingKnives`). Als `WS_THROWKNIFE` (Bit 31) in der Statistik integriert (`1u << i`).

#### N. Dynamit-Klicksound 
* **Ziel:** Akustische Rückmeldung, während ein Spieler Dynamit zum Werfen/Legen bereithält.
* **Funktion:** Da Dynamit in der Hand keine laufende Zündschnur hat (`grenadeTimeLeft` bleibt `0`), spielt `CG_AddSoundWeapon()` nun jede Sekunde (`1000 ms`) `cgs.media.grenadePulseSound[3]` via `trap_S_StartLocalSound` ab, solange `WP_DYNAMITE` gehalten wird (`weaponstate == WEAPON_FIRING` und `weaponDelay > 0`). Der Zeitstempel wird in `cg.dynamiteClickTime` gespeichert und beim Loslassen zurückgesetzt.

#### O. Dynamit-Countdown auf dem HUD 
* **Ziel:** Anzeige eines Countdowns für alle scharfgeschalteten Objective-Dynamite auf der Karte.
* **Funktion:**
  * Neue gemeinsame Konstante `DYNAMITE_FUSE_TIME` (`30000 ms`) in `bg_public.h`, genutzt von `G_ArmDynamite` und dem Client-Counter.
  * `G_DynamitePlantedAnnoucement` setzt `traceEnt->s.effect3Time = pm->s.effect3Time + 1`, um den Objective-Index an die Clients zu übermitteln (`0` = kein Objective).
  * Neue HUD-Komponente `dynamitecounter` (`HUD_COMPONENTS_NUM` von `63` auf `64` erhöht) mit `CG_DrawDynamiteCounter`, `CG_DynamiteCounterCollect`, `CG_DynamiteCounterSort` und `CG_DynamiteCounterAvoid`.
  * Erfasst bis zu `8` (`DYNAMITE_COUNTER_MAX_ROWS`) Dynamite aus dem Snapshot, sortiert nach verbleibender Zeit und färbt die Anzeige bei `<= 10` Sekunden rot. Weicht `spectatortext` und `votetext` automatisch aus und unterstützt Beispieldaten im HUD-Editor (`cg.generatingNoiseHud`).

#### P. Sonstige Änderungen
* **Klassen-Balance:** Medics (und Field Ops in `.bak`) erhalten sowohl MP40 als auch Thompson in `bg_classes.c`.
* **Übersetzung & UI:** `legacy_eg` in `i18nTranslateMod` (`i18n.c`) ergänzt; einige globale Defines (`NON_RELEASE_BUILD`, `OLD_CLIENT`) aus `ui_main.c` entfernt.
* **Waffenbänke:** `MAX_WEAPS_IN_BANK_MP` von 18 auf 19 erhöht. `W_PART_8` zu `barrelType_t` hinzugefügt.
* **Backup-Dateien:** `bg_classes.c.bak` und `g_missile.c.bak` wurden als neue Dateien im Patch erfasst.

### 2. Geänderte Dateien und Funktionen
*(Die vollständige Zuordnung der Funktionen entspricht exakt der Tabelle im niederländischen Abschnitt oben.)*

* **Client-Game (`src/cgame/`):** `cg_draw.c`, `cg_draw_hud.c`, `cg_edv.c`, `cg_effects.c`, `cg_ents.c`, `cg_event.c`, `cg_local.h`, `cg_main.c`, `cg_players.c`, `cg_servercmds.c`, `cg_shoutcastoverlay.c`, `cg_view.c`, `cg_weapon_io.c`, `cg_weapons.c`
* **Game / Shared (`src/game/`):** `bg_animation.c`, `bg_classes.c`, `bg_misc.c`, `bg_pmove.c`, `bg_public.h`, `g_active.c`, `g_client.c`, `g_cmds.c`, `g_cmds_ext.c`, `g_combat.c`, `g_cvars.c`, `g_cvars.h`, `g_items.c`, `g_local.h`, `g_lua.c`, `g_main.c`, `g_match.c`, `g_misc.c`, `g_missile.c`, `g_mover.c`, `g_script.c`, `g_stats.c`, `g_team.c`, `g_teammapdata.c`, `g_trigger.c`, `g_utils.c`, `g_vote.c`, `g_weapon.c`
* **Engine / TVGame / UI:** `src/qcommon/i18n.c`, `src/qcommon/net_ip.c`, `src/qcommon/q_shared.h`, `src/server/sv_net_chan.c`, `src/tvgame/tvg_lua.c`, `src/ui/ui_main.c`

### 3. Hinzugefügte und geänderte CVARs

| CVAR | Standard | Flags | Beschreibung |
| ----- | ----- | ----- | ----- |
| `g_tripmines` | `"1"` | `CVAR_SERVERINFO \| CVAR_LATCH` | |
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
| `g_goomba` | `"0"` | `0` | Schaden durch Landen auf einem Spieler (`0` = aus, NitMod-kompatibel). |
| `g_goombaFlags` | `"25"` | `0` | Bitflags: `1` nur Gegner, `2` kein Schaden durch Hops, `4` kein Hop-Schaden bei Teamkameraden, `8` kein Fallschaden für den Stomper, `16` Instagib. |
| `g_playDead` | `"0"` | `CVAR_SERVERINFO` | `1` = `/playdead` an (erneut eingeben zum Aufstehen). |
| `g_throwingKnives` *(aktualisiert)* | `"0"` | `CVAR_SERVERINFO` | Wurfmesser pro Leben (`0` = aus). `+attack2` mit Messer gedrückt halten zum Zielen, loslassen zum Werfen. |
| `g_throwKnifeEffects` *(neu)* | `"0"` | `CVAR_SERVERINFO` | Bitmask (ersetzt die 3 einzelnen CVARs): `1` Gift (`MOD_THROWKNIFE_POISON`), `2` sofortiger Kill (überschreibt `4`), `4` halbe maximale Gesundheit. |
| `g_classChange` | `"0"` | `0` | `1` = Activate bei einem toten Teamkameraden gedrückt halten, um dessen Klasse zu übernehmen (NitMod-kompatibel). |
| `g_scopedHeadshotKill` | `"0"` | `CVAR_ARCHIVE` | Kopfschuss mit Zielfernrohrgewehr am Gegner: `1` = sofortiger Kill (wiederbelebbar), `2` = direkt ins Limbo. |
| `g_syringeHealing` *(erweitert)* | `"0"` | `CVAR_ARCHIVE` | Spritze an lebenden Teamkameraden: `1` = bei 25% HP oder weniger, `2` = jeder verletzte Teamkamerad auf 100% HP (belebt auch mit 100% wieder). |

---

## 🇬🇧 English

### 1. Overview of Changes by Goal

#### A. Tripmine (`WP_TRIPMINE`)
* **Goal:** Add a wall-mounted laser tripmine for Engineers (inspired by NitMod / Dirty Double Jump).
* **How it works:** The mine is placed, armed with pliers, and activates a laser beam after a configurable delay (`g_tripmineArmTime`). Smoke grenades interrupt the beam. Enemies can only see the mine if it has been spotted by a Covert Ops or with *Battle Sense Trap Awareness* within 256 units.
* **Integration:** Added to HUD ammo counting, crosshair identification, shoutcast overlay, team limits (`team_maxTripmines` / `w6`), Lua constants, and complaint filtering (`TKFL_TRIPMINES`).

#### B. Poison Syringe (`WP_POISON_SYRINGE` & `EF_POISONED`)
* **Goal:** Add a poison syringe that inflicts lasting poison damage on players (inspired by NitMod).
* **How it works:** Uses the `EF_POISONED` flag (bit 23). Multiple injections stack the damage (`poisonStack`). Poisoned players display a floating poison icon above their head and cannot use `/kill`.
* **Curing:** By default via a Medic syringe. With `g_poison` bit 2, health packs and health cabinets also cure poison. Bit 4 enables slow poison (10 HP / 1.5 s instead of 1 HP / 50 ms).
* **Test command:** Added new cheat command `/poison [cure]`.

#### C. Poison Mine (`WP_POISON_MINE`) and Poison Bomb (`WP_POISON_BOMB`)
* **Goal:** Add NitMod-style poison weapons for Engineer (`WP_POISON_MINE`) and Covert Ops (`WP_POISON_BOMB`).
* **How it works:** Instead of exploding, both emit a translucent green gas cloud (`POISONGAS_COLOUR_*`) that deals periodic damage without knockback (`DAMAGE_NO_KNOCKBACK`).
* **Integration:** Through the new macros `IS_LANDMINE_WEAPON` and `IS_LANDMINE_MOD`, `WP_POISON_MINE` is largely treated like a regular landmine (arming, disarming, counting, cleanup).

#### D. Thrown Bomb (`WP_BOMB`)
* **Goal:** Add a NitMod-style throwable bomb for Engineers (available from level 0).

#### E. Winchester M97 Shotgun (`WP_M97`)
* **Goal:** Add the Jaymod-style pump-action shotgun.
* **How it works:** Fires 11 pellets (`M97_COUNT`) with its own spread (`M97_SPREAD`) via hitscan. Accuracy counts at most 1 hit per shot.
* **Reloading:** Reloads shell by shell (`PM_BeginM97Reload` / `PM_M97Reload`) and can be interrupted by firing. Includes custom animation events (`ANIM_ET_RELOAD_SG*`, `ANIM_ET_RELOADPRONE_SG*`), a pump sound (`EV_M97_PUMP`), shotgun shells (`shotgun.md3`), and support for `scaleFirstPerson` in weapon configs.

#### F. Double Jump
* **Goal:** Add configurable double-jump support.
* **Modes:** `1` (Jaymod style, within 850 ms), `2` (NitMod style, unrestricted), `3` (ETPub style, only while ascending).

#### G. NitMod Compatibility (Mines, Friendly Fire & Shootable Weapons)
* **Goal:** Finer control over mines and friendly fire without enabling global friendly fire.
* **`g_misc` bit 16 (`G_MISC_COLOURED_MINES`):** Enemy mines spotted with *trap awareness* use a red (Axis) or blue (Allies) shader instead of white.
* **`g_friendlyFire` bits:** Only bit `1` enables global friendly fire. Added bits `32` (teammates do not trigger landmines), `64` (mines damage teammates even with FF off), `128` (teammates do not trigger tripmines), `256` (do not trigger own mines), and `512` (mines never damage teammates/owner). Votes now only toggle bit `1`.
* **`n_preciseLandmineTrigger`:** Checks exact bounding-box overlap instead of distance.

#### H. Goomba Stomp (`MOD_GOOMBA`)
* **Goal:** Deal damage by landing on another player's head (NitMod-compatible).
* **How it works:** `G_Goomba()` checks after `Pmove` whether the player came from the air and landed on another player. Includes a 500 ms cooldown (`GOOMBA_REPEAT_TIME`) and distinguishes between a normal hop (`<= 300`) and a drop.
* **Sound (`goomba-sound.patch`):**
  * New macro `GOOMBA_SOUND` (`"sound/hitsounds/goomba.wav"`) defined in `g_local.h`.
  * Registered early via `G_SoundIndex(GOOMBA_SOUND)` in `G_InitGame` so clients load it with the map.
  * In `G_Goomba()`, the victim's health is stored before `G_Damage`; the sound is only played (`G_Sound`) if the stomp actually dealt damage (`victim->health < health`).
* **Integration:** Added to `modTable`, `CG_GetObituaryIcon` (uses `pmImageFall`), Lua constants, and fall-damage suppression (`goombaSoftLanding`). A check in `G_AddKillSkillPoints` prevents kills without a skill (`SK_NUM_SKILLS`) from overflowing the XP arrays.

#### I. Class Stealing (`g_classChange`)
* **Goal:** Take the class of a fallen teammate by holding the activate key (NitMod-compatible).
* **How it works:** The helper function `G_CanStealClass()` checks whether a class can be taken from wounded teammates (not yet in limbo) or corpses (`ET_CORPSE`). Each player/corpse can only be looted once per spawn/revive (`classStolen`). `latchPlayerType` is left unchanged so you return to your chosen class on the next spawn; the charge bar is reset.
* **Progress bar & feedback (`classchange-progress.patch`):**
  * Now behaves like uniform stealing: holding activate fills `classProgress` in steps of `5` every `50 ms` up to `250`.
  * `G_CheckForCursorHints` displays the `HINT_UNIFORM` cursor hint with the progress bar (`classProgress`, capped at `255`). A Medic holding a syringe keeps the revive hint.
  * Upon completion, `EV_DISGUISE_SOUND` is played, `lastTaskAchievedTime` is updated, and the corpse is marked as *stripped* (`BODY_TEAM += 4`, `EF_HEADSHOT` removes the hat, `s.time2 = 1`). If stolen while wounded, `CopyToBodyQue` applies this state directly to the corpse.
  * `ClientSpawn` and `CopyToBodyQue` reset `classProgress` and `classProgressTime` to `0`.

#### J. Scoped Headshot Kill (`g_scopedHeadshotKill`)
* **Goal:** Instant kill or limbo on a scoped rifle headshot (`MOD_K43_SCOPE`, `MOD_GARAND_SCOPE`, `MOD_FG42SCOPE`).
* **How it works:** In `G_DamageExt`, after all damage reductions (helmet, distance, adrenaline), damage is set to `targ->health` (mode `1`: instant revivable kill) or `targ->health + 200` (mode `2`: straight to limbo).

#### K. Syringe Healing Extension (`g_syringeHealing 2`)
* **Goal:** Allow the Medic syringe to heal any injured living teammate to full health and revive at full health.
* **How it works:** In mode `2`, the cursor hint shows `HINT_REVIVE` for any living teammate below max health, always heals/revives to 100% (regardless of Medic level), and scales earned XP with the amount of health restored to prevent XP farming.

#### L. Play Dead (`/playdead` & `g_playDead`)
* **Goal:** Allow living players to lie down on the ground pretending to be dead and stand back up with the same command.
* **How it works:** Uses the freed `PMF_PLAYDEAD` flag (`8192`) in `bg_public.h`. The `/playdead` command (`Cmd_PlayDead_f`) toggles the state. While active, `EF_DEAD` is set (`BG_PlayerStateToEntityState`), bounding box and viewheight drop to corpse height (`PM_CheckDuck`), all input and view-angle changes are ignored (`PmoveSingle`, `PM_UpdateViewAngles`), and the first-person weapon is hidden (`CG_AddViewWeapon`). Standing up (`G_PlayDeadStop`) clears `EF_DEAD`, plays `ANIM_ET_REVIVE`, and locks the player for `2100 ms` (`PLAYDEAD_GETUP_TIME`).

#### M. Throwing Knives (`g_throwingKnives`, `g_throwKnifeEffects`, `MOD_THROWKNIFE`, `WS_THROWKNIFE`)
* **Goal:** Add throwable knives triggered with `+attack2` (`WBUTTON_ATTACK2`) while holding a knife (`WP_KNIFE` or `WP_KNIFE_KABAR`).
* **How it works:** `G_ThrowKnife()` holds the knife ready while `+attack2` is held (`throwKnifeHoldTime`, `THROWKNIFE_HOLDTIME = 500 ms`) without stabbing. Releasing the button triggers `G_ThrowKnifeRelease()`, starting a `250 ms` wind-up (`THROWKNIFE_WINDUP`) and sending `"tknife 1"` to the client for the first-person animation (`CG_ThrowKnifeOffset`, `550 ms`). Switching weapon, dying, pausing, or viewing a camera cancels the throw, sends `"tknife 0"`, and keeps the knife.
* **HUD counter:** `ClientEndFrame` stores `throwingKnives + 1` in `ps.ammoclip[THROWKNIFE_HUD_SLOT]` (`WP_NONE`), allowing `CG_DrawAmmoCount` to display the remaining throwing knives under the knife icon.
* **Damage, effects & ammo:** Default `35` damage. The consolidated bitmask CVAR `g_throwKnifeEffects` replaces the three separate CVARs: bit `1` (`THROWKNIFE_POISON`) poisons on real hits (`MOD_THROWKNIFE_POISON`, curable by Medic syringe), bit `2` (`THROWKNIFE_INSTANTKILL`) kills outright (overrides bit `4`), and bit `4` (`THROWKNIFE_HALFHP`) removes half of max health. Full spawns and ammo packs restock missing knives (`G_NeedsThrowingKnives`). Tracked as `WS_THROWKNIFE` (bit 31, the last free bit of the 32-bit stats mask; `1u << i`).

#### N. Dynamite Click Sound 
* **Goal:** Provide audio feedback while a player holds dynamite ready to throw or plant.
* **How it works:** Because dynamite has no fuse running in the hand (`grenadeTimeLeft` stays `0`), `CG_AddSoundWeapon()` now plays `cgs.media.grenadePulseSound[3]` once per second (`1000 ms`) via `trap_S_StartLocalSound` while `WP_DYNAMITE` is held back (`weaponstate == WEAPON_FIRING` and `weaponDelay > 0`). The timestamp is tracked in `cg.dynamiteClickTime` and reset to `0` when no longer holding.

#### O. HUD Dynamite Counter 
* **Goal:** Display a countdown on the HUD for every dynamite armed at an objective across the map.
* **How it works:**
  * New shared constant `DYNAMITE_FUSE_TIME` (`30000 ms`) in `bg_public.h`, used by both `G_ArmDynamite` and the client counter.
  * `G_DynamitePlantedAnnoucement` sets `traceEnt->s.effect3Time = pm->s.effect3Time + 1` to inform clients of the objective index (`0` = not planted at an objective).
  * New HUD component `dynamitecounter` (`HUD_COMPONENTS_NUM` increased from `63` to `64`) with `CG_DrawDynamiteCounter`, `CG_DynamiteCounterCollect`, `CG_DynamiteCounterSort`, and `CG_DynamiteCounterAvoid`.
  * Collects up to `8` (`DYNAMITE_COUNTER_MAX_ROWS`) armed dynamites from the snapshot, sorts them by remaining time (most urgent first), and highlights times `<= 10` seconds in red. Automatically shifts below `spectatortext` or `votetext` to prevent overlap and provides sample data for the HUD editor (`cg.generatingNoiseHud`).

#### P. Miscellaneous Changes
* **Class balance:** Medics (and Field Ops in `.bak`) are assigned both MP40 and Thompson in `bg_classes.c`.
* **Localization & UI:** Added `legacy_eg` to `i18nTranslateMod` in `i18n.c`; removed several global defines (`NON_RELEASE_BUILD`, `OLD_CLIENT`) from `ui_main.c`.
* **Weapon banks:** Increased `MAX_WEAPS_IN_BANK_MP` from 18 to 19. Added `W_PART_8` to `barrelType_t`.
* **Backup files:** `bg_classes.c.bak` and `g_missile.c.bak` were included as new files in the patch.

### 2. Modified Files and Functions
*(The full function-by-function mapping matches the table in the Dutch section above.)*

* **Client-Game (`src/cgame/`):** `cg_draw.c`, `cg_draw_hud.c`, `cg_edv.c`, `cg_effects.c`, `cg_ents.c`, `cg_event.c`, `cg_local.h`, `cg_main.c`, `cg_players.c`, `cg_servercmds.c`, `cg_shoutcastoverlay.c`, `cg_view.c`, `cg_weapon_io.c`, `cg_weapons.c`
* **Game / Shared (`src/game/`):** `bg_animation.c`, `bg_classes.c`, `bg_misc.c`, `bg_pmove.c`, `bg_public.h`, `g_active.c`, `g_client.c`, `g_cmds.c`, `g_cmds_ext.c`, `g_combat.c`, `g_cvars.c`, `g_cvars.h`, `g_items.c`, `g_local.h`, `g_lua.c`, `g_main.c`, `g_match.c`, `g_misc.c`, `g_missile.c`, `g_mover.c`, `g_script.c`, `g_stats.c`, `g_team.c`, `g_teammapdata.c`, `g_trigger.c`, `g_utils.c`, `g_vote.c`, `g_weapon.c`
* **Engine / TVGame / UI:** `src/qcommon/i18n.c`, `src/qcommon/net_ip.c`, `src/qcommon/q_shared.h`, `src/server/sv_net_chan.c`, `src/tvgame/tvg_lua.c`, `src/ui/ui_main.c`

### 3. Added and Modified CVARs

| CVAR | Default | Flags | Description |
| ----- | ----- | ----- | ----- |
| `g_tripmines` | `"1"` | `CVAR_SERVERINFO \| CVAR_LATCH` | |
| `g_tripmineTimeout` | `"1"` | `0` | `1` = remove a player's tripmines on disconnect or team switch. |
| `g_tripmineArmTime` | `"3000"` | `0` | Time (ms) between arming a tripmine and activating the laser (min. 250). |
| `team_maxTripmines` | `"5"` | `0` | Maximum number of armed tripmines per team. |
| `g_poisonmine` | `"1"` | `CVAR_ARCHIVE` | `0` = Engineers do not receive the poison mine (`WP_POISON_MINE`). |
| `g_poison` | `"2"` | `CVAR_SERVERINFO` | Bitflags (`0` = off). `1`: poison syringe on, Medic cures. `2`: health packs/cabinets also cure. `4`: slow poison (10 HP / 1.5 s). `8`: poisoner's own health packs do not cure. `16`: teammates can be poisoned. |
| `g_poisonClasses` | `"0"` | `CVAR_SERVERINFO` | Bitflags for classes with poison syringe (`1` Soldier, `2` Medic, `4` Engineer, `8` Field Ops, `16` Covert Ops, `0` = all). |
| `g_poisonLevel` | `"0"` | `CVAR_SERVERINFO` | Required *Light Weapons* level for the poison syringe (`0` = everyone). |
| `g_m97` | `"1"` | `CVAR_SERVERINFO` | `0` = off, `1` = Winchester M97 shotgun on. |
| `g_m97Classes` | `"6"` | `CVAR_SERVERINFO` | Bitflags for classes with M97 (default `6` = Medic + Engineer). |
| `g_m97Level` | `"0"` | `CVAR_SERVERINFO` | Required *Light Weapons* level for the M97 (`0` = everyone). |
| `g_weapons` | `"0"` | `CVAR_SERVERINFO` | NitMod-compatible bitflags (`32768` = tripmines on). |
| `g_damageweapons` | `"32"` | `0` | NitMod-compatible bitflags (`32` = tripmines can be shot/destroyed). |
| `n_preciseLandmineTrigger` | `"0"` | `0` | `1` = landmine only triggers on exact bounding-box contact. |
| `g_doubleJump` | `"0"` | `CVAR_SERVERINFO` | `0` = off, `1` = Jaymod, `2` = NitMod, `3` = ETPub. |
| `g_doubleJumpHeight` | `"1.4"` | `CVAR_SERVERINFO` | Height multiplier for the double jump. |
| `g_misc` *(modified)* | `"0"` | `CVAR_SERVERINFO` | Now `CVAR_SERVERINFO` so cgame can read bit `16` (coloured enemy mines). |
| `g_goomba` | `"0"` | `0` | Damage dealt by landing on a player (`0` = off, NitMod-compatible). |
| `g_goombaFlags` | `"25"` | `0` | Bitflags: `1` enemies only, `2` no damage from hops, `4` no hop damage on teammates, `8` no fall damage for the stomper, `16` instagib. |
| `g_playDead` | `"0"` | `CVAR_SERVERINFO` | `1` = enable `/playdead` (type again to stand up). |
| `g_throwingKnives` *(updated)* | `"0"` | `CVAR_SERVERINFO` | Throwing knives per life (`0` = off). Hold `+attack2` with a knife to aim, release to throw. |
| `g_throwKnifeEffects` *(new)* | `"0"` | `CVAR_SERVERINFO` | Bitmask (replaces the 3 separate CVARs): `1` poison (`MOD_THROWKNIFE_POISON`), `2` instant kill (overrides `4`), `4` half of max health. |
| `g_classChange` | `"0"` | `0` | `1` = hold activate on a dead teammate to take their class (NitMod-compatible). |
| `g_scopedHeadshotKill` | `"0"` | `CVAR_ARCHIVE` | Scoped rifle headshot on an enemy: `1` = instant kill (revivable), `2` = straight to limbo. |
| `g_syringeHealing` *(extended)* | `"0"` | `CVAR_ARCHIVE` | Syringe on living teammates: `1` = at 25% HP or less, `2` = any injured teammate to 100% HP (also revives at 100%). |