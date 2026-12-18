<h1 align="center">Awesome AI Product Photo & UGC Ad Prompts</h1>

<p align="center"><strong>29 copy-ready prompts for Amazon and Shopify product photos, social ads and UGC-style creator videos.</strong><br>
Each prompt with a picture made that picture, and lists the model and aspect ratio it ran with, so you can reproduce it or swap in your own product.</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-CC%20BY%204.0-lightgrey" alt="CC BY 4.0"></a>
  <img src="https://img.shields.io/badge/prompts-29-orange" alt="29 prompts">
  <a href="https://github.com/makemidas-ai/skills"><img src="https://img.shields.io/badge/use%20with-Claude%20Code%20%C2%B7%20Codex%20%C2%B7%20Cursor-7c3aed" alt="Use with Claude Code, Codex and Cursor"></a>
</p>

<p align="center"><strong>English</strong> · <a href="README.es.md">Español</a> · <a href="README.pt-BR.md">Português (Brasil)</a></p>

<table>
<tr>
<td width="33%" valign="top"><a href="#white-background-main-image"><img src="images/nano-banana-2-1-serum-main.webp" alt="Serum bottle main image on white" width="100%"></a><br><sub>White-background main image</sub></td>
<td width="33%" valign="top"><a href="#feature-callouts"><img src="images/gpt-image-2-6-flare-earbuds-features.webp" alt="Earbuds case with feature callouts" width="100%"></a><br><sub>Feature callouts</sub></td>
<td width="33%" valign="top"><a href="#promo-ad-with-a-headline"><img src="images/gpt-image-2-6-sunburst-cold-brew-promo.webp" alt="Cold brew promo ad with a headline" width="100%"></a><br><sub>Promo ad with a headline</sub></td>
</tr>
<tr>
<td width="33%" valign="top"><a href="#ugc-style-selfie"><img src="images/flux-3-1-image-ugc-lotion.webp" alt="UGC-style selfie with a lotion bottle" width="100%"></a><br><sub>UGC-style selfie</sub></td>
<td width="33%" valign="top"><a href="#a-matching-product-set-from-one-photo"><img src="images/nano-banana-2-1-tumbler-desk.webp" alt="Tumbler on a desk, one shot of a matching set" width="100%"></a><br><sub>A matching set from one photo</sub></td>
<td width="33%" valign="top"><a href="#ugc-ad-recipe"><img src="images/ugc-ad-mug-v2-still.webp" alt="Presenter holding a travel mug, the still for a talking UGC ad" width="100%"></a><br><sub>Talking UGC ad recipe</sub></td>
</tr>
</table>

