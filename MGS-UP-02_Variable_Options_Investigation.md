# MGS-UP-02 — Variable Options Regression Investigation

**तपासणीचा प्रकार:** Phase 1 — Investigation only  
**स्थिती:** Parser-level तपासणी पूर्ण; Browser regression अजून reproduce/verify केलेली नाही  
**Engine:** `Prompt Library Engine v2.5.5.html` मधील सध्या workspace मध्ये असलेला source  
**Template तुलना:** uploaded मूळ `prompt-library-template-v5.0 (4).md` आणि `prompt-library-template-v5.1.md`  
**Wedding fixture:** repository च्या `main` मधील `Wedding-Edit-Prompts.md`

## कार्यकारी निष्कर्ष

या तपासणीत **v5.1 template किंवा तपासलेल्या Engine parser मधून सर्व variables ना समान options मिळतात असे दिसले नाही**. Engine मधील प्रत्यक्ष `normalizeImportedLibrary`, Step 4 parser आणि options parser वापरून Wedding library parse केली. Prompt #1 आणि Prompt #2 मधील सर्व सहा variables ना त्यांच्या स्वतःच्या अचूक तीन options मिळाले; प्रत्येक variable-name वेगळे आहे आणि options arrays स्वतंत्र आहेत.

मात्र वापरकर्त्याने पाहिलेला browser symptom या workspace मध्ये प्रत्यक्ष reproduce झालेला नाही. उपलब्ध workspace मध्ये Chromium/Chrome/Firefox किंवा Playwright/Puppeteer/jsdom नव्हते. त्यामुळे **Browser/UI runtime PASS सांगितलेला नाही**, आणि symptom चे ठाम, exact production root cause सध्या सिद्ध झालेला नाही. खालील parser तपासणी हा browser test नाही.

## Phase 1 — तपासणीचे निष्कर्ष

### 1. v5.0 आणि v5.1 template तुलना

- मूळ v5.0 मधील Prompt #1 च्या Section 1–13 मजकुरात संरचनात्मक line breaks ऐवजी literal `\\n` sequences होते. मूळ template ला Engine parser मध्ये दिल्यावर Prompt #1 मधील Step 4 variables **शून्य** parse झाले.
- v5.1 Prompt #1 headings/sections-मध्ये Markdown line breaks आहेत. Canonical definitions:
  - `[SUBJECT TYPE]` → `young woman`, `male executive`, `bridal close-up`
  - `[FACIAL AREA TO SCULPT]` → `cheekbones`, `jawline`, `forehead`
  - `[LIGHTING FEEL]` → `beauty dish`, `large softbox`, `north-facing window`
- v5.1 template ला त्याच parser मध्ये दिल्यावर वरची तीन नावे आणि तीन भिन्न options arrays parse झाले. त्यामुळे literal `\\n` दुरुस्तीने Step 4 ओळखणे शक्य झाले; तिने वेगवेगळे options एकत्र केलेले नाहीत.
- Parser v5.1 file ला आंतरिक compatibility tier `v5.0` देतो. हा tier label आहे; स्वतंत्र v5.1 parser mode असल्याचा पुरावा नाही.

### 2. मागितलेली Wedding regression — parser-level test

`Wedding-Edit-Prompts.md` main branch मधून fetch करून `/tmp` मध्ये fixture म्हणून वाचला. Engine source मधून `normalizeImportedLibrary`, `extractStep4`, `parseOptions` आणि संबंधित parser code वेगळे करून Node मध्ये चालवले; Engine/मूळ template फाइल बदलली नाही.

**Prompt #1 — `Professional Bridal Portrait Skin Retouching Prompt`**

| Variable | Parse झालेले options |
|---|---|
| `BRIDE LOOK` | `classic bridal` · `modern minimal` · `reception glam` |
| `EYE DETAIL` | `soft kohl eyes` · `nude eye makeup` · `smoky reception eyes` |
| `LIGHTING MOOD` | `warm tungsten glow` · `soft window light` · `diffused flash` |

**Prompt #2 — `Wedding Couple Photo Natural Glow Enhancement Prompt`**

| Variable | Parse झालेले options |
|---|---|
| `COUPLE OUTFIT` | `red lehenga and sherwani` · `ivory gown and tuxedo` · `pastel saree and kurta` |
| `GLOW FINISH` | `soft golden hour` · `candlelight warm` · `clean studio glow` |
| `BACKDROP TYPE` | `floral stage` · `palace courtyard` · `open garden lawn` |

**Parser test निकाल:** 50 prompts parse झाले; वरच्या प्रत्येक variable साठी नाव/options अपेक्षेशी जुळले; Prompt #1/#2 मध्ये duplicate variable names किंवा परस्पर शेअर झालेली options arrays आढळली नाहीत. हा parser-level निकाल आहे; browser rendering चा PASS नाही.

### 3. मागितलेल्या Engine functions चे code review

| Function / घटक | निरीक्षण |
|---|---|
| `RE_DEF` | `-> [NAME] = values` आणि जुन्या bullet/backtick रूपांना match करू शकणारा definition regex. Wedding मधील `->` definitions प्रत्यक्ष parser test मध्ये स्वीकारल्या. |
| `extractStep4()` | `Step 4` नंतरच्या definition lines गोळा करतो; प्रत्येक नावासाठी स्वतंत्र variable object तयार करतो. नाव case-insensitive पद्धतीने duplicate असल्यास duplicate mark करून दुसरी definition ignore करतो; Wedding च्या सहा नावांत असे duplicate नाही. |
| `hasDefAhead()` | रिकाम्या ओळीवर block बंद करण्यापूर्वी पुढील 3 lines-मध्ये definition आहे का पाहतो. Wedding definitions सलग आहेत; block boundary योग्य राहिली. |
| `parseOptions()` | प्रत्येक variable च्या स्वतःच्या RHS (`hint`) वर `/`, `,`, `or` इत्यादी delimiters वापरून split करतो. तपासलेल्या सहा option lists स्वतंत्र व अचूक आहेत. |
| `analyzeCustomization()` | parse झालेल्या प्रत्येक variable object ला स्वतंत्र occurrence counts देतो; `options` overwrite/copy करून समान बनवणारा code दिसला नाही. |
| `valuesFor()` | `p.custom.vars` मधील नावांवर स्वतंत्र entries तयार करतो; saved values `S.custom[pkey(p)]` आणि variable-name key नुसार merge होतात. हे selected values ठरवते, option lists नाही. |
| `varControlsInner()` | प्रत्येक variable साठी त्याच `v.options` वरून `<option>` markup तयार करतो. `data-var` मध्ये मूळ नाव ठेवतो. Prompt #1/#2 मधील सहा names वेगळे असल्याने sanitized IDs (`BRIDE_LOOK`, `EYE_DETAIL`, इ.) देखील एकमेकांना collide करत नाहीत. |
| `customizePanel()` | selected prompt च्या स्वतःच्या `p.custom.analysis` वर controls बनवतो; Custom Value आणि Reset नियंत्रण ठेवतो. |
| `setVar()` / delegated handlers | values `pkey(p)` आणि exact variable name ने store होतात. बदललेल्या value वर render होतो; options arrays mutate करत नाही. |
| `pkey(p)` / app state | `libId + uid` वापरतो. `S.custom` आणि `S.customMode` app memory मधील prompt-scoped maps आहेत; तपासलेल्या code मध्ये variable options LocalStorage मध्ये persist होत नाहीत. Saved custom value वेगळ्या option arrays शेअर करत नाही. |

या Engine रचनेत सध्याच्या Wedding examples साठी ID किंवा `data-var` collision दिसत नाही. `cardHTML` मध्ये एकावेळी निवडलेल्या prompt चा card render होतो; Prompt #1 आणि #2 चे समान DOM IDs एकत्र render होत नाहीत. Browser प्रत्यक्ष तपासलेला नसल्यामुळे DOM व्यवहाराबाबत हा code-review निष्कर्ष आहे.

### 4. आठ मागितलेल्या शक्यता

1. **Definitions स्वतंत्र parse होतात?** होय—दिलेले Wedding #1/#2 parser test मध्ये स्वतंत्र parse झाले.
2. **नावे duplicate आहेत?** नाही—त्या सहा test names unique आहेत; parserमध्ये duplicate नावाला स्वतंत्र error/badge logic आहे.
3. **Options copy/reuse झाले आहेत?** नाही—parser output मध्ये सहा स्वतंत्र arrays आणि अपेक्षित वेगळे मजकूर दिसले.
4. **v5.1 multiline formatting खराब आहे?** नाही—v5.1 Prompt #1 आणि Wedding fixture मध्ये actual line breaks आहेत; Step 4 definitions ओळखल्या गेल्या.
5. **Literal `\\n` बदलामुळे structure बदलले?** होय, पण योग्य दिशेने: v5.0 Prompt #1 Step 4 parse होत नव्हता; v5.1 मधील actual line breaks मुळे तीन variables parse झाले. समान options निर्माण झाल्याचा पुरावा नाही.
6. **प्रत्येक variable स्वतःची options array राखतो?** होय—parser test मध्ये प्रत्येकाच्या values वेगळ्या आणि arrays वेगळ्या होत्या.
7. **DOM IDs / `data-var` collide होतात?** मागितलेल्या Prompt #1/#2 variablesमध्ये नाहीत. Browser DOM test न झाल्याने actual rendered markup अद्याप पडताळायचा आहे.
8. **Saved custom values share होतात?** तपासलेल्या codeनुसार नाही: values `libId|uid` आणि variable-name key ने scope होतात; त्या options list बदलत नाहीत.
9. **Browser/cache state कारणीभूत आहे?** सिद्ध नाही. App custom state in-memory आहे; stale served HTML/library किंवा जुना tab हा संभाव्य तपासण्याचा मुद्दा आहे, निष्कर्ष नाही.

