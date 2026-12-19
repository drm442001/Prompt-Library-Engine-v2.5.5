`TEMPLATE_TEXT` पूर्ण v5.1/13-section स्वरूपात परत ठेवले आहे. **काहीही commit किंवा push केलेले नाही.** खालील diff हा या task सुरू होण्यापूर्वीच्या workspace snapshot विरुद्ध scoped आहे; आधीपासूनचे इतर बदल त्यात मिसळलेले नाहीत.

### Git इतिहासातून पडताळलेली headings

`88526c7` मधील embedded full template आणि `origin/main` मधील `prompt-library-template.md` तपासले. Engine च्या जुन्या embedded template मधील `## CATEGORY BLOCK` आणि `## REFERENCE LINKS` headings जशाच्या तशा ठेवल्या; main reference मधील पर्यायी Blog hierarchy headingने त्या बदललेल्या नाहीत. Full v5.1 मजकूर workspace मधील `prompt-library-template-v5.1.md` वरून घेतला.

जुने `###` headings:
- `### Customize Prompt Rules`
- `### AI Tool Naming Rules`
- `### AI Compatibility Rule`
- `### Search Description Rule`
- `### Resolution Rule`

13 मूळ prompt-section headingsही कायम आहेत: `1 · POST TITLE`, `2 · INTRODUCTION`, `3 · BEFORE IMAGE PROMPT`, `4 · ALT TEXT - THUMBNAIL IMAGE`, `5 · ALT TEXT - BEFORE / AFTER IMAGES`, `6 · PROMPT`, `7 · NEGATIVE PROMPT`, `8 · COMPATIBLE AI TOOLS`, `9 · HOW TO USE THIS PROMPT`, `10 · THUMBNAIL IMAGE GENERATOR PROMPT`, `11 · LABELS (SEO)`, `12 · PERMALINK`, `13 · SEARCH DESCRIPTION`.

### चाचणी निकाल

- Embedded full template: 1 prompt, `v5.0` full-parser tier; सर्व 13 sections सापडले.
- Main branch मधील Pre-Wedding diptych फाइल: **10 prompts**, `compact4`.
- तीन विद्यमान libraries: प्रत्येकी **50 prompts**.
- v5.1 full sample: 1 prompt, full-parser tier.
- Prompt-heading प्रकार—`## Prompt #1`, `## Prompt #1 - Title`, `## [Title]`, plain title आणि `## 1. Title`—BOM, leading spaces, CRLF/LF सह तपासले.
- `node --check`, CRLF-aware whitespace तपासणी उत्तीर्ण.

### पूर्ण scoped diff

