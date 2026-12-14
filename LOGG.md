# Logg

Nyeste øverst. Hver endring: dato, hva, hvorfor.

## 2026-12-14

* Nye Karsan-klipp analysert via YouTube: Overtime 10. des. og tastylive 12. des., samlet og lagt inn manuelt (7 påstander, 2 forslag). Hovedpunkter: hevingen er en reell politisk feil, men delvis tilsiktet for å styrke dollaren; fallet på 25 til 40 % er rundt 10 % på vei; ingen bunn før midten av mars 2027; Fed snur trolig i første kvartal, og det blir kjøpssignalet. Ingen forslag lagt inn før Frode godkjenner. Ikke analysert: The Consequence Report 11. des. (gjenbruk av Natalie Brunell-intervjuet 4. des.) og ITC-konferansen (tatt opp 20. til 22. nov., publisert 10. des.).
* Signalet Ingen Fed-heving i desember er brutt: øvre Fed-mål er 4,25 % fra 10. desember (FRED DFEDTARU).

## 2026-12-10

* Nye Karsan-uttalelser analysert via YouTube: tasty GUESTS 4. des. (4 påstander, 1 forslag) og tre tastylive-klipp 8. til 10. des. samlet (lagt inn manuelt, 8 påstander, 3 forslag). CNBC-intervjuet 9. des. ("policy mistake") er tatt med som påstand med kilde i CNBC og Karsans post på X, uten transkripsjon fordi CNBC stenger for nettleseren. Hovedpunkter: før Fed-møtet ventet han en heving med mild melding eller ingen heving; Fed hevet og signaliserte flere hevinger i 2027; etterpå kaller han hevingen en politisk feil og et spill for troverdighet før stor QE om seks til ni måneder. Flytene topper til VIX-forfallet 16. desember. Ingen forslag lagt inn før Frode godkjenner. Fortsatt uten transkripsjon: tasty GUESTS 30. okt., 13. og 27. nov., tasty Crumbs 21. sep., David Lin 24. nov., Natalie Brunell 4. des.

## 2026-11-20

* GitHub-handlingene oppdatert til versjoner som kjører på Node.js 24 (Frodes ønske), fordi GitHub varslet at Node.js 20 er utfaset: checkout v5, setup-python v6, setup-node v5, configure-pages v6, upload-pages-artifact v5 og deploy-pages v5. Ingen endring i hva jobbene gjør. upload-pages-artifact tar ikke med filer som starter med punktum, og siden har ingen slike.

## 2026-11-19

* Godkjent av Frode (forslag 2 og 3): kontrollpunkt for S&P-signalet ved desemberforfallet 18. desember 2026, og presisert SKEW-forklaring med Karsans eget skew-mål (salgs- mot kjøpsopsjoner 30 til 60 dager frem) og seksmånedersmønsteret. Forslag 1 (merknad om Fed i desember) ikke lagt inn.
* Nye Karsan-episoder analysert via YouTube: Other People's Money med Max Wiethe 9. nov. (samme intervju i Monetary Matters-feeden, markert som duplikat), 9 påstander, 2 forslag; tasty Crumbs 14. og 17. nov. (to klipp, lagt inn manuelt), 8 påstander, 2 forslag. Ingen forslag lagt inn før Frode godkjenner. Hovedpunkter: fall på 25 til 40 % i vinduet november til juni, mest sannsynlig fra forfallet i desember eller januar; flytene sterkest 7. til 18. desember; Fed-heving i desember spiller ingen rolle (myknet fra at den ikke kommer); rundt 10 billioner dollar i QE innen seks til ni måneder. Fortsatt uten transkripsjon: tasty GUESTS 30. okt., tasty Crumbs 21. sep. og 26. okt.

## 2026-11-09