## Phase 2 — Regression test स्थिती

- **डेटा/Parser regression:** Wedding Prompt #1 व #2 ची सहा option lists Node parser harness मध्ये अपेक्षित values शी जुळल्या.
- **Actual browser regression:** **NOT TESTED**. Browser executable/test runner उपलब्ध नव्हता. Dropdown UI मध्ये options वेगळे दिसतात असा दावा केलेला नाही.
- **Production/cache reproduction:** **NOT TESTED**. वापरकर्त्याच्या browser मधील served file, loaded library contents, cache state किंवा DOM select values उपलब्ध नव्हते.

## Phase 3 — Root-cause अहवाल

1. **Exact root cause:** उपलब्ध पुराव्यावरून actual “सर्व dropdowns समान options दाखवतात” symptom चे exact कारण निश्चित करता येत नाही; browserमध्ये ते reproduce झालेले नाही. Parser-level test उलट सहा वेगळ्या lists देतो.
2. **संबंधित फाइल्स:** `prompt-library-template-v5.1.md`, uploaded मूळ v5.0 file आणि `Prompt Library Engine v2.5.5.html`. Wedding test fixture main मधील `Wedding-Edit-Prompts.md`.
3. **संबंधित भाग:** Template Section 9, Step 4; Engine functions `RE_DEF`, `extractStep4`, `hasDefAhead`, `parseOptions`, `analyzeCustomization`, `valuesFor`, `varControlsInner`, `customizePanel`, delegated handlers आणि `setVar`.
4. **Before/after:** v5.0 Prompt #1 literal escapesमुळे Step 4 definitions parse झाल्या नाहीत. v5.1 मध्ये actual multiline Markdown आणि canonical `-> [VARIABLE NAME] = ...` आहे; आता तीन स्वतंत्र options arrays parse होतात. Wedding Prompt #1/#2 च्या definitions दोन्ही आवृत्त्यांच्या नमुन्यांमध्ये तत्त्वतः स्वतंत्र आहेत आणि वर्तमान parser test मध्ये अपेक्षित arrays मिळाले.
5. **समस्या v5.1 की Engine?** उपलब्ध चाचणीत दोन्हीपैकी कोणतेही समान-option regression कारणीभूत आढळले नाही. v5.1 structural correctionने parsing दुरुस्त केले; समान lists तयार केल्या नाहीत. Browser-level cause अजून अनिर्णित.
6. **मूळ v5.0 behavior जतन?** Step 4 parser behavior आणि supported alternative formats बदललेले दिसत नाहीत. मात्र मूळ templateचा literal-escape Prompt #1 योग्य multiline section parse करत नव्हता; v5.1 ने ती त्रुटी दुरुस्त केली. त्यामुळे “broken structural text अक्षरशः तसेच ठेवले” असे म्हणता येणार नाही.
7. **Unrelated feature:** या तपासणीत variable-options path बाहेरचे feature impact आढळले नाही. Source बदललेला नाही; त्यामुळे regression fix लागू केलेली नाही. Wedding fileच्या taxonomy/labelsमधील स्वतंत्र बाबी options dropdownशी संबंधित नाहीत.

## किमान correction / पुढील तपासणी योजना — मंजुरी आवश्यक

अद्याप कोणताही code correction सुचवून लागू केलेला नाही. आधी actual browserमध्ये symptom reproduce करणे आवश्यक:

1. नवीन browser tab किंवा incognito मध्ये Engine उघडा; जुना tab/cache टाळून app version/hash आणि loaded library filename नोंदवा.
2. Wedding library लोड करून Prompt #1 निवडा. त्या तीन `<select data-action="var">` controlsचे `data-var`, `id`, आणि प्रत्येक selectचे प्रत्यक्ष `option.value` व दिसणारा मजकूर नोंदवा.
3. Prompt #2 साठीही त्याच प्रकारे तीन controls तपासा. Parser output आणि प्रत्यक्ष DOM options यांची तुलना करा.
4. Parser arrays वेगळे असून DOM options सारखे असतील तर rendering/event/cache भागात minimal कारण शोधा. Parser arraysच सारखे असल्यास raw Section 9 Step 4 आणि `p.custom.vars` तपासा.
5. Browser reproduction नंतरच minimal correction सुचवा; variable option strings, 13-section रचना, Custom Value किंवा Reset to Original बदलू नका.

**प्रतीक्षा स्थिती:** मंजुरी मिळेपर्यंत Engine, v5.0 backup, v5.1 template किंवा Wedding fixture बदललेले नाहीत; कोणतीही correction लागू केलेली नाही.