```diff
--- Prompt Library Engine v2.5.5.html (before this task)
+++ Prompt Library Engine v2.5.5.html (current)
@@ -444,8 +444,21 @@
     return null;
   }
 
-  var RE_BLOCK = /^##\s*(?:Prompt\b[^\n]*|\[[^\]\n]+\]\s*)$/i;
+  var RE_BLOCK = /^##\s+(?!#)(.+?)\s*$/gm;
   var RE_BRACKET_BLOCK = /^##\s+\[([^\]\n]+)\]\s*$/;
+  function matchBlockHeading(line) {
+    var normalized = String(line == null ? '' : line).replace(/^\uFEFF+/, '').replace(/^\s+/, '');
+    RE_BLOCK.lastIndex = 0;
+    return RE_BLOCK.exec(normalized);
+  }
+  function isPromptBlockStart(lines, index) {
+    var match = matchBlockHeading(lines[index]);
+    if (!match) return false;
+    var title = trim(match[1]);
+    if (/^Prompt\b/i.test(title) || /^\[[^\]\n]+\]$/.test(title)) return true;
+    var found = Object.create(null);
+    for (var i = index + 1; i < lines.length; i++) {
+      if (matchBlockHeading(lines[i])) break;
+      var bold = RE_HEAD_BOLD.exec(lines[i]);
+      var hash = RE_HEAD_HASH.exec(lines[i]);
+      var heading = bold ? bold[1] : hash ? hash[1] : '';
+      var key = heading ? classifyHeading(heading) : null;
+      if (key) found[key] = true;
+    }
+    return Object.keys(found).length >= 2;
+  }
   var RE_NUM = /^##\s*Prompt\s*#?\s*(\d+)/i;
   var RE_H_ANY = /^#{1,6}\s/;
   var RE_HEAD_BOLD = /^\s*(\*\*[^*\n]+\*\*)\s*:?\s*(.*)$/;   /* heading-only (matches v2.4) */
@@ -457,7 +470,7 @@
 
   function isBoundary(line) {
     if (!RE_H_ANY.test(line)) return false;
-    if (RE_BLOCK.test(line)) return true;
+    if (matchBlockHeading(line)) return true;
     var hashes = (/^#+/.exec(line) || [''])[0].length;
     /* H3-H6 unknown headings belong to a prompt's customSections, not its trailer. */
     if (hashes >= 3) return false;
@@ -476,13 +489,13 @@
       if (m) { parsedName = cleanTitle(m[1]) || parsedName; break; }
     }
     var starts = [];
-    for (var j = 0; j < lines.length; j++) if (RE_BLOCK.test(lines[j])) starts.push(j);
+    for (var j = 0; j < lines.length; j++) if (isPromptBlockStart(lines, j)) starts.push(j);
 
     var lib = {
       tier: 'unknown', prompts: [], trailer: '', orphan: '',
       issues: [], parsedName: parsedName, blockCount: starts.length
     };
-    if (!starts.length) { lib.error = 'No prompt blocks found. Use "## Prompt #N" or "## [Prompt Title]".'; return lib; }
+    if (!starts.length) { lib.error = 'No prompt blocks found. Use any "## Title" heading followed by prompt sections.'; return lib; }
 
     for (var b = 0; b < starts.length; b++) {
       var s = starts[b];
@@ -490,7 +503,7 @@
       var e0 = lines.length;
       /* Prompt blocks end at the next prompt or an unknown document-level H1/H2 heading. */
       for (var k = s + 1; k < e; k++) {
-        if (b === starts.length - 1 ? isBoundary(lines[k]) : (k > s && RE_BLOCK.test(lines[k]))) { e = k; break; }
+        if (b === starts.length - 1 ? isBoundary(lines[k]) : (k > s && isPromptBlockStart(lines, k))) { e = k; break; }
       }
       /* ...and at a trailing horizontal rule. In these libraries every in-block rule is a
          block separator, so a rule with no further "## Prompt" block after it always opens the
@@ -503,7 +516,7 @@
         }
         while (e > s && !trim(lines[e - 1])) e--;
       }
-      var prompt = parseBlock(lines[s], lines.slice(s + 1, e), lib.prompts.length);
+      var prompt = parseBlock(String(lines[s]).replace(/^\uFEFF+/, '').replace(/^\s+/, ''), lines.slice(s + 1, e), lib.prompts.length);
       var hasContent = Object.keys(prompt.fields).some(function (key) { return !!trim(prompt.fields[key]); }) ||
         prompt.customSections.some(function (section) { return !!trim(section.text); }) ||
         prompt.unknown.some(function (section) { return !!trim(section.text); });
@@ -1867,6 +1880,8 @@
       if (bracketPrompt) { inPrompt = true; return line; }
       var canonicalPrompt = /^\s*#{2,3}\s+Prompt\s*#?\s*(\d+)\b(.*)$/i.exec(line);
       if (canonicalPrompt) { inPrompt = true; return '## Prompt #' + canonicalPrompt[1] + canonicalPrompt[2]; }
+      var numberedPlainPrompt = /^\s*##\s+\d+\.\s+.+$/.test(line);
+      if (numberedPlainPrompt && !inPrompt) { inPrompt = true; return line; }
       if (recognized) {
         var match = /^\s*#{2,3}\s+(.+?)\s+Prompt\s*(?:#|no\.?\s*)?(\d+)\b(.*)$/i.exec(line);
         if (match) { inPrompt = true; return '## Prompt #' + match[2] + match[3]; }
@@ -3867,7 +3882,7 @@
       el('pasteArea').value = ''; el('pasteName').value = '';
       S.dirty = { library: true, image: true, publisher: true }; render({ force: true, deferPreview: true });
     });
-    el('templateBtn').addEventListener('click', function () { download('prompt-library-template-4-section.md', TEMPLATE_TEXT, 'text/markdown;charset=utf-8'); });
+    el('templateBtn').addEventListener('click', function () { download('prompt-library-template.md', TEMPLATE_TEXT, 'text/markdown;charset=utf-8'); });
     el('sampleBtn').addEventListener('click', function () { addLibrary(SAMPLE, 'v5.0 Sample Library'); S.tab = 'library'; render({ force: true }); });
     el('clearBtn').addEventListener('click', clearAll);
     el('search').addEventListener('input', function () { S.search = el('search').value; S.dirty.library = true; render(); });
@@ -3881,34 +3896,301 @@
   }
 
   var TEMPLATE_TEXT = [
-    "CRITICAL RULE: Do NOT repeat the same variables across prompts. Each prompt must have its own unique, highly specific, and logical variables based on the editing style (e.g., specific lighting, color palettes, fabric textures, cultural elements, or mood).",
-    "",
-    "# [Library Title - e.g., Cinematic Wedding Color Grading Library]",
+    "# MGS PROMPT LIBRARY TEMPLATE v5.1 ENTERPRISE PRODUCTION",
     "",
     "<!-- STRICT AI GENERATOR RULES:",
     "1. VARIABLE RULE: Do NOT repeat the same variables across prompts. Each prompt must have its own unique, highly specific, and logical variables based on the editing style.",
-    "2. CONTEXTUAL VARIETY: Variables must reflect realistic photography parameters (e.g., [COLOR_PALETTE], [LIGHTING_SETUP], [FABRIC_TEXTURE], [CAMERA_LENS]).",
-    "3. CONSISTENCY: Keep exact section names with '### 1 · ...', '### 2 · ...', '### 3 · ...', and '### 4 · ...' for parser compatibility.",
+    "2. CONTEXTUAL VARIETY: Variables must reflect realistic photography parameters.",
+    "3. MULTI-POSE FACE RULE: For any prompt involving multiple poses, panels, or subjects in one frame, all faces must remain 100% identical and consistent across every panel. Use composition-specific variables like [COMPOSITION_LAYOUT], [POSE_1], [POSE_2] instead of generic [SUBJECT].",
+    "4. CONSISTENCY: Keep exact section names for parser compatibility.",
     "-->",
     "",
-    "## [Descriptive Prompt Title - e.g., Royal Sabyasachi Heritage Portrait]",
+    "## HEADER",
+    "Motion Graphics Studio branding: MGS Prompt Library Engine v2.5.5 Enterprise Production",
+    "Mission: Provide 50 high-quality, SEO-ready, Blogger-compatible AI photo editing prompts per category with exact 13-section structure, real texture preservation, and live customization via Step 4 variables.",
+    "Template version: v5.1 (compatible with legacy 9-section, locked 13-section)",
+    "Category information: Use exactly one approved template category per prompt as the first Section 11 label. These template categories are not automatically Blogger top-level categories; verify their mapping to the current Blogger taxonomy before generating a new category library.",
+    "Every prompt must follow these 13 sections. The engine also reads legacy 9-section libraries.",
+    "",
+    "---",
+    "",
+    "# TEMPLATE GUIDE — READ BEFORE WRITING",
+    "",
+    "## CATEGORY SELECTOR",
+    "Choose exactly one approved primary category for each prompt. It MUST be the first label in Section 11.",
+    "Selector rule: exactly one primary category and up to four secondary labels per prompt; maximum five labels total.",
+    "",
+    "## CATEGORY BLOCK",
+    "Restore original category selector:",
+    "Choose exactly one approved primary category for each prompt. It MUST be the first label in Section 11.",
+    "Selector rule: exactly one primary category and up to four secondary labels per prompt; maximum five labels total.",
+    "Include original approved categories (use exactly as written):",
+    "- Photo Retouch",
+    "- Photo Cleaning",
+    "- Color Grading",
+    "- Wedding Edit",
+    "- HD Enhance",
+    "- AI Art",
+    "- Background Removal",
+    "- Portrait Editing",
+    "- Skin Retouch",
+    "- Object Removal",
+    "- Background Replacement",
+    "- Face Cleanup",
+    "",
+    "Blogger taxonomy note: The approved template categories below are not automatically top-level Blogger categories. Verify and document the mapping to the live Blogger category/label taxonomy before generating a new category library; do not silently rename or remove any approved name.",
+    "",
+    "## CATEGORY NAME BLOCK",
+    "Category Name Block — Select one exact approved template category as the primary label for this prompt batch.",
+    "Format: Category: {Exact Category Name}",
+    "Example: Category: Photo Retouch",
+    "Primary label rule: exactly one primary category per prompt; it MUST match the first label in Section 11. Never place multiple primary categories in one prompt.",
+    "Batch rule: One template category per file, 50 prompts per category file. Verify that category’s Blogger taxonomy mapping before generating a new category library.",
+    "",
+    "## REFERENCE LINKS",
+    "Blog link: https://motiongraphicsstudio.blogspot.com/",
+    "Engine reference: Prompt Library Engine v2.5.5 Enterprise Production – https://github.com/drm442001/Test-prompt-library-engine-v2.5.html",
+    "GitHub raw placeholder: https://raw.githubusercontent.com/YOUR_USERNAME/YOUR_REPO/main/YOUR_CATEGORY_PROMPTS.md",
+    "Output filename instructions:",
+    "- Before: {number} {Full Title} Before.jpg (e.g., 1 Professional High-End Skin Retouching Prompt Before.jpg)",
+    "- After: {number} {Full Title} After.jpg",
+    "- Thumb: {number} {Full Title}_cover.jpg (suffix options: _cover.jpg, cover.jpg, -cover.jpg, thumb.jpg, _thumb.jpg, -thumb.jpg)",
+    "- Use exact Before/After suffix for role detection, role detected from filename not upload order",
+    "",
+    "## APPROVED LABELS",
+    "Restore the complete Approved Labels list. No category removed. No labels removed.",
+    "Primary labels (exactly one per prompt; it must be first in Section 11):",
+    "- Photo Retouch, Photo Cleaning, Color Grading, Wedding Edit, HD Enhance, Background Removal, Portrait Editing, Skin Retouch, Object Removal, Background Replacement, Face Cleanup, AI Art",
+    "Secondary labels (SEO, max 4 additional, lowercase slugs):",
+    "- skin-retouch, portrait-editing, blemish-removal, headshot-editing, wedding-editing, color-correction, hd-enhance, background-clean, background-removal, object-removal, ai-prompt, before-after, photoshop-alternative, flux-prompt, firefly-prompt, midjourney-prompt, leonardo-prompt, stable-diffusion-prompt",
+    "Label rules: exactly one primary category first, followed by 0–4 approved secondary SEO labels; maximum 5 total. Secondary labels must be lowercase slugs. Use comma separation with no trailing comma. Never include multiple primary categories in one prompt.",
+    "",
+    "## RULES",
+    "Restore all original rules. Do not remove formatting instructions.",
+    "Rule 1: Every prompt must follow 13 sections in locked order 1-13. Section headings must be exactly **1 · POST TITLE** etc. with bold and middle dot.",
+    "Rule 2: Engine also reads legacy 9-section libraries (backward compatible). Legacy keys: title, before, altBefore, altAfter, prompt, negative, howto, labels, permalink, search.",
+    "Rule 3: Section 1 POST TITLE — SEO title, 50-60 characters, no year suffix, unique per library, no duplicate titles.",
+    "Rule 4: Section 2 INTRODUCTION — 2-3 sentences, 40-60 words TOTAL, no bracket variables, compelling blog opening.",
+    "Rule 5: Section 3 BEFORE IMAGE PROMPT — Show the PROBLEM/RAW state, Aspect Ratio: 3:2, photorealistic, and use the exact case-sensitive [VARIABLE NAME] placeholders declared in Section 9 Step 4 where applicable.",
+    "Rule 6: Section 4 ALT TEXT - THUMBNAIL IMAGE — SEO alt text for 1200x630 thumbnail, max 125 characters, include before after keywords.",
+    "Rule 7: Section 5 ALT TEXT - BEFORE / AFTER IMAGES — Before Image Alt: [describe raw state] / After Image Alt: [describe finished result], each 20-125 chars.",
+    "Rule 8: Section 6 PROMPT — MAIN AI PROMPT, minimum 100 words; every Step 4 variable must appear exactly and case-sensitively in Sections 3 and 6. Section 10 may use variables where needed.",
+    "Rule 9: Section 7 NEGATIVE PROMPT — What to avoid, minimum 30 words, comma separated artifacts like plastic skin, waxy, blurred pores.",
+    "Rule 10: Section 8 COMPATIBLE AI TOOLS — Recommended / Suitable / Limited / Not recommended, engine never invents this list, list 4-7 tools with accurate compatibility.",
+    "Rule 11: Section 9 HOW TO USE THIS PROMPT — Steps 1-6; Step 4 is the single source of truth for variables and uses the canonical format -> [VARIABLE NAME] = value1 / value2 / value3. Include Expected Output, Tips & Variations, and Tool-specific tips.",
+    "Rule 12: Section 10 THUMBNAIL IMAGE GENERATOR PROMPT — Optional, if absent engine shows labelled GENERATED fallback using preset (Premium Dark, Cinematic Gold, Neon Purple, Minimal Clean), 1200x630 spec, must include FIRST attached image = BEFORE and SECOND attached image = AFTER placeholders.",
+    "Rule 13: Section 11 LABELS (SEO) — Exactly one primary category first, followed by up to four approved lowercase-slug secondary labels; max 5 total, comma-separated, no trailing comma.",
+    "Rule 14: Section 12 PERMALINK — lowercase-hyphenated-slug, a-z0-9 and hyphen only, unique per library, no year in slug, 70 chars max.",
+    "Rule 15: Section 13 SEARCH DESCRIPTION — 120-150 characters exactly, no bracket variables or year references, SEO summary with the main benefit.",
+    "Rule 16: Before/After image filenames must contain Before/After suffix, role detected from filename not upload order, support jpg/jpeg/png/webp.",
+    "Rule 17: Thumbnail suffix default _cover.jpg, options: _cover.jpg, cover.jpg, -cover.jpg, thumb.jpg, _thumb.jpg, -thumb.jpg.",
+    "Rule 18: Full Body = Sections 6+7+9 only, Section 3 never included in blog body, ready to paste into Blogger Compose View.",
+    "Rule 19: No HTML markup in prompt text, escape before Blogger, no <script>.",
+    "Rule 20: Do not require or add a publication year in the title, introduction, thumbnail text, permalink, or search description.",
+    "Formatting instructions: Keep ** bold for headings, keep line breaks, keep Aspect Ratio: 3:2 note, keep Before Image Alt: / After Image Alt: prefixes.",
+    "",
+    "## CHECKLIST",
+    "Restore full checklist:",
+    "- [ ] 13 sections present in locked order 1-13 with exact **N · LABEL** headings",
+    "- [ ] Title 50-60 chars, no year suffix, unique per library",
+    "- [ ] Introduction 2-3 sentences 40-60 words, no mandatory year",
+    "- [ ] Before Image Prompt shows PROBLEM/RAW 3:2 aspect ratio with exact [VARIABLE NAME] placeholders",
+    "- [ ] Thumbnail alt max 125 chars includes before after keywords",
+    "- [ ] Before/After alt present 20-125 chars each with Before Image Alt: / After Image Alt: prefixes",
+    "- [ ] Prompt >=100 words contains every exact Step 4 [VARIABLE NAME] token",
+    "- [ ] Negative Prompt >=30 words comma separated artifacts",
+    "- [ ] Compatible AI Tools 4-7 tools with Recommended/Suitable/Limited/Not recommended accurate compatibility no fake",
+    "- [ ] How To Use Step 1-6 with canonical Step 4 format -> [VARIABLE NAME] = values, Expected Output, Tips & Variations",
+    "- [ ] Thumbnail Generator Prompt 1200x630 spec with FIRST attached image = BEFORE and SECOND attached image = AFTER placeholders or leave empty for GENERATED",
+    "- [ ] Exactly one primary label first plus 0-4 approved lowercase-slug secondary labels; max 5 total, comma-separated, no trailing comma",
+    "- [ ] Permalink lowercase-hyphenated-slug unique no year 70 chars max",
+    "- [ ] Search Description 120-150 chars exactly, no year references",
+    "- [ ] Every exact case-sensitive Step 4 variable appears in Sections 3 and 6; Section 10 may use variables where needed",
+    "- [ ] No duplicate titles or permalinks in same library",
+    "- [ ] No HTML markup <script> etc.",
+    "- [ ] Before/After filenames contain Before/After suffix jpg/jpeg/png/webp",
+    "- [ ] Thumbnail suffix valid _cover.jpg etc.",
+    "- [ ] Full Body = S6+S7+S9 only S3 excluded ready for Blogger",
+    "",
+    "## BATCH INSTRUCTIONS",
+    "Restore original Batch Instructions:",
+    "- Generate 50 prompts per category file, numbered Prompt #1 to Prompt #50.",
+    "- Each prompt block starts with ## Prompt #N and contains exact 13 sections.",
+    "- Keep --- separator between prompts for readability.",
+    "- Do not mix categories in one file, one primary category per file.",
+    "- Exactly one primary category must be first in Section 11 for every prompt; never include multiple primary categories.",
+    "- Validate batch import in Prompt Library Engine v2.5.5 – 0 errors before export.",
+    "- Batch naming: {Category}-Prompts.md (e.g., Photo-Retouch-Prompts.md)",
+    "",
+    "## TEMPLATE INSTRUCTIONS",
+    "Restore output instructions and template usage:",
+    "1. Copy this template file and rename to your category, e.g., Photo-Retouch-Prompts.md",
+    "2. Replace Prompt #1 content with your own, keep section headings exactly as **1 · POST TITLE** etc.",
+    "3. Duplicate ## Prompt #N blocks for prompts #2-50, increment number.",
+    "4. Keep --- separator between prompts optional but recommended for readability.",
+    "5. Use exact case-sensitive [VARIABLE NAME] placeholders in Sections 3 and 6 for customization.",
+    "6. Define each variable in Section 9 Step 4 using the canonical format -> [VARIABLE NAME] = value1 / value2 / value3; supported alternative formats remain backward compatible.",
+    "7. Test import in Prompt Library Engine v2.5.5 — Validation Center shows errors/warnings.",
+    "8. Export library HTML and Blog Publisher Full Body only after 0 errors.",
+    "",
+    "## FINAL DELIVERY",
+    "Restore output instructions:",
+    "1. Save file as {Category}-Prompts.md (e.g., Photo-Retouch-Prompts.md)",
+    "2. Ensure file starts with # {Category} Prompts (1-50) and --- separator",
+    "3. Each prompt block starts with ## Prompt #N and contains 13 sections",
+    "4. Test import in Prompt Library Engine v2.5.5 Enterprise Production – Validation Center must show 0 errors",
+    "5. Export library HTML via Download library HTML – verify populated cards no NaN",
+    "6. Export post HTML via Download post HTML – Full Body = Sections 6+7+9 only",
+    "7. Export Universal Card JSON via Download Universal Card JSON – verify 8-field mapping",
+    "8. Generate Before/After images using Section 3 and Section 6 prompts, name with Before/After suffix jpg/jpeg/png/webp",
+    "9. Generate thumbnail using Section 10 prompt + attached Before/After images, use Premium Dark/Cinematic Gold/Neon Purple/Minimal Clean preset",
+    "10. Upload to Blogger: Title → Section 1, Labels → Section 11, Permalink → Section 12, Search Description → Section 13, Body → Full Body (S6+S7+S9), Alt texts → Sections 4 and 5",
+    "",
+    "## HELP TEXT",
+    "How to write good prompts, common mistakes, template usage:",
+    "- Be specific about problem state in Before Image Prompt: lighting, flaws, background, camera.",
+    "- In main Prompt, describe workflow step-by-step, preserve identity, pores, texture, highest practical resolution.",
+    "- Negative Prompt: list plastic skin, waxy, blurred pores, distorted features, watermark.",
+    "- Compatible AI Tools: test each tool, mark Recommended if it keeps texture, Suitable if low denoise, Limited if blunt, Not recommended if re-renders.",
+    "- How To Use: Step 1 high-res export, Step 2 paste prompt low strength, Step 3 3:2 crop, Step 4 customize, Step 5 generate 3-4 variations compare at 100%, Step 6 refine with negative.",
+    "- Labels: exactly one primary category first, then 0-4 approved lowercase-slug secondary labels; max 5 total, comma-separated, no trailing comma.",
+    "- Permalink: mirror title without year, lowercase hyphens.",
+    "- Search Description: compelling 120-150 chars, include main benefit, avoid year references.",
+    "Common mistakes:",
+    "- Title with a year suffix or duplicate titles",
+    "- Introduction >60 words or <40 words",
+    "- Missing [VARIABLE NAME] in Section 6 but declared in Step 4",
+    "- Step 4 missing the canonical -> [VARIABLE NAME] = format or square brackets",
+    "- Labels >5 or primary not first",
+    "- Permalink with uppercase or spaces",
+    "- Search Description <120 or >150 chars",
+    "",
+    "## ADD NEW v2.5 FEATURES ONLY - Append without removing old content",
+    "",
+    "### Customize Prompt Rules",
+    "Customize Prompt — Engine provides live customization panel above Before Image Prompt (LOCKED UI: Section 2 < Customize < Section 3).",
+    "Step 4 variables: Engine parses ONLY Section 9 Step 4 block as source of truth.",
+    "Canonical template format: -> [VARIABLE NAME] = value1 / value2 / value3",
+    "The Engine also supports existing alternative input formats (-, •, other bullet prefixes, and optional backticks) for backward compatibility; -> is the canonical template format.",
+    "[] placeholder rule: Preserve exact, case-sensitive [VARIABLE NAME] tokens in Sections 3 and 6, and Section 10 when needed. Replace every exact occurrence; longest variable name first.",
+    "Custom Value rule: Engine creates dropdown with all values plus Custom Value option, textbox appears only when Custom Value selected, preserves per prompt, Reset to Original clears.",
+    "Bracket variable placeholder is selected by default; replacement starts only after the user chooses a Step 4 value.",
+    "Replacement is exact token match every occurrence in Section 3, Section 6, Section 10.",
+    "Longest variable name replaced first to avoid [SUBJECT] eating [SUBJECT NAME].",
+    "3 consolidated copy buttons: Copy Before Prompt, Copy Prompt + Negative, Copy Thumbnail Prompt. Each copies the current displayed preview.",
+    "Variables only from Section 9 Step 4, not from random bracket text elsewhere.",
+    "Step 4: Customize these variables:",
+    "-> [SUBJECT TYPE] = young woman / male executive / bridal close-up",
+    "-> [FACIAL AREA TO SCULPT] = cheekbones / jawline / forehead",
+    "-> [LIGHTING FEEL] = beauty dish / large softbox / north-facing window",
+    "",
+    "### AI Tool Naming Rules",
+    "Use exact tool names as approved:",
+    "- ChatGPT Images",
+    "- Adobe Firefly",
+    "- Leonardo",
+    "- Flux",
+    "- Midjourney",
+    "- Stable Diffusion",
+    "Format: - {Tool Name} — {Recommended/Suitable/Limited/Not recommended}; {reason}",
+    "Example: ChatGPT Images — Recommended; best fit for instruction-based skin work while rest of frame stays untouched.",
+    "- Adobe Firefly — Recommended; Photo mode keeps texture.",
+    "- Leonardo — Suitable; Canvas inpainting low strength.",
+    "- Flux — Suitable; include only a tested, tool-specific reason and do not state unverified settings.",
+    "- Midjourney — Limited; style raw needs low stylize.",
+    "- Stable Diffusion — Suitable; img2img CFG 7-8 denoise 0.3-0.5.",
+    "Exact naming: ChatGPT Images, Adobe Firefly, Leonardo, Flux, Midjourney, Stable Diffusion.",
+    "",
+    "### AI Compatibility Rule",
+    "AI Compatibility Rule — Accurate compatibility.",
+    "Accurate AI Tool Compatibility: Test each tool, mark Recommended if it keeps texture and identity, Suitable if low denoise inpaint, Limited if blunt, Not recommended if re-renders whole face.",
+    "No fake compatibility: Engine never invents compatibility list, only uses what author declares in Section 8.",
+    "Do not mark all tools as Recommended, be honest about limitations.",
+    "",
+    "### Search Description Rule",
+    "Search Description Rule — 120–150 characters exactly, measured, no bracket variables.",
+    "Do not include publication-year references in titles, thumbnail text, or search descriptions.",
+    "Include main benefit and keywords: e.g., High-end AI skin retouching prompt that removes blemishes and shine while keeping real pores.",
+    "Search Description Rule 120-150 characters, with no year references.",
+    "",
+    "### Resolution Rule",
+    "Resolution Rule — Use \"highest practical resolution supported by selected AI tool.\"",
+    "Highest practical resolution wording: Finish with \"seamless editing at the highest practical resolution supported by selected AI tool and photorealistic natural texture\" or similar.",
+    "Do not claim fixed 8K unless tool supports, use highest practical resolution phrasing.",
+    "Include photorealistic, natural texture, print-ready where appropriate.",
+    "Resolution Rule exact phrase: \"highest practical resolution supported by selected AI tool.\"",
+    "",
+    "---",
+    "",
+    "## Prompt #1",
+    "Category: [Main Category / Sub-Category]",
+    "Description: [Compelling 1-2 sentence visual description]. Usage: Attach 2-3 separate photos OR one composite raw image to AI tool and paste Main Prompt.",
+    "Tags: [style, mood, layout-type (diptych/triptych/composite), occasion]",
+    "Aspect Ratio: [16:9 / 4:5 / 9:16 / 1:1]",
+    "",
+    "**1 · POST TITLE**",
+    "Natural Skin Retouching Prompt for Realistic Portraits",
+    "",
+    "**2 · INTRODUCTION**",
+    "Create polished portrait edits while keeping skin realistic, expressive, and recognizably human. This guided workflow reduces blemishes and uneven shine without erasing pores or changing identity. Use the adjustable choices below to tailor lighting and facial emphasis, then compare variations at full size for a natural, professional finish.",
+    "",
+    "**3 · BEFORE IMAGE PROMPT**",
+    "[A realistic raw SOOC photograph presented as a single image file in [COMPOSITION_LAYOUT: side-by-side diptych / 3-panel horizontal triptych / vertical photo strip / 2x2 contact sheet grid], Panel 1 showing [POSE_1_DESCRIPTION] with [POSE_1_LIGHTING], Panel 2 showing [POSE_2_DESCRIPTION] with [POSE_2_LIGHTING], [OPTIONAL_PANEL_3], same couple same faces same outfits consistent identity across all panels, flat neutral color profile, unretouched authentic skin, natural ambient light, standard DSLR capture, no post-processing.]",
+    "",
+    "**4 · ALT TEXT - THUMBNAIL IMAGE**",
+    "[SEO alt text for 1200x630 thumbnail, max 125 characters]",
+    "",
+    "**5 · ALT TEXT - BEFORE / AFTER IMAGES**",
+    "Before Image Alt: [describe the raw state]",
+    "After Image Alt: [describe the finished result]",
+    "",
+    "**6 · PROMPT**",
+    "[Using all attached reference(s) — EITHER a single multi-panel composite raw image OR 2-3 separate individual photos — preserve all faces 100% identical, match skin tones perfectly across panels, and seamlessly blend into a unified cinematic [FINAL_LAYOUT_STYLE: editorial magazine diptych / luxury album spread / cinematic triptych collage], [UNIQUE_COLOR_PALETTE], [SPECIFIC_LIGHTING_SETUP], captured on 85mm f/1.4 lens aesthetic, shallow depth of field, creamy bokeh, award-winning editorial retouching, rich shadow detail, balanced highlights, authentic film grain, featuring [UNIQUE_STYLING_VARIABLE_1] and [UNIQUE_STYLING_VARIABLE_2].]",
+    "",
+    "**7 · NEGATIVE PROMPT**",
+    "[What to avoid - minimum 30 words. Example: plastic skin, waxy over-smoothed face, blurred pores, airbrushed doll texture, distorted features, fake symmetry, oversaturation, banding, halos, watermark, mismatched faces across panels, different person per panel, inconsistent skin tone, identity shift between frames, duplicated limbs in composite.]",
+    "",
+    "**8 · COMPATIBLE AI TOOLS**",
+    "ChatGPT Images — Recommended; Adobe Firefly — Recommended; Stable Diffusion — Suitable; Midjourney — Limited; Flux — Suitable; Leonardo — Suitable. Replace with author-declared statuses based on tested compatibility; the Engine never invents this list.",
+    "",
+    "**9 · HOW TO USE THIS PROMPT**",
+    "Step 1: Export the source portrait at its highest practical resolution and crop to head-and-shoulders.",
+    "Step 2: Upload into img2img or Generative Edit, paste this prompt, keep edit strength low.",
+    "Step 3: Frame the result at 3:2 landscape.",
+    "Step 4: Customize these variables:",
+    "-> [SUBJECT TYPE] = young woman / male executive / bridal close-up",
+    "-> [FACIAL AREA TO SCULPT] = cheekbones / jawline / forehead",
+    "-> [LIGHTING FEEL] = beauty dish / large softbox / north-facing window",
+    "Step 5: Generate 3-4 variations and compare at 100% zoom.",
+    "Step 6: Refine using the negative prompt if needed.",
+    "",
+    "**Expected Output:**",
+    "→ Even skin tone",
+    "→ Preserved pores",
+    "",
+    "**Tips & Variations:**",
+    "• Natural skin texture",
+    "• Sharp focus",
+    "",
+    "Tool-specific tips:",
+    "• ChatGPT Images: Upload reference + photorealistic high detail",
+    "• Adobe Firefly: Photo content type subtle strength",
+    "• Stable Diffusion: img2img CFG 7-8 denoise 0.3-0.5",
+    "• Midjourney: --ar 3:2 --v 6.0 --style raw",
+    "• Flux: State only a tested, tool-specific workflow; do not invent settings.",
+    "• Leonardo: Canvas inpainting low strength",
+    "",
+    "**10 · THUMBNAIL IMAGE GENERATOR PROMPT**",
+    "[A clean high-impact side-by-side split screen comparison collage. Left side labeled \"BEFORE\" showing the flat unedited raw multi-panel composite capture of [RAW_SUBJECT_STATE]. Right side labeled \"AFTER\" showing the breathtaking cinematic color-graded multi-pose masterpiece of [EDITED_SUBJECT_STATE]. Clean thin vertical separator line in center, professional portfolio showcase, sharp focus, 8k resolution.]",
+    "",
+    "**11 · LABELS (SEO)**",
+    "Photo Retouch, skin-retouch, blemish-removal, portrait-editing, before-after",
+    "",
+    "**12 · PERMALINK**",
+    "professional-high-end-skin-retouching-prompt",
+    "",
+    "**13 · SEARCH DESCRIPTION**",
+    "High-end AI skin retouching prompt that removes blemishes and shine while keeping real pores for a natural, magazine-quality portrait."
   ].join('\n');
 
   /* ---------------- public surface for the test harness ---------------- */
```

અન્ય workspace ફેરફારો અસ્પર્શિત છે; આ HTML ફેરફાર પણ uncommitted છે.