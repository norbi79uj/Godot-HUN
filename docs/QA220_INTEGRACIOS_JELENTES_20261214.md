# QA220 – 16 156 magyar F1-bejegyzés integrációs jelentése

Dátum: 2026. december 14. Godot 4.7.2-stable, eredeti forrás: ed1daf0bf001b61586d9930840f2f1394092c079.

## Állapot és végrehajtott műveletek

- Kiindulás: [#220](https://github.com/norbi79uj/Godot-HUN/pull/220), e66d25e0c3c91666c225e78aa553e6216cc32a3c.
- A main és a backup/main-before-qa220-20261214 ág ellenőrzött commitja: 8378f19809ae99694799a93c58508bc487003740.
- A backup/qa220-16156-20261214 ág ellenőrzött commitja: e66d25e0c3c91666c225e78aa553e6216cc32a3c. Mindkét mentés változatlan.
- A helyi munkapéldányon alkalmazott öt javítást az eredeti EditorSettings.xml öt mezőjével és a megadott PO-sorokkal egyeztettem.
- A helyi [b91568494e3fe3036be0e9372ea1618bfc682978 commit](https://github.com/norbi79uj/Godot-HUN/commit/b91568494e3fe3036be0e9372ea1618bfc682978) pontos Git-objektumát a közvetlen push hitelesítési hibája után GitHub Actions hozta létre és atomi, gyors előrelépést engedő push művelettel küldte mindkét kijelölt ágra. Távoli újraletöltéssel ellenőriztem az azonosságot.
- A #220 ág és a qa/integration-16156-20261214 ág egyaránt a fenti commiton áll. A főág változatlan. Korábbi PR-t nem zártam le, ágakat nem töröltem.

## Pontosan öt módosítás

| PO-sor | XML-mező | Régi kifejezés | Jóváhagyott kifejezés |
|---:|---|---|---|
| 77188 | interface/touchscreen/touch_actions_panel | ismétléshez | a visszavont művelet újbóli végrehajtásához |
| 77288 | run/window_placement/rect | Mindig teljes méretű | Kényszerített maximalizálás |
| 77320 | text_editor/appearance/drag_and_drop_info/show_drag_and_drop_info | az elérhető elengedési lehetőségeket | a behúzáskor elérhető műveleteket |
| 77456 | text_editor/behavior/navigation/v_scroll_speed | másodpercenkénti sorban | másodpercenkénti sorokban mérve |
| 77472 | text_editor/completion/auto_brace_complete | nyitó jel, záró jel | nyitójel, zárójel |

A jóváhagyott kifejezések ragozott alakjai is javítva. Egy fájlban 5 törölt és 5 hozzáadott msgstr-sor. A további kilenc szakmai javaslat nem került alkalmazásra.

## Ellenőrzési eredmények

| Vizsgálat | Eredmény |
|---|---|
| Összes magyar bejegyzés | 16 156 |
| Korábbi 16 056 bejegyzés teljes PO-prefixe | Bájtazonos |
| Angol kulcsok és sorrend | 16 156/16 156 változatlan |
| Módosult magyar bejegyzések | Pontosan 5 |
| Ismétlődő angol kulcsok, üres msgstr | 0, 0 |
| BBCode és hivatkozások | Egyeznek |
| [code] értékek és backtick-kódrészletek | 0 eltérés |
| Felismerhető formázási helyőrzők (printf, számozott kapcsos és dollár-helyőrzők) | 0 eltérés |
| Sortörések | A két ismert korábbi eltérés változatlan: FileAccess Pascal-formátumú sztringtárolás, OpenXR láthatósági maszk |
| 12 regressziós próba | 12/12 sikeres |
| GNU gettext msgfmt --check | Mindkét PO sikeres |
| Lektorált 10–17 | 8/8 ellenőrző szkript sikeres |
| git diff --check | A javítócommit és a teljes main–QA diff is sikeres |
| Jóváhagyott XR-arcmimika szövegek | Mindhárom kötelező FT_MOUTH_SAD megfogalmazás és a teljes korábbi katalógusrész sértetlen |

SHA-256 értékek:

- 16 056-os katalógus: 3fa53439c67785d534c21b5cab5989bd8994b05078c3acf61d86616c00a15533
- 16 156-os eredeti katalógus: eee06c42d198239ea26d1bb62c49cd2bbd341bbc67c2ecfe0a753618b174e327
- 16 156-os javított katalógus: b5e4a94bc338f3b31432bacd4e3dc8958d1d16639437aeb6af286ac0b3dc0436

## GitHub és integráció

- [QA220 Actions #49291210940](https://github.com/norbi79uj/Godot-HUN/actions/runs/49291210940): success. A pontos helyi commit átvétele, az összes felsorolt katalógusteszt és a két ág közzététele sikeres.
- [#220 saját Actions #49291298054](https://github.com/norbi79uj/Godot-HUN/actions/runs/49291298054): action_required, nincs végrehajtott job. A PR saját futását jóvá kell hagyni; a külön QA-futás ténylegesen sikeres.
- Kiinduló main...#220: 0 elmaradó, 238 előnyben lévő commit. Javítás után: 0 elmaradó, 239 előnyben lévő commit.
- A main őse az integrációs ágnak; a git merge-tree --write-tree vizsgálat konfliktusmentes, eredményfája 14bb73fa5d49df7ac8653c2856f7b8bf6c4b9b99, azonos a javítócommit fájafájával. A Git-integráció technikailag alkalmas gyors előrelépésre. A főág tényleges egyesítése nem történt meg.

## Godot futtatási vizsgálat – új, korábban fennálló hiba

A telepített **Godot 4.7.2.stable.official.ed1daf0bf** szerkesztő headless projektimportja 0 kilépési kóddal futott le. A javított katalógust közvetlenül a Godot saját Translation erőforrásaként töltöttem be egy ideiglenes projekttel, és GDScriptből az összes 16 156 eredeti kulcsot összevetettem a magyar értékkel. **16 142/16 156 pontos találat**, 14 hiányzó kulcs, kilépési kód 2. A javítás előtti katalógusra külön megismételve ugyanaz a 14 kulcs és ugyanaz az eredmény. Mind az öt új javítás sikeresen visszaolvasható.

A RichTextLabel egyszerű, magyar ékezeteket és BBCode-hivatkozást tartalmazó szövegének feldolgozása sikerült. Ez headless szövegfeldolgozás, a képernyős F1-súgó látványának és a kattintható hivatkozásoknak a tesztje továbbra is hiányzik.

A 14 eltérés két csoportja:

1. **2 OptionButton-kulcs:** search_bar_fuzzy_search_enabled, search_bar_fuzzy_search_max_misses. Az eredeti PO-megjegyzésben szereplő fuzzy szöveget a Godot betöltője fuzzy jelölésként értelmezi, pedig a megjegyzés itt csak a tulajdonság neve. A betöltött Translation 16 154 kulcsot tartalmaz.
2. **12 módosult belső kulcs:** ItemList.description, String/StringName.indent, c_unescape, strip_edges, strip_escapes, DirAccess.get_current_dir, DirAccess.open, FileAccess.get_line, store_line, store_string, RichTextLabel osztályleírás és tabulátorhossz-leírás. A betöltő az idézett escape-karaktereket (pl. szó szerinti backslash+n) vezérlőkarakterekké alakítja, így az eredeti kulccsal való lekérdezés sikertelen. A 12 eltérő belső kulcs megtalálható a betöltött erőforrásban.

A dokumentációs fordítás a Godot forráskódja szerint ugyanezt a PO-betöltőt használja. Források:
- [Editor dokumentációs fordítás betöltése](https://github.com/godotengine/godot/blob/ed1daf0bf001b61586d9930840f2f1394092c079/editor/translations/editor_translation.cpp#L53-L91)
- [A fuzzy megjegyzés felismerése és az escape-feldolgozás](https://github.com/godotengine/godot/blob/ed1daf0bf001b61586d9930840f2f1394092c079/core/io/translation_loader_po.cpp#L260-L293)
- [String::c_unescape csere sorrendje](https://github.com/godotengine/godot/blob/ed1daf0bf001b61586d9930840f2f1394092c079/core/string/ustring.cpp#L4458-L4472)

A jelenség reprodukálható a javított és a kiinduló PO önálló Translation betöltésével, az angol kulcsokra a get_message(StringName(key)) meghívásával. A 14 tétel nincs javítva, mert kívül esik az öt jóváhagyott módosításon.

## Fordítás és döntési pont

A beépített magyar katalógussal készült saját szerkesztő buildje nem futott le. A jelenlegi Linux-környezetben nincs teljes Godot-forrásfa, SCons, illetve a szükséges fejlesztői csomagok (X11, XCursor, Xinerama, XRandR, XI, OpenGL, ALSA, libudev). Nincs grafikus kijelző vagy Xvfb sem. A telepített gyári 4.7.2 bináris headless próbája elkülönített vizsgálat.

A Git-egyesítés konfliktusmentes és az öt nyelvi javítás ellenőrzött. A főágba egyesítés minőségi jóváhagyásra vár: a 14 korábbi futásidejű betöltési eltérés és a teljes saját build/F1-vizsgálat miatt a véglegesítés még nem indokolt. A főág és a két biztonsági mentés változatlan.