* Fase 2 krever nå minst to av tre vilkår (Frodes ønske), tidligere holdt ett. Ny `require: min` i `evaluatePhase` med test. Effekt: VIX over 25 alene 5. november gir ikke lenger fase 2.
* Alle seks forslag fra SI425 og Thoughtful Money lagt inn etter godkjenning fra Frode: (1) tesen nevner at utløseren er at administrasjonen trekker støtten etter mellomvalget; (2) nytt nøkkeltall Treasurys tilbakekjøp av lange obligasjoner fra Fiscal Data, verifisert, oktober 2026 24,0 mrd. USD mot 4 til 9 mrd. de foregående månedene; (3) ingen endring i terskler og frister; (4) nytt signal Fallet har startet innen april 2027 (S&P minst 10 % under topp, frist 30. april, ytre frist 30. juni 2027); (5) motargument om kreditt regnet fra OFR (−2,16) og HY OAS (3,48 %, privat); (6) merknad i SKEW-boksen. Fotnoten sier nå at data hentes hver tredje time.
* Manuell analyse av SI425 (Top Traders Unplugged, publisert 7. nov., tatt opp 5. nov.): 10 påstander, 3 forslag, ingen lagt inn før Frode godkjenner. Hovedpunkt: mellomvalget ble et demokratisk jordskred som ikke kan bestrides, og Karsan ser i stedet at administrasjonen trekker støtten. Krise før juni 2027 gjentas. Venter uten transkripsjon: tasty GUESTS 30. okt., Thoughtful Money 5. nov., tasty Crumbs 21. sep. Tasty Crumbs 26. okt. er dekket av den samlede analysen av klippene 19. til 28. okt.
* Analyse via YouTube i nettleseren: Thoughtful Money 5. nov. (tatt opp 4. nov., 11 påstander, 3 forslag: kontrollpunkt for fall innen 30. april 2027, motargument om kreditt, merknad på SKEW) og Real Vision 8. nov. (lagt inn manuelt, bare åpent utdrag på 22 min, 5 påstander, ingen endring). Tasty GUESTS 30. okt. finnes ikke på YouTube.

## 2026-11-06

* Forrige handelsdags sluttkurser (Frodes ønske). Kjøreplanen endret til hver tredje time, fordi GitHub forsinket kjøringene 05:30 og 14:00 UTC med 6 til 8 timer (de gikk rundt 13:00 og 20:30 UTC), så Cboe og Treasury fra forrige kveld kom først neste ettermiddag. Ny `scripts/derive.py`: breakeven 10 år utregnet fra Treasury (UST_BE_10Y), lik T10YIE på alle 1712 felles datoer siden 2020, en dag ferskere, kryssjekkes mot T10YIE. Breakevenboksen og regimevilkåret bruker den ferskeste. Privat visning: S&P 500 fra Yahoo (YF_SPX, ^GSPC) når den er ferskere enn FRED. Effekt nå: S&P 500 5. nov. 7 353,73 (minus 4,4 % på dagen), 5,9 % under toppen, mot FREDs siste tall 4. nov.

## 2026-11-02

* Daglige tall for olje og dollar i privat lokal visning (Frodes ønske): YF_WTI (CL=F, WTI nærmeste future NYMEX) og YF_DXY (DX-Y.NYB, ICE dollarindeks), begge fra Yahoo, publish false. Oljeboksen bruker den ferskeste av EIAs spotpris og futuren, så den offentlige siden viser fortsatt EIA. Ny boks Dollarindeks DXY med samme retninger som den brede indeksen, Ikke dekket på den offentlige siden. Hvorfor: EIA og Federal Reserve (H.10) publiserer ukentlig, så WTI og bred dollarindeks er 5 til 10 dager gamle. Samlet press bruker fortsatt bare offisielle serier.
* Feilretting i `parse_yahoo`: datoen ble regnet med dagens UTC forskyvning for hele historikken, så etter overgangen til vintertid 1. nov. havnet alle Yahoo kurser (også gull og MOVE) én dag for tidlig. Bruker nå børsens tidssone per tidsstempel. Dagens løpende kurs tas ikke med før handelsdagen er slutt.

## 2026-10-29