All images were generated on [MakeMidas](https://makemidas.com/?utm_source=github&utm_medium=readme&utm_campaign=awesome-product-photo-prompts&utm_content=readme_en) between November and December 2026. Results vary from run to run, and models change over time.

## Contents

- [How these prompts are written](#how-these-prompts-are-written)
- [Run them from your coding agent](#run-them-from-your-coding-agent)
- [Product photos from a prompt alone](#product-photos-from-a-prompt-alone)
- [A matching product set from one photo](#a-matching-product-set-from-one-photo)
- [Scene templates for your own product](#scene-templates-for-your-own-product)
- [UGC ad recipe](#ugc-ad-recipe)
- [Contributing](#contributing)
- [License](#license)

## How these prompts are written

- **Say what must not change first.** When a product photo goes in as a reference, name it ("Image 1 is my product") and list what to keep: shape, proportions, colors, materials, label and logo.
- **Then describe one scene.** Place, surface, props, light direction, lens and mood, in plain words.
- **Give exact text in quotes.** For labels and headlines, write the words exactly as they should appear and keep them short. Small text is where models slip most, so check it every time.
- **Keep a look line for a set.** End every prompt in a set with the same sentence about light, palette and lens, so the shots match.
- **Check every result against the real product** before you publish it, and generate again when a detail is off.

## Run them from your coding agent

With the [MakeMidas skills](https://github.com/makemidas-ai/skills) installed in Claude Code, Codex, Cursor, Gemini CLI or OpenClaw, point the agent at a prompt here and your own product photo:

```text
Use MakeMidas to run the "White-background main image" prompt from github.com/makemidas-ai/awesome-product-photo-prompts with ./serum.png as the product reference. Keep the label exactly as in my photo and show me the price first.
```

Or run one yourself with the [MakeMidas CLI](https://github.com/makemidas-ai/cli). `estimate` prices it for free, and the same options make the image:

```bash
npx @makemidas/cli estimate image "<prompt>" --ref my-product.jpg -m google/gemini-nano-banana-2.1 --aspect 1:1
npx @makemidas/cli image "<prompt>" --ref my-product.jpg -m google/gemini-nano-banana-2.1 --aspect 1:1
```

The **Try this prompt** links below open the same prompt and model in the web generator instead.

## Product photos from a prompt alone

No reference image: the product is described in the prompt (all brands here are made up). Click **Try this prompt** to open it in the generator with the same model.

### White-background main image

<img src="images/nano-banana-2-1-serum-main.webp" alt="An amber glass serum bottle with a black dropper labeled &quot;LUMA SKIN, VITAMIN C SERUM&quot; on a pure white background" width="360">

**Model:** Nano Banana 2.1 · **Aspect ratio:** 1:1 · [Try this prompt](https://makemidas.com/generate?kind=image&model=google%2Fgemini-nano-banana-2.1&prompt=Premium%20Amazon%20main%20image%3A%20a%20single%20amber%20glass%20serum%20bottle%20with%20a%20black%20dropper%20cap%2C%20front%20label%20reading%20exactly%20%22LUMA%20SKIN%22%20and%20below%20it%20%22VITAMIN%20C%20SERUM%22%2C%20standing%20upright%20on%20a%20pure%20white%20%23FFFFFF%20background%2C%20product%20fills%20about%2085%25%20of%20the%20frame%20height%2C%20centered%2C%20a%20soft%20natural%20contact%20shadow%20directly%20beneath.%20Crisp%20studio%20softbox%20light%2C%20true-to-life%20glass%20reflections%2C%20label%20sharp%20and%20perfectly%20readable.%20Only%20these%20words.%20No%20props%2C%20no%20extra%20bottles%2C%20no%20gradient%2C%20no%20border%2C%20no%20watermark.&utm_source=github&utm_medium=readme&utm_campaign=awesome-product-photo-prompts&utm_content=readme_en)

```text
Premium Amazon main image: a single amber glass serum bottle with a black dropper cap, front label reading exactly "LUMA SKIN" and below it "VITAMIN C SERUM", standing upright on a pure white #FFFFFF background, product fills about 85% of the frame height, centered, a soft natural contact shadow directly beneath. Crisp studio softbox light, true-to-life glass reflections, label sharp and perfectly readable. Only these words. No props, no extra bottles, no gradient, no border, no watermark.
```

### Lifestyle scene

<img src="images/seedream-flash-hearth-mug.webp" alt="A hand reaching for a speckled stoneware mug stamped &quot;HEARTH&quot;, full of steaming coffee on an oak counter by a sunny window" width="360">

**Model:** Seedream 5.0 Flash · **Aspect ratio:** 4:5 · [Try this prompt](https://makemidas.com/generate?kind=image&model=bytedance-seed%2Fseedream-5-0-flash&prompt=Lifestyle%20product%20photo%3A%20a%20matte%20speckled%20oatmeal%20stoneware%20mug%20with%20a%20small%20debossed%20word%20%22HEARTH%22%20near%20the%20base%2C%20filled%20with%20black%20coffee%20with%20light%20steam%2C%20on%20a%20pale%20oak%20kitchen%20counter%20by%20a%20window%20in%20early%20morning.%20An%20adult%20hand%20reaches%20in%20from%20the%20right%20and%20lightly%20touches%20the%20handle%2C%20natural%20fingers.%20Soft%20side%20daylight%2C%20warm%20neutral%20palette%2C%20the%20mug%20sharp%20in%20the%20foreground%2C%20the%20kitchen%20softly%20blurred.%20Only%20the%20word%20HEARTH%2C%20no%20other%20text%2C%20no%20extra%20mugs%2C%20no%20watermark.&utm_source=github&utm_medium=readme&utm_campaign=awesome-product-photo-prompts&utm_content=readme_en)

```text
Lifestyle product photo: a matte speckled oatmeal stoneware mug with a small debossed word "HEARTH" near the base, filled with black coffee with light steam, on a pale oak kitchen counter by a window in early morning. An adult hand reaches in from the right and lightly touches the handle, natural fingers. Soft side daylight, warm neutral palette, the mug sharp in the foreground, the kitchen softly blurred. Only the word HEARTH, no other text, no extra mugs, no watermark.
```

### Flat lay

<img src="images/seedream-flash-sunscreen-flatlay.webp" alt="A top-down flat lay of a &quot;SOLA SPF 50&quot; sunscreen tube with tortoiseshell sunglasses, a straw hat, seashells and a striped towel on sand-colored linen" width="360">

**Model:** Seedream 5.0 Flash · **Aspect ratio:** 4:5 · [Try this prompt](https://makemidas.com/generate?kind=image&model=bytedance-seed%2Fseedream-5-0-flash&prompt=Top-down%20flat%20lay%20on%20warm%20sand-colored%20linen%3A%20a%20white%20squeeze%20tube%20of%20sunscreen%20labeled%20exactly%20%22SOLA%20SPF%2050%22%2C%20round%20tortoiseshell%20sunglasses%2C%20a%20small%20woven%20straw%20hat%20brim%20at%20the%20corner%2C%20two%20seashells%20and%20a%20folded%20striped%20towel%2C%20spaced%20loosely%20with%20clean%20gaps%2C%20the%20tube%20as%20the%20clear%20hero%20in%20the%20center.%20Bright%20midday%20sun%20with%20crisp%20short%20shadows%2C%20summer%20e-commerce%20bundle%20photo.%20Label%20readable%2C%20only%20these%20words%2C%20nothing%20overlapping%20the%20tube%2C%20no%20watermark.&utm_source=github&utm_medium=readme&utm_campaign=awesome-product-photo-prompts&utm_content=readme_en)

```text
Top-down flat lay on warm sand-colored linen: a white squeeze tube of sunscreen labeled exactly "SOLA SPF 50", round tortoiseshell sunglasses, a small woven straw hat brim at the corner, two seashells and a folded striped towel, spaced loosely with clean gaps, the tube as the clear hero in the center. Bright midday sun with crisp short shadows, summer e-commerce bundle photo. Label readable, only these words, nothing overlapping the tube, no watermark.
```

### Feature callouts

<img src="images/gpt-image-2-6-flare-earbuds-features.webp" alt="An open white earbuds case on light gray with callouts reading &quot;40H BATTERY&quot;, &quot;IPX5 WATERPROOF&quot; and &quot;1-TAP PAIRING&quot;" width="360">

**Model:** GPT Image 2.6 Flare · **Aspect ratio:** 1:1 · [Try this prompt](https://makemidas.com/generate?kind=image&model=openai%2Fgpt-image-2.6-flare&prompt=Clean%20Amazon%20feature%20image%3A%20a%20glossy%20white%20wireless%20earbuds%20charging%20case%2C%20lid%20open%20with%20both%20earbuds%20inside%2C%20angled%20three-quarter%20view%20on%20a%20very%20light%20gray%20background%2C%20left%20of%20center.%20Three%20thin%20dark%20gray%20callout%20lines%20from%20the%20product%20to%20short%20labels%20on%20the%20right%2C%20in%20a%20clean%20sans-serif%2C%20exactly%3A%20%2240H%20BATTERY%22%2C%20%22IPX5%20WATERPROOF%22%2C%20%221-TAP%20PAIRING%22.%20Small%20minimal%20line%20icons%20next%20to%20each%20label.%20Even%20studio%20light%2C%20sharp%20edges.%20Only%20these%20three%20labels%2C%20no%20logo%2C%20no%20other%20text%2C%20no%20watermark.&utm_source=github&utm_medium=readme&utm_campaign=awesome-product-photo-prompts&utm_content=readme_en)

```text
Clean Amazon feature image: a glossy white wireless earbuds charging case, lid open with both earbuds inside, angled three-quarter view on a very light gray background, left of center. Three thin dark gray callout lines from the product to short labels on the right, in a clean sans-serif, exactly: "40H BATTERY", "IPX5 WATERPROOF", "1-TAP PAIRING". Small minimal line icons next to each label. Even studio light, sharp edges. Only these three labels, no logo, no other text, no watermark.
```

### Promo ad with a headline

<img src="images/gpt-image-2-6-sunburst-cold-brew-promo.webp" alt="A navy &quot;NORTH BREW&quot; cold brew can on crushed ice against burnt orange, under the headline &quot;BUY 2 GET 1 FREE&quot;" width="360">

**Model:** GPT Image 2.6 Sunburst · **Aspect ratio:** 4:5 · [Try this prompt](https://makemidas.com/generate?kind=image&model=openai%2Fgpt-image-2.6-sunburst&prompt=Social%20feed%20promo%20ad%3A%20a%20tall%20matte%20navy%20can%20of%20cold%20brew%20coffee%20labeled%20%22NORTH%20BREW%22%20with%20%22COLD%20BREW%22%20beneath%2C%20condensation%20droplets%2C%20standing%20on%20crushed%20ice%20against%20a%20bold%20burnt-orange%20background%20with%20a%20soft%20shadow.%20Large%20bold%20headline%20at%20the%20top%20reading%20exactly%20%22BUY%202%20GET%201%20FREE%22%2C%20a%20small%20line%20at%20the%20bottom%20reading%20exactly%20%22This%20weekend%20only%22.%20Punchy%2C%20high-contrast%2C%20appetizing%2C%20clean%20layout%20with%20room%20around%20the%20text.%20Only%20these%20words%2C%20no%20extra%20cans%2C%20no%20logos%20of%20real%20brands%2C%20no%20watermark.&utm_source=github&utm_medium=readme&utm_campaign=awesome-product-photo-prompts&utm_content=readme_en)

```text
Social feed promo ad: a tall matte navy can of cold brew coffee labeled "NORTH BREW" with "COLD BREW" beneath, condensation droplets, standing on crushed ice against a bold burnt-orange background with a soft shadow. Large bold headline at the top reading exactly "BUY 2 GET 1 FREE", a small line at the bottom reading exactly "This weekend only". Punchy, high-contrast, appetizing, clean layout with room around the text. Only these words, no extra cans, no logos of real brands, no watermark.
```

### Jewelry close-up

<img src="images/nano-banana-2-1-gold-huggie-v2.webp" alt="A close-up of a chunky gold huggie hoop earring on a woman&#x27;s ear in warm window light" width="360">

**Model:** Nano Banana 2.1 · **Aspect ratio:** 4:5 · [Try this prompt](https://makemidas.com/generate?kind=image&model=google%2Fgemini-nano-banana-2.1&prompt=Jewelry%20e-commerce%20detail%20photo%3A%20a%20close%20crop%20of%20a%20young%20woman%27s%20ear%20and%20jawline%20in%20her%20early%20twenties%2C%20profile%20view%2C%20wearing%20small%20chunky%20polished%20gold%20huggie%20hoop%20earrings%2C%20the%20earring%20is%20the%20main%20subject%20in%20sharp%20focus%2C%20glossy%20dark%20hair%20tucked%20neatly%20behind%20the%20ear.%20Fair%2C%20even%2C%20clear%20and%20smooth%20skin%20with%20a%20soft%20healthy%20glow%2C%20no%20redness%2C%20no%20blemishes.%20Warm%20late-afternoon%20window%20light%2C%20soft%20cream%20background%2C%20shallow%20depth%20of%20field.%20Natural%20ear%20anatomy%2C%20one%20earring%20visible%2C%20no%20text%2C%20no%20watermark.&utm_source=github&utm_medium=readme&utm_campaign=awesome-product-photo-prompts&utm_content=readme_en)

```text
Jewelry e-commerce detail photo: a close crop of a young woman's ear and jawline in her early twenties, profile view, wearing small chunky polished gold huggie hoop earrings, the earring is the main subject in sharp focus, glossy dark hair tucked neatly behind the ear. Fair, even, clear and smooth skin with a soft healthy glow, no redness, no blemishes. Warm late-afternoon window light, soft cream background, shallow depth of field. Natural ear anatomy, one earring visible, no text, no watermark.
```

### UGC-style selfie

<img src="images/flux-3-1-image-ugc-lotion.webp" alt="A smiling woman taking a bathroom selfie while holding an &quot;OAT &amp; HONEY&quot; body lotion bottle by her cheek" width="360">

**Model:** FLUX 3.1 Image · **Aspect ratio:** 9:16 · [Try this prompt](https://makemidas.com/generate?kind=image&model=black-forest-labs%2Fflux-3-1-image&prompt=Casual%20UGC%20selfie%20still%20for%20a%20social%20ad%3A%20a%20fresh-faced%20young%20Latina%20woman%20around%20twenty-two%20with%20long%20loose%20honey-brown%20waves%2C%20wearing%20a%20soft%20blush-pink%20lounge%20tee%2C%20takes%20a%20front-camera%20phone%20selfie%20in%20a%20bright%2C%20tidy%20white%20bathroom%2C%20holding%20a%20white%20pump%20bottle%20of%20body%20lotion%20labeled%20%22OAT%20%26%20HONEY%22%20beside%20her%20cheek%2C%20label%20facing%20the%20camera%2C%20relaxed%20genuine%20smile.%20Fair%2C%20even%2C%20light%20skin%20tone%20with%20no%20redness%20and%20no%20blush%20on%20the%20cheeks%2C%20clear%2C%20smooth%2C%20luminous%20skin%2C%20bare-faced%20and%20fresh%2C%20bright%20eyes.%20Phone-camera%20wide-angle%20look%2C%20bright%20soft%20neutral%20daylight%2C%20photorealistic.%20Label%20readable%2C%20only%20these%20words%2C%20natural%20hands%20with%20five%20fingers%2C%20no%20phone%20visible%20in%20frame%2C%20no%20watermark.&utm_source=github&utm_medium=readme&utm_campaign=awesome-product-photo-prompts&utm_content=readme_en)

```text
Casual UGC selfie still for a social ad: a fresh-faced young Latina woman around twenty-two with long loose honey-brown waves, wearing a soft blush-pink lounge tee, takes a front-camera phone selfie in a bright, tidy white bathroom, holding a white pump bottle of body lotion labeled "OAT & HONEY" beside her cheek, label facing the camera, relaxed genuine smile. Fair, even, light skin tone with no redness and no blush on the cheeks, clear, smooth, luminous skin, bare-faced and fresh, bright eyes. Phone-camera wide-angle look, bright soft neutral daylight, photorealistic. Label readable, only these words, natural hands with five fingers, no phone visible in frame, no watermark.
```

### Holiday gift shot

<img src="images/qwen-image-3-holiday-candle.webp" alt="An &quot;EMBER &amp; PINE&quot; jar candle in an open green gift box with a red ribbon and a &quot;HOLIDAY EDITION&quot; tag, golden lights behind" width="360">

**Model:** Qwen Image 3.0 · **Aspect ratio:** 1:1 · [Try this prompt](https://makemidas.com/generate?kind=image&model=alibaba%2Fqwen-image-3.0&prompt=Holiday%20gift%20product%20photo%3A%20a%20glass%20jar%20candle%20with%20a%20cream%20wax%20top%20and%20a%20small%20kraft%20label%20reading%20exactly%20%22EMBER%20%26%20PINE%22%2C%20sitting%20in%20an%20open%20dark%20green%20gift%20box%20with%20a%20red%20satin%20ribbon%2C%20a%20small%20paper%20tag%20beside%20it%20reading%20exactly%20%22HOLIDAY%20EDITION%22.%20Warm%20golden%20bokeh%20lights%20and%20pine%20sprigs%20in%20the%20background%2C%20cozy%20evening%20light%2C%20a%20soft%20candle%20glow.%20Only%20these%20words%2C%20no%20other%20text%2C%20no%20watermark.&utm_source=github&utm_medium=readme&utm_campaign=awesome-product-photo-prompts&utm_content=readme_en)

```text
Holiday gift product photo: a glass jar candle with a cream wax top and a small kraft label reading exactly "EMBER & PINE", sitting in an open dark green gift box with a red satin ribbon, a small paper tag beside it reading exactly "HOLIDAY EDITION". Warm golden bokeh lights and pine sprigs in the background, cozy evening light, a soft candle glow. Only these words, no other text, no watermark.
```

### Apparel catalog photo

<img src="images/flux-klein-cardigan-catalog.webp" alt="A full-length catalog photo of a model in an oversized cream cable-knit cardigan, white T-shirt, light jeans and white sneakers on light gray" width="360">

**Model:** Flux 3 Klein · **Aspect ratio:** 3:4 · [Try this prompt](https://makemidas.com/generate?kind=image&model=black-forest-labs%2Fflux-3-image-klein&prompt=Apparel%20catalog%20photo%20for%20an%20online%20store%3A%20an%20adult%20model%20stands%20front-facing%2C%20full%20body%2C%20wearing%20an%20oversized%20chunky%20cream%20cable-knit%20cardigan%20over%20a%20white%20T-shirt%2C%20light%20blue%20straight%20jeans%20and%20white%20sneakers%2C%20on%20a%20light%20gray%20seamless%20studio%20background.%20Even%20soft%20studio%20light%2C%20natural%20relaxed%20pose%20with%20arms%20at%20the%20sides%2C%20true%20fabric%20texture%20and%20drape%2C%20the%20garment%20fully%20visible%2C%20head%20to%20toe%20in%20frame.%20Natural%20proportions%2C%20no%20text%2C%20no%20logo%2C%20no%20props%2C%20no%20watermark.&utm_source=github&utm_medium=readme&utm_campaign=awesome-product-photo-prompts&utm_content=readme_en)

```text
Apparel catalog photo for an online store: an adult model stands front-facing, full body, wearing an oversized chunky cream cable-knit cardigan over a white T-shirt, light blue straight jeans and white sneakers, on a light gray seamless studio background. Even soft studio light, natural relaxed pose with arms at the sides, true fabric texture and drape, the garment fully visible, head to toe in frame. Natural proportions, no text, no logo, no props, no watermark.
```

## A matching product set from one photo

Five shots of one tumbler, made from a single plain product photo with Nano Banana 2.1 at 2K, 4:5, 12 credits each. The hero shot came first, with the product photo as the only reference. The other four used two references, the product photo first and the approved hero second, and all five end with the same look line.

| Product photo (input) | Hero shot (output) |
|---|---|
| <img src="images/tumbler-product-photo.webp" alt="The original product photo: a sage green tumbler on a plain white background" width="300"> | <img src="images/nano-banana-2-1-tumbler-hero.webp" alt="A sage green tumbler with a white lid and a wooden base band on a pale oak block against a warm off-white backdrop" width="300"> |

### Hero shot (reference: product photo)

```text
Premium product photo: the tumbler stands slightly below center on a pale oak block against a warm off-white seamless backdrop, generous empty space above it, a soft shadow falling to the right. Image 1 is the exact product: keep its tapered shape and proportions, the matte sage green body, the white lid with its sip hole, and the light wooden base band exactly; add no logo or text. Soft daylight from a large window on the left, pale oak and warm off-white linen, muted sage and cream accents, 50mm lens at f/4, calm, clean and premium.
```

### Desk scene (references: product photo, hero)

<img src="images/nano-banana-2-1-tumbler-desk.webp" alt="The sage tumbler on a light oak desk beside an open notebook and a closed laptop in morning light" width="300">

```text
Lifestyle photo: the tumbler on a light oak desk beside an open notebook and a closed laptop, morning work scene, the tumbler sharp in the foreground and the rest gently soft. Image 1 is the exact product: keep its tapered shape and proportions, the matte sage green body, the white lid with its sip hole, and the light wooden base band exactly; add no logo or text. Image 2 sets the light, palette and surfaces only; take nothing else from it. Soft daylight from a large window on the left, pale oak and warm off-white linen, muted sage and cream accents, 50mm lens at f/4, calm, clean and premium.
```

### In hand on the street (references: product photo, hero)

<img src="images/nano-banana-2-1-tumbler-commute.webp" alt="A hand in a cream knit sleeve holding the sage tumbler on a quiet city street in the morning" width="300">

```text
In-use photo: a hand in a cream knit sleeve holds the tumbler at chest height on a calm city street in the morning, background softly blurred, only the hand and forearm in frame. Image 1 is the exact product: keep its tapered shape and proportions, the matte sage green body, the white lid with its sip hole, and the light wooden base band exactly; add no logo or text. Image 2 sets the light, palette and surfaces only; take nothing else from it. Soft daylight from a large window on the left, pale oak and warm off-white linen, muted sage and cream accents, 50mm lens at f/4, calm, clean and premium.
```

### Detail close-up (references: product photo, hero)

<img src="images/nano-banana-2-1-tumbler-detail.webp" alt="Close-up of the tumbler&#x27;s white lid with drops of condensation, the wooden base band soft behind it" width="300">

```text
Close-up detail photo: the lid and the top of the sage body, and in a soft second plane the wooden base band, a few droplets of condensation on the lid, shallow depth of field. Image 1 is the exact product: keep its tapered shape and proportions, the matte sage green body, the white lid with its sip hole, and the light wooden base band exactly; add no logo or text. Image 2 sets the light, palette and surfaces only; take nothing else from it. Soft daylight from a large window on the left, pale oak and warm off-white linen, muted sage and cream accents, 50mm lens at f/4, calm, clean and premium.
```

### Flat lay (references: product photo, hero)

<img src="images/nano-banana-2-1-tumbler-flatlay.webp" alt="Top-down flat lay of the sage tumbler on its side on off-white linen with coffee beans, a cream napkin and eucalyptus" width="300">

```text
Top-down flat lay on warm off-white linen: the tumbler lying on its side with a few coffee beans, a folded cream napkin and a small sprig of eucalyptus, spaced loosely, soft shadows. Image 1 is the exact product: keep its tapered shape and proportions, the matte sage green body, the white lid with its sip hole, and the light wooden base band exactly; add no logo or text. Image 2 sets the light, palette and surfaces only; take nothing else from it. Soft daylight from a large window on the left, pale oak and warm off-white linen, muted sage and cream accents, 50mm lens at f/4, calm, clean and premium.
```

To make a set like this with your own product, add your photo as a reference in the generator, or see the step-by-step guide on the [AI product photography page](https://makemidas.com/ai-product-photography?utm_source=github&utm_medium=readme&utm_campaign=awesome-product-photo-prompts&utm_content=readme_en).

## Scene templates for your own product

Add a photo of your product as the first reference image, paste a template, and change the scene details to suit the product. The last sentence of each template asks the model to keep the product as it is.

### White background main image

```text
Marketplace main image: the product alone, centered and upright on a pure white #FFFFFF background, filling about 85% of the frame, soft even studio light, a faint natural shadow under it, sharp focus, no props and no text. Image 1 is my product: keep its exact shape, proportions, colors, materials, label and logo; change nothing about the product itself.
```

### Premium studio shot

```text
Premium studio product photo: the product on a pale stone plinth against a warm off-white seamless backdrop, generous empty space above it, soft window light from the left and a gentle shadow to the right, 50mm lens, calm and clean. Image 1 is my product: keep its exact shape, proportions, colors, materials, label and logo; change nothing about the product itself.
```

### Lifestyle on a kitchen counter

```text
Lifestyle photo: the product on a light oak kitchen counter in the morning, a few everyday items softly blurred behind it, sunlight through a window, the product sharp in the foreground, natural and inviting. Image 1 is my product: keep its exact shape, proportions, colors, materials, label and logo; change nothing about the product itself.
```

### In the hand

```text
In-use photo: a hand with clean, natural nails holds the product toward the camera, only the hand and forearm in frame, a soft blurred room behind, natural daylight, shallow depth of field. Image 1 is my product: keep its exact shape, proportions, colors, materials, label and logo; change nothing about the product itself.
```

### Flat lay with props

```text
Top-down flat lay on warm linen: the product with three or four small props that suit it, spaced loosely, soft shadows, muted natural colors, plenty of empty space for text. Image 1 is my product: keep its exact shape, proportions, colors, materials, label and logo; change nothing about the product itself.
```

### Close-up detail

```text
Close-up detail photo of the product's best feature, such as its texture, cap, stitching or finish, very shallow depth of field, soft side light that shows the material. Image 1 is my product: keep its exact shape, proportions, colors, materials, label and logo; change nothing about the product itself.
```

### Luxury dark podium

```text
Luxury display: the product on a dark glossy podium against a deep charcoal backdrop, a thin rim light tracing its edges, a soft reflection below, dramatic and elegant. Image 1 is my product: keep its exact shape, proportions, colors, materials, label and logo; change nothing about the product itself.
```

### Outdoors at golden hour

```text
Outdoor photo: the product resting on a sunlit rock by a calm lake, pine trees softly blurred behind, golden-hour light, fresh and adventurous. Image 1 is my product: keep its exact shape, proportions, colors, materials, label and logo; change nothing about the product itself.
```

### Holiday gift scene

```text
Holiday gift photo: the product beside a wrapped gift box with a satin ribbon, warm fairy lights glowing out of focus behind, pine sprigs on a wooden table, cozy and festive. Image 1 is my product: keep its exact shape, proportions, colors, materials, label and logo; change nothing about the product itself.
```

## UGC ad recipe

A short creator-style ad in three steps: a still of a presenter holding the product, a voiceover, then a lip-synced talking video. This is the example on the [AI UGC video generator page](https://makemidas.com/ai-ugc-video-generator?utm_source=github&utm_medium=readme&utm_campaign=awesome-product-photo-prompts&utm_content=readme_en), where **Use the example** fills in every setting below.

| Presenter | Product | Still (step 1) | Video (step 3) |
|---|---|---|---|
| <img src="images/ugc-example-presenter-v2.jpg" alt="AI presenter portrait" width="160"> | <img src="images/ugc-example-mug.jpg" alt="Sage travel mug product photo" width="160"> | <img src="images/ugc-ad-mug-v2-still.webp" alt="The presenter holding the mug in a kitchen" width="160"> | [<img src="images/ugc-ad-mug-v2-poster.webp" alt="First frame of the UGC ad video" width="160">](https://makemidas.com/ai-ugc-video-generator?utm_source=github&utm_medium=readme&utm_campaign=awesome-product-photo-prompts&utm_content=readme_en) |

**Presenter photo** (Nano Banana 3, 3:4):

```text
Portrait photo of a fresh-faced young Southeast Asian woman around twenty-two with a sleek chin-length black bob, wearing a soft cream knit cardigan over a white tee, looking straight at the camera with a bright, warm smile. Fair, porcelain-light complexion with a soft rosy glow, clear, smooth, luminous skin, light natural makeup, bright eyes. Head and shoulders, bright soft window light, plain light wall behind her, clean and airy, photorealistic, shot on a phone.
```

**Product photo** (Flux 3 Klein, 1:1):

```text
Product photo of a matte sage-green insulated travel mug with a white lid and a small wooden band near the base, standing alone on a plain white background. Front view, soft studio light, sharp focus, e-commerce style, photorealistic.
```

**Step 1, the still** (Flux 3 Klein; references: presenter photo, then product photo):

```text
Casual selfie-style photo for a UGC ad: the person from the first images holds the product from the last image up near their face with one hand and smiles at the camera. Bright, airy kitchen in soft neutral daylight, vertical phone shot. Keep her face exactly as in the first images: fair, even, porcelain skin tone, no pink or red cheeks, no blush, no flushing, clear and fresh. Photorealistic.
```

**Step 2, the voice** (Gemini 3.8 Flash-Lite TTS, voice Kore). Script:

```text
This mug kept my coffee hot all morning. Honestly? Game changer.
```

Delivery note:

```text
Casual and upbeat, like a creator talking to their phone camera
```

**Step 3, the talking video** (Kling AI Avatar 2.0, 720p). Direction:

```text
Talks to the camera like a creator filming a quick product review, small natural head moves, keeps the product in view
```

Cost when it was made (2026-12-13): 5 credits for the still, 1 for 4.5 seconds of voice, 50 for the video, plus 12 and 5 for the presenter and product photos.

## Contributing

Pull requests are welcome: a prompt, the model and aspect ratio you ran it with, and the image it made. Please use made-up brands, and only add people you created with AI or who agreed to it.

## License

Prompts and images in this repository are licensed under [CC BY 4.0](LICENSE). You may use them, including commercially, with credit to this repository.

More examples: [makemidas.com/examples](https://makemidas.com/examples?utm_source=github&utm_medium=readme&utm_campaign=awesome-product-photo-prompts&utm_content=readme_en).
