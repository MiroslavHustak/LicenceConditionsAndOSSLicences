<h2><strong>Podmínky použití mobilní aplikace OdisTimetableDownloader</strong></h2>

<div style="white-space: normal;">

<p><strong>1. Všeobecné informace</strong></p>
<p>1.1 Tyto podmínky použití (dále jen „Podmínky“) upravují užívání mobilní aplikace OdisTimetableDownloader (dále jen „Aplikace“).</p>
<p>1.2 Autorem a provozovatelem Aplikace je fyzická osoba – Miroslav Husťák (dále jen „Autor“).</p>
<p>1.3 Aplikace je nezávislým softwarovým projektem a není žádným způsobem oficiálně spojena, sponzorována, schválena ani provozována společnostmi KODIS s.r.o., Dopravní podnik Ostrava a.s., Městský dopravní podnik Opava s.r.o. ani žádným jiným dopravcem. Názvy KODIS, ODIS, DPO či MDPO jsou duševním vlastnictvím příslušných vlastníků a v Aplikaci jsou použity výhradně za účelem informování o původu stahovaných dat. Žádná loga daných firem nejsou v Aplikaci zobrazena.</p>
<p>1.4 Aplikace je poskytována zdarma, a to pouze deseti šťastlivcům (dále jen "Uživatelům") na této zeměkouli a na ISS. Aplikace je jen pro Android (na testování pro iOS nemám peníze) a není distribuována přes Google Play Store. Nikdo jiný není oprávněn tuto Aplikaci používat a musí ji okamžitě odinstalovat.</p>
<p>1.5 Odkaz na tyto Podmínky se Uživateli zobrazí při prvním spuštění Aplikace. Používáním Aplikace Uživatel vyjadřuje svůj souhlas s těmito Podmínkami v plném rozsahu.</p>
<p>1.6 Pokud Uživatel s těmito Podmínkami nesouhlasí nebo jim plně neporozuměl, je povinen Aplikaci okamžitě odinstalovat.</p>

<p><strong>2. Užívání Aplikace</strong></p>
<p>2.1 Aplikace je určena pro fyzické osoby starší 18 let s plnou svéprávností.</p>
<p>2.2 Pro užívání Aplikace není vyžadována registrace ani vytvoření účtu.</p>
<p>2.3 Aplikace vyžaduje připojení k internetu. Pro prohlížení jízdních řádů (JŘ) je vyžadován PDF prohlížeč. Pro prohlížení nesouladů (diskrepancí) JŘ je doporučován HTML Viewer.</p>
<p>2.4 Uživatel bere na vědomí, že stahování PDF souborů spotřebovává mobilní data. Veškeré náklady spojené s připojením k internetu a přenosem dat (včetně případných poplatků za datový roaming) nese výhradně Uživatel. 
<p>2.5 Varianta stahování Kodis Canopy stahuje odkazy na JŘ z https (Android 14 a výše).</p>
<p>2.6 Uživatel bere na vědomí, že v případě použití Aplikace u zařízení s Androidem 11 až 13 může varianta stahování Kodis Canopy stahovat odkazy na JŘ z nezabezpečené http. Používat tuto volbu na veřejné síti sice můžete - ochranné prvky v Aplikaci zabrání stahování čehokoliv jiného, než jízdních řádů z kodis.cz, nicméně se po aktivaci těchto ochranných prvků (při pokusu o zneužití) nemusí stáhnout všechny JŘ.</p>
<p>2.7 Uživatel bere na vědomí, že Aplikace omezuje počet současně stahujících Uživatelů na 7 pro každý server (kodis.cz, dpo.cz a mdpo.cz), aby nedošlo k jejich zatěžování.</p>
<p>2.8 Uživatel bere na vědomí, že Aplikace má vypnutou SSL validaci pro mdpo.cz.</p>
<p>2.9 Aplikaci může používat jen její Autor a okruh Autorem vybraných Uživatelů, její volné šíření není softwarově umožněno, aby nedošlo k zatěžování příslušných serverů.</p>
<p>2.10 Aplikaci může používat pouze 10 Autorem vybraných Uživatelů na celkem 10 zařízeních (každá Aplikace pro Uživatele obsahuje zabudovaný unikátní licence key - jedenáctému a dalšímu Uživateli je zabráněno Aplikaci používat, každá Aplikace se může instalovat pouze jednou, na dalším zařízení to již umožněno není).</p>
<p>2.11 Tlačítko "Upload balíků JŘ na server" nebude fungovat (příp. jeho aktivace skončí chybou), pokud nemáte vytvořený příslušný endpoint na serveru (příp. na vašem PC, tj. lokálním serveru). Implementace HTTP endpointu postavená na Kestrelu je k dispozici zde: https://github.com/MiroslavHustak/REST_API_Localhost_Endpoint. Můžete použít i vlastní implementaci, postavenou na libovolném webovém serveru či technologii, pokud bude splňovat požadavky na komunikaci s aplikací. Tímto dávám možnost jisté nejmenované organizaci s placenými SW profesionály učinit to, co považuje za zcela nemožné - mít aktualizovaný kompletní balík JŘ ODIS na svém webu kdykoliv ke stažení, navíc ještě s kontrolou nesouladů. Nemožné ihned, zázraky do tří dnů :-).</p>