* Nøkkeltall: boksens farge følger nivået mot Karsans terskel når gjeldende fase har en (grønn over, nøytral innenfor toleransen, rød under), ellers 30-dagers retning som før. Ny pil for 30-dagers retning i alle bokser. Hvorfor: 10-årsrenten på 5,05 % var rød fordi den hadde falt 0,19 pp siden 28. sep., selv om den er over terskelen på 5 %. Ny `levelVerdict` i `calc.js` med test.
* Toleransebelte i regimet etter valg fra Frode: en nådd fase holdes til et vilkår er brutt med mer enn toleransen. Ny `regimeRun`, `evaluateRegime` med `prevReached`, `metRelaxed` per vilkår, `tolerance` i config for alle ti vilkår, ny test (22 av 22). Effekt nå: fase 1 holdes, 10-årsrenten 4,99 % er innenfor toleransen (faller under 4,75 %).
* Ny Notion-side "Karsan tracker: prosjektbeskrivelse og status" (https://app.notion.com/p/40865d3cd3458155b852e29ac92a9d54), privat, i samme stil som Syklusbordet-siden: hva prosjektet er, tesen og kravene med frister, status, kontrollpunkter, slik det virker, analyserte episoder, datakilder, fallgruver og gjenoppretting. Oppdateres manuelt når Frode ber om det.
* Regimet falt tilbake til Før scenariet: 10-årsrenten 4,99 % 27. okt., under vilkåret 5,00 % for fase 1.

## 2026-10-28

* Cboe SKEW-indeksen lagt inn etter ønske fra Frode: ny serie CBOE_SKEW (cdn.cboe.com/api/global/us_indices/daily_prices/SKEW_History.csv, kolonnene DATE,SKEW, videresendes til cdn-api.cboe.com), nytt nøkkeltall med synlig kort forklaring (nytt felt `note`), egen graf med forklaringstekst (nytt felt `desc` i grafdefinisjonen) og referanselinjer ved 100 og 150. Nå 149,2 (27. okt.), snitt fra 2015 135, topp 183 i februar 2025. Referanselinjer som ikke er Karsans terskler merkes nå "Referanselinje" i grafforklaringen i stedet for "Karsans terskel".
* Lagt inn alle fem forslag fra tasty Crumbs etter godkjenning fra Frode: kontrollpunkt for Treasurys låneplan 4. nov., nytt signal Ingen Fed-heving i desember (`not_above_at`, sjekkes 31. des. mot 4,00 % 28. okt.), ny kravtekst for S&P 500 (minst ca. 20 %, topp januar ellers desember, trappetrinn under 10 % ut året som alternativ), nye nøkkeltall og grafer for oljepris WTI, samlet press fra olje, rente og dollar (`compositeZ`) og OFR stressindeks. 21 av 21 tester bestått. Funn: samlet press er +4,88 sd, høyeste i vår historikk fra 2015 var 19. okt. (+5,37). Karsans påstand om høyeste siden 2008 kan ikke kontrolleres med vår historikk. OFR stressindeks er −1,57, altså under normalen tross økning siste måned.
* Sjekk for nye podcaster: fem tasty Crumbs-klipp (tastylive, 19., 21., 23., 26. og 28. okt.) analysert samlet fra YouTubes automatiske transkripsjon. CNBC-klippet 28. okt. blokkerer automatisk henting (403) og er ikke analysert. Nytt fra Karsan: topp mest sannsynlig rundt opsjonsforfallet i januar, ellers desember; alternativt trappetrinnsfall under 10 % ut året; minst ca. 20 % fall; Fed lot renten ligge 28. okt., han tror ikke på heving i desember; rentefallet fra 5,3 % er risk-off; administrasjonen har gått stille; Treasurys låneplan 4. nov. viktigere enn Fed. 14 påstander, 5 forslag, ikke lagt inn i config. `lagre_analyse.py` støtter `tittel` og `lenke` (lagres som `display_title` og `display_link` så agenten ikke overskriver dem).

## 2026-10-19

* Fredagens sluttkurser (16. okt.) manglet mandag morgen. Årsak: Treasury og Cboe publiserer om kvelden i USA, siste kjøring fredag var 17:53 UTC, det var ingen kjøring i helgen, og mandagens morgenkjøring var ikke startet av GitHub. Startet kjøring manuelt 07:14 UTC: Treasury, Cboe og Norges Bank har nå 16. okt. Morgenkjøringen går nå hver dag (`30 5 * * *`), også lørdag, så fredagens tall kommer inn lørdag morgen.

## 2026-10-15

* Gikk gjennom alle serier etter spørsmål fra Frode om gamle tall: alle var like ferske som kildene tillater. Lagt til ferskere originalkilder: Treasurys realrentekurve (5, 10, 20, 30 år, en dag før FRED DFII), Cboe direkte for VIX, OVX og GVZ (en dag før FRED) og Norges Bank for USD/NOK (fem dager før FRED DEXNOUS, som publiseres ukentlig). Nytt `scripts/fetch_direct.py`, nytt steg i workflow, kryssjekk utvidet til realrenter og Cboe (0 avvik). Nøkkeltall, VIX-vilkåret i fase 2, grafer og motargumentet om realrente bruker nå originalkilden. 39 serier ok.
* KPI for september (publisert 14. okt. kl. 12:30 UTC) manglet på siden. Årsak: planlagte kjøringer startet flere timer for sent (10:22 og 12:48 UTC i stedet for 05:30), og kjøringen 14. okt. var ferdig før tallene kom. Startet kjøring manuelt kl. 07:41 UTC, KPI og kjerne-KPI for september er inne. Lagt til ny planlagt kjøring hverdager 14:00 UTC, etter amerikanske tall kl. 12:30 UTC. Tallene: KPI 3,72 % år over år (+0,65 % fra august), kjerne-KPI 2,57 % (+0,33 %). Motargumentet om fallende kjerneinflasjon skjules nå automatisk, siden kjerne-KPI er lik nivået tre måneder før.

## 2026-10-14

* Lagt inn alle fire forslag fra UGO13 etter godkjenning fra Frode: negativ beta med Goldmans tall (nesten 40 % siste tre måneder, 20 til 25 % siste år, Karsans 45 % nevnt som høyere), Q3-rapportene som kontrollpunkt for hyperscaler capex (nytt felt `checkpoint`), jordbruksland og lån i eiendom under Karsan nevner selv i fase 3 og 4 (med merknad om at argumentet forutsetter fast rente som i USA), ny seksjon Motargumenter mot tesen (`counterarguments`, fire tekstpunkter med kilde og to datapunkter som regnes fra dataene).
* Nye datapunkter fra UGO13 etter godkjenning fra Frode: fire nye FRED-serier (THREEFYTP10, BOGZ1FL153064486Q, OVXCLS, GVZCLS), fire nye nøkkeltall (term premium, rentefart, husholdningenes aksjeandel, OVX), ny graf for hva som driver 10-årsrenten (nominell, realrente og breakeven fra start av perioden pluss rentefart med 2 sd-linje), term premium som panel under nominelle renter, ny graf for olje-, gull- og aksjevolatilitet, ny graf for husholdningenes aksjeandel. Nye funksjoner `speedZ` og `rebase` med test, 20 av 20 bestått. Rentefart fikk ikke fasemål: fremdrift fra fasestart blir misvisende for et mål som svinger. Funn: siste år har 10-årsrenten steget 1,19 pp, av det 1,16 pp realrente og 0,03 pp breakeven. Rentefart nå 1,35 sd, ikke over 2.
* Ny episode funnet av podcastagenten: UGO13 (U Got Options, 14. okt.) med Christian Mueller-Glissmann fra Goldman Sachs. Analysert manuelt fra feedens transkripsjon. Karsan gjentar tesen uten nye tall. Gjesten er første tydelige motstemme: inntjeningsboble, ikke verdsettelsesboble, gradvis nedtur, billig oppside inn mot nyttår, negativ beta 40 % på tre måneder og 20 til 25 % på ett år. 12 påstander, 4 forslag, ikke lagt inn i config.

## 2026-10-13

* Lagt inn endringer fra Brunell-episoden etter godkjenning fra Frode: S&P 500 ingen retning i fase 1 (markedet holder seg til desember eller januar) og kravtekst med hovedscenario 25 til 35 %, V-formet på en til to måneder. Karsans brytningspunkt 30. juni 2027 vises i regimeboksen (`falsification`). Formuefond med frist 3 til 6 måneder i kravteksten. Dollar ned i fase 2. Nytt nøkkeltall USD/NOK (opp i fase 1, ned i fase 2 til 4, ingen mål). Karsans egne eksempler per fase i `implications.karsan`, vist adskilt med kilde. Effekt nå: 7 av 11 nøkkeltall i retning narrativet, 13 bokser.

* Brunell-episoden (Coin Stories 6. okt., på YouTube "They Have to Print Trillions") analysert manuelt fra YouTubes automatiske transkripsjon, lest i nettleseren (cookies avvist). 11 påstander, 6 forslag, ikke lagt inn i config. `lagre_analyse.py` støtter nå egen transkripsjonskilde (`transkripsjon_kilde`, `transkripsjon_url`).

* Frode valgte manuell analyse i Claude Code i stedet for `ANTHROPIC_API_KEY`. Nytt `scripts/lagre_analyse.py`, ny `--list` i podcastagenten, ny README-del "Analyse av nye Karsan-episoder". Agenten finner fortsatt episoder og transkripsjoner hver morgen. Venter nå: Natalie Brunell 6. okt. (ingen transkripsjon i feeden).

* Lagt inn endringer fra SI420 etter godkjenning fra Frode: opptaksdato 29. september (frist 10-årsrente 29. des. 2026, QE 29. mars 2027 med ytre frist 30. juni 2027), 10-årsrente mål 4 % i fase 2 og 3 (Karsans tall), dollar opp og gull ned i fase 1, inflasjon frist ut 2028, nye kravtekster og fotnote om at kravene er kontrollert mot transkripsjonen. Ny `final_deadline` i signalreglene med test, 19 av 19 bestått. Effekt nå: 6 av 11 nøkkeltall i retning narrativet (før 4), dollar og gull grønne.

* Podcastagent etter ønske fra Frode: `scripts/podcast_agent.py`, nytt steg i "Oppdater data", ny seksjon under Karsan selv. Verifisert: Top Traders Unplugged har transkripsjon i feeden, Karsans egen serie U Got Options (UGO01 til UGO12) ligger der. "You've Got Options" fantes ikke under det navnet, riktig navn er U Got Options. Kai Media på YouTube lagt til som lenker via åpen RSS. Andre podkaster (Brunell, Taggart, David Lin, Forward Guidance) har ikke transkripsjon i feeden, lydtranskribering kan slås på med `TRANSCRIBE_AUDIO=true`. Analyse krever `ANTHROPIC_API_KEY`.
* SI420 analysert manuelt i Claude Code mot transkripsjonen: 10-årsrente 5,5 til 6 % innen tre måneder, S&P 25 til 40 % i H1 2027 (mulig Q4 ved bestridt valg), QE innen seks måneder og senest juni 2027, formuefond og to sifret inflasjon bekreftet. Nytt: inflasjonen først sent 2027 og 2028, rentetopp og aksjefall samtidig, 10-årsrenten trolig til 4 % etterpå, sterk dollar og svakt gull er målet på kort sikt, opptaket var trolig 29. september. Seks forslag lagt inn i analysen, ikke i config.

* Fjernet de svakest begrunnede målene etter ønske fra Frode: 30-årsrente +0,4 pp i fase 1, gull +10 % i alle faser, dollar −5 % i alle faser, KPI 10 % i fase 1 til 3 (beholdt i fase 4). 40 til 29 mål. Fase uten mål vises som hvit stripe med tynn kant, ny forklaring for "ingen mål i fasen" og "fase ikke nådd".

* Lokal visning sender nå `Cache-Control: no-store`, så nettleseren ikke viser gamle filer (Frode så ikke fasestripene lokalt). Artifact oppdatert til versjon 2 med versjonsstempel og offentlige data per 13. okt, uten private data. Artifact bygges i `build/artifact` (ikke committet).

* Gradert farge i fasestripene, etter valg fra Frode: styrken viser fremdrift mot et mål for fasen siden fasestart (seks trinn fra mørk grønn til mørk rød), bare i stripene. Boksen beholder 30-dagers retning. Nye `phase_targets` for alle tolv nøkkeltall (40 mål), tre er Karsans tall, resten sidens operasjonalisering. Nye funksjoner i `calc.js`: `phaseStartDate`, `targetProgress`, `progressGrade`. 18 av 18 tester bestått. Fargeforklaring under fasenøkkelen, stripelista har egen nøytral bakgrunn for kontrast. Status nå (fase 1): 10-årsrente 21 % av veien mot 5,5 %, gull 26 % bort fra målet.

* Fasestriper som logg, etter ønske fra Frode: stripen for en passert fase fryses på datoen regimet gikk videre og viser om tallet da var i retning den fasen (grønn, rød eller grå). Boksen og stripen for gjeldende fase vurderes mot retningen i gjeldende fase.
* Ny `phase_directions` per nøkkeltall i `config/signals.json`. Fase 1 er uendret, fase 2 til 4 lagt inn etter tesen (se `why` per nøkkeltall).
* Nye funksjoner i `calc.js`: `truncate`, `regimeHistory`, `phaseExitDate`, `directionFor`, `stripeStates`. To nye tester, 17 av 17 bestått.
* Testet visuelt ved å senke VIX-terskelen for fase 2 midlertidig til 15,3: fase 2 inntraff 28. sep., 10-årsrentens fase 1-stripe ble frosset grønn mens boksen ble rød. Terskelen satt tilbake til 25.
* Versjonsstempel på filene ved publisering (`__VERSION__` byttes med commit-id i `pages.yml`), så nettleseren ikke blander gammel `calc.js` med ny `app.js`.

* Fylte fasestriper får nå den sterke varianten av boksens retningsfarge (grønn, rød eller grå) i stedet for nøytral grå. Etter ønske fra Frode.

* Nøkkeltallboksene: fjernet tekst om narrativet (retning og begrunnelse) fra boksene, ligger nå bare som tooltip og aria-label. Hele boksen har retningsfarge (grønn mot, rød bort, nøytral uendret). Ny list øverst i hver boks med én stripe per fase, fylt opp til gjeldende fase, pluss en fasenøkkel over boksene. Antall faser leses fra `regime` i config. Hvorfor: Frode ville se fasen i hver boks. Første forslag (fargefeltet delt i fire striper) svekket retningssignalet i tidlige faser, derfor valgte Frode alternativet med fasen som list øverst.

## 2026-10-12 (forts.)

* Søkte etter åpen kilde for S&P 500. Ingen funnet (se PROSJEKT.md avsnitt 6).
* Etter valg fra Frode: privat lokal visning. Nytt `scripts/lokal_visning.py` og `Karsan lokal.cmd`, ny mappe `private/` i `.gitignore`, siden leser `private/` når den finnes og viser banner. Testet: alle fem seriene hentet, fase 2 kan nå vurderes lokalt (Ikke nådd).
* `.gitattributes`: `.cmd` får CRLF.
* Nytt `scripts/md_til_pdf.py`: lager PDF av Markdown via Edge headless, uten eksterne pakker. Eksporterte PROSJEKT.md til PROSJEKT.pdf. PDF-filer committes ikke (`.gitignore`), lages på nytt ved behov.

## 2026-10-12

* Opprettet prosjektet i `C:\Users\FrodeMidjo\kode\karsan-tracker`.
* Verifiserte alle 24 FRED-serier via fredgraph.csv og FRED API-endepunktet (krever nøkkel). Verifiserte Treasury yield curve og real long term CSV med kolonnenavn.
* Sjekket lisens per FRED-serie. SP500, BAMLH0A0HYM2 og BAMLC0A0CM krever forhåndsgodkjenning og settes til `publish: false`. Yahoo-seriene (MOVE, gull) settes også til `publish: false`. Stooq forkastet: krever JavaScript-verifisering.
* Skrev hentescript, `build_status.py` med kryssjekk FRED mot Treasury, `calc.js` med 15 tester og fixture-filer, siden og workflows.
* Bygde historikk fra 2015 for Treasury. Alle kontrolltall for 9. oktober stemmer (se PROSJEKT.md avsnitt 12). Kryssjekk: 0 avvik.
* Etter ønske fra Frode: nøkkeltall øverst med grønn, rød eller grå boks etter retning siste 30 dager og minigraf.
* Etter ønske fra Frode: regimetracker med fem faser og implikasjoner per fase, merket som ikke investeringsråd.
* Etter ønske fra Frode: seksjoner for Karsan selv (podcaster og omtaler) og nyheter per tema. X ikke dekket (betalt API).
* Etter ønske fra Frode: nyheter vises som 2 til 3 linjers oppsummering med lenke. Oppsummering med Claude API er valgfri (secret `ANTHROPIC_API_KEY`), uten den vises utgiverens beskrivelse og de nyeste overskriftene.
* Testet siden lokalt med lisensbegrensede data for å verifisere S&P-graf, fall fra topp og signalstatus. Dataene ble slettet etterpå.
* Testene kjørt i nettleser med shim (node mangler lokalt): 15 av 15 bestått.
* Installerte Git 2.55.0 og GitHub CLI 2.102.0 med winget. Innlogget som frdmid, token med scope repo og workflow.
* Opprettet offentlig repo https://github.com/frdmid/karsan-tracker, aktiverte Pages med kilde GitHub Actions.
* Første manuelle kjøring av "Oppdater data": 27 serier ok, 5 ikke publisert (lisens), 15 av 15 tester bestått med node 22, data committet av github-actions[bot].
* "Publiser side" startet via workflow_run og publiserte https://frdmid.github.io/karsan-tracker/. Siden laster med alle grafer og tabeller.
* Publiserte et øyeblikksbilde som privat artifact i Claude: https://claude.ai/artifact/ABNKAktVN1XuxWQMmVB7Zj (oppdateres ikke automatisk).