<p><strong>3. Technické podmínky</strong></p>
<p>3.1 Aplikace je určena pro zařízení s operačním systémem Android 11 a vyšším a používá minimálně Fabulous 10.0.6, .NET 11 (CoreCLR) nebo vyšší. Doporučuje se používat zařízení minimálně s Androidem 14 nebo vyšší verzi.</p>
<p>3.2 Vzhledem k zatím neřešenému problému s .NET 11/AndroidCrypto (GitHub, issue #14109, dotnet/android) se nemusí Aplikace aktivovat v zařízeních s operačním systémem Android 11 až 13 (ale může). Pokud budete potřebovat Aplikaci pro Android 11 až 13 se zaručenou aktivací, požádejte Autora Aplikace o speciální instalační soubor s .NET 10.</p>
<p>3.3 Aplikace nesbírá ani neukládá žádné osobní údaje Uživatele, nepracuje s geolokalizací a nezasílá žádná data třetím stranám kromě technicky nutných HTTP requestů.</p>
<p>3.4 Aplikace při aktivaci používá kód pro identifikaci a rozpoznávání zařízení (device identification and recognition).</p>

<p><strong>4. Obsah stahovaných souborů a jejich aktuálnost</strong></p>
<p>4.1 Aplikace stahuje a ukládá do zařízení Uživatele výhradně PDF soubory obsahující veřejně dostupné jízdní řády ODIS, DPO a MDPO.</p>
<p>4.2 Uživatel bere na vědomí, že JŘ linky AE s řetězcem začínajícím "AE-en" obsahuje tak příšernou angličtinu, že do doby nápravy bude v Aplikaci stahování tohoto jazykového paskvilu zablokováno.</p>
<p>4.3 Autor Aplikace nemá žádnou technickou možnost kontrolovat, měnit ani filtrovat obsah těchto PDF souborů před jejich stažením. Stahování probíhá automaticky z veřejných webových stránek kodis.cz, dpo.cz a mdpo.cz.</p> 
<p>4.4 V Aplikaci jsou učiněna opatření, aby se příslušné servery zbytečně nezatěžovaly - zábrana opakovaného stahování totožných souborů u aktuálních a pravidelných JŘ, prodleva 150 ms mezi http requesty, omezení celkového počtu Uživatelů na 10 a omezení současného stahování na 7, a to i přesto, že pravděpodobnost současného stahování je téměř nulová.</p>
<p>4.5 Autor nenese žádnou odpovědnost za obsah stažených PDF souborů, ani za jejich správnost. Uživatel je sám zodpovědný za kontrolu aktuálnosti stažených PDF souborů (např. v případě výluk či mimořádných změn). Autor neodpovídá za jakoukoli újmu způsobenou tím, že Uživatel cestoval podle neaktuálních nebo neplatných jízdních řádů uložených v Aplikaci.</p>
<p>4.6 Uživatel bere na vědomí, že teoreticky může dojít k neoprávněné úpravě obsahu dané webové stránky (kodis.cz, dpo.cz nebo mdpo.cz) a daných PDF souborů, např. hackerským zásahem. V takovém případě Autor nenese žádnou odpovědnost za případný protiprávní nebo nevhodný obsah.</p>
<p>4.7 Autor aplikace není povinen aktivně vyhledávat, kontrolovat ani filtrovat obsah stahovaných PDF souborů.</p>
<p>4.8 V případě, že Autor obdrží oznámení o protiprávním obsahu konkrétního PDF souboru, může pouze informovat příslušné orgány (Policii ČR) a také Uživatele, ovlivnit jejich obsah nemůže.</p>

<p><strong>5. Odpovědnost a dostupnost</strong></p>
<p>5.1 Aplikace je poskytována „tak, jak je“ („as is“) bez jakýchkoli záruk.</p>
<p>5.2 Autor nezaručuje nepřetržitou funkčnost ani dostupnost Aplikace. Funkčnost Aplikace je přímo závislá na dostupnosti a struktuře webových stránek třetích stran (kodis.cz, dpo.cz, mdpo.cz, somee.com). V případě změn struktury nebo zabezpečení těchto stránek může dojít k dočasné nebo trvalé nefunkčnosti stahování, za což Autor nenese žádnou odpovědnost.</p>
<p>5.3 Instalací a používáním Aplikace Uživatel bere na sebe plnou zodpovědnost za veškeré případné škody, které by mohly vzniknout v důsledku instalace nebo používání Aplikace, včetně obsahu stažených PDF souborů.</p>
<p>5.4 Autor nenese žádnou odpovědnost za jakoukoli újmu vzniklou v souvislosti s používáním Aplikace.</p>

<p><strong>6. Duševní vlastnictví</strong></p>
<p>6.1 Všechna autorská práva a práva duševního vlastnictví k Aplikaci náleží Autorovi.</p>
<p>6.2 Je zakázáno Aplikaci dekompilovat, upravovat, kopírovat nebo distribuovat bez souhlasu Autora.</p>
<p>6.3 Je zakázáno Aplikaci prodávat nebo zahrnovat do komerčních či nekomerčních balíčků.</p>

<p><strong>7. Závěrečná ustanovení</strong></p>
<p>7.1 Autor si vyhrazuje právo kdykoliv tyto Podmínky změnit. Uživatel je povinen se seznámit s Podmínkami před každou instalaci či aktualizaci Aplikace.</p>
<p>7.2 Autor si vyhrazuje právo kdykoliv a bez předchozího upozornění omezit, pozastavit nebo zcela ukončit vývoj, distribuci, provoz či podporu Aplikace.</p>
<p>7.3 Na právní vztahy mezi Autorem a Uživatelem se vztahují právní předpisy České republiky.</p>
<p>7.4 Tyto Podmínky nabývají účinnosti dnem 11. 12. 2026.</p>

<p><strong>Použité open-source knihovny:</strong></p>

<p><strong>CommunityToolkit.Maui</strong><br>
MIT License - https://github.com/CommunityToolkit/Maui</p>

<p><strong>Fabulous & Fabulous.MauiControls</strong><br>
Apache License 2.0 - https://github.com/fsprojects/Fabulous</p>

<p><strong>FsHttp</strong><br>
Apache License 2.0 - https://github.com/fsprojects/FsHttp</p>

<p><strong>FsToolkit.ErrorHandling</strong><br>
MIT License - https://github.com/demystifyfp/FsToolkit.ErrorHandling</p>

<p><strong>Thoth.Json.Net</strong><br>
MIT License - https://github.com/thoth-org/Thoth.Json</p>

<p><strong>FSharp.Data</strong><br>
Apache License 2.0 - https://github.com/fsharp/FSharp.Data</p>

<p><strong>FSharp.Control.AsyncSeq</strong><br>
MIT License - https://github.com/fsprojects/FSharp.Control.AsyncSeq</p>

<p><strong>FSharp.Quotations.Evaluator</strong><br>
Apache License 2.0</p>

<p><strong>Microsoft.Maui.Essentials & Microsoft.Data.SqlClient</strong><br>
MIT License - Copyright (c) Microsoft Corporation</p>

<p>Všechny licence jsou kompatibilní s distribucí této aplikace.</p>

</div>
