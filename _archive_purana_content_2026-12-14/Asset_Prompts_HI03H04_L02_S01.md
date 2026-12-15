# Image + GIF + sound prompts — HI03H04_L02_S01 · चित्र देखकर प्रश्नों के उत्तर

1. Har row ek file hai. 'PROMPT' column poora copy karke image tool (Gemini / ChatGPT / Midjourney) mein daalein.
2. Swiftee wali rows (swiftee_detective ...) mein HI03H04_L02_S01/assets/UI/start_mascot.webp reference picture ki tarah saath mein attach karein - taaki Swiftee bilkul wahi rahe.
3. Bani hui file ka naam BILKUL wahi rakhein jo 'File name' mein hai (PNG), aur 'Folder' wale folder mein daalein.
4. Phir _tools/rebuild.sh chalayein: safed background wale sprites ka background apne aap katega, PNG -> WebP, aur lesson / khel mein lag jaayega.
5. Lesson ke scene 16:9 (1600x900). obj_ stickers, landing ki chidiyaan aur khel ke sprites safed (#FFFFFF) background par.
6. Kit ka niyam: kisi bhi tasveer mein PINK rang nahi. Tasveer par koi akshar / likhawat nahi - sirf khel ka naam-sticker. Landing ki takhtiyaan KHAALI (क्या? कौन? कहाँ? क्यों? engine likhega).
7. IS SKILL KA KHAAS NIYAM: bachcha jawaab chitra se dhoondhta hai. Isliye har chitra mein (a) sahi sanket BADA aur saaf ho, (b) galat vikalp wali cheez chitra mein NA ho (har row ke 'Note' mein likha hai kya nahi hona chahiye), (c) tap wale chitron mein har sanket alag jagah par ho. Bana hua chitra 'Note' se milaakar jaanchein.
8. ANIMATIONS: 16 frame, 4x4 grid (upar ki line mein 1-4, phir 5-8 ...). Har frame ki yojana: Animation_Frames_16_HI03H04_L02_S01.xlsx. Animation sawaal ka jawaab nahi dikhaati (jaise G6 mein aam tokri mein nahi jaata).
8b. HAR CHITRA KI GIF + SFX: har scene, har obj_ sticker aur khel ke har chitra ki apni 16-frame animation ('... GIF Animations' tabs) aur apni awaaz ('Scene SFX' tab) hai. Best quality ke liye: chitra 2x size (3200x1800) mein banwaakar daalein - build use 1600x900 kar dega.
9. Pehle yeh banayein: Lesson ke 10 scene (scn_*) + khel ke 7 chitra (scn_g_*); phir puzzle_picture + bg_game_desk + swiftee_detective; phir obj_ stickers, landing, animations, awaazein.
10. 'Abhi' column mein pehle build ka haath se bana placeholder dikhta hai (chaukor) - naya chitra 16:9 hoga.
11. SME ke badlaav (Game_Review.pptx) prompts mein shaamil hain: A1 गुब्बारा, A3 खाना, B1-B3 ke naye vikalp, naya B4 (geela farsh). Strand C / D ka faisla abhi baaki hai - unke chitra wahi hain jo A / B ke, isliye alag chitra nahi chahiye.
12. Awaaz (VO) ki list alag banegi. Yeh file _tools/make_asset_prompts.py se banti hai - row badalni ho to wahan badlein aur phir chalayein.

Ginti: 19 Lesson Images · 4 Landing · 12 Game Art · 2 Game UI · 18 Lesson GIF Animations · 4 Landing GIF Animations · 11 Game GIF Animations · 26 Scene SFX · 8 SFX & Music


## Lesson Images

Lesson ki tasveerein - scene 16:9 (1600x900) poora chitra; obj_ wale chhote stickers (1024x1024, safed background).

### 1. `bg_sky.png` — Guided screens ka halka aasmaan wala background
- **Kahan:** Saari guided screens (G1-G9) - pichhe ka background  ·  **Folder:** `HI03H04_L02_S01/assets/Images/`
- **Size:** 1920x1080 (16:9)  ·  **Background:** Full
- **Note:** विराम चिह्न wala bg_sky bhi seedha copy ho sakta hai - tab yeh row chhod dein.

```
A wide, calm, sunny morning sky backdrop for a children's learning app: a clear soft light-blue sky filling the top three quarters, two or three small fluffy white clouds only near the top-left and top-right corners, a gentle warm sun glow in the top-right corner; along the bottom 15%: soft rolling green meadow hills with a few round trees, small yellow and orange wildflowers, and one or two tiny Indian village houses at the far left and far right edges. The whole CENTRE of the picture must be plain, calm sky with nothing in it - white cards, pictures and sentences are placed on top. Style: bright, friendly flat 2D cartoon background for a children's learning app (age 6-8), clean soft outlines, gentle gradients, warm saturated colours, calm and uncluttered. No pink. No text, no letters, no numbers, no watermark, no logo, no characters. Wide 16:9, 1920x1080, fills the frame edge to edge.
```

### 2. `obj_aankh.png` — Badi dost-jaisi aankh (dekhna)
- **Kahan:** T1 · «देखकर» card - क्या? कौन? कहाँ?  ·  **Folder:** `HI03H04_L02_S01/assets/Images/`
- **Size:** 1024x1024  ·  **Background:** Plain white
- **Note:** T1 ke «देखकर» card par. Safed background apne aap katega.

```
One big friendly cartoon eye, wide open and curious, with a dark-brown iris, a white shine dot and long lashes, inside a round yellow magnifying glass with a wooden handle - the idea of LOOKING carefully. Style: bright, friendly flat 2D cartoon illustration for young Indian children (age 6-8), clean bold dark-brown outlines, soft cel shading with gentle highlights, warm saturated colours, rounded chunky cute shapes, same look as a modern kids' learning-app sticker. No pink anywhere (use red, orange, yellow, purple or tan instead). No text, no letters, no words, no numbers, no watermark, no logo, no border, not photorealistic, not a 3D render. Single object sticker: the whole object in the centre, filling about 75% of the frame, slight 3/4 view, on a plain flat pure white background (#FFFFFF) - it will be cut out automatically - no ground, no shadow, nothing else in the picture. Square 1024x1024.
```

### 3. `obj_soch.png` — Sochta hua bachcha (sochna)
- **Kahan:** T1 · «सोचकर» card - क्यों? आगे क्या होगा?  ·  **Folder:** `HI03H04_L02_S01/assets/Images/`
- **Size:** 1024x1024  ·  **Background:** Plain white
- **Note:** T1 ke «सोचकर» card par. Sochne wala badal khaali rahe.

```
A cute Indian boy, about 8, head and shoulders, finger on his chin, eyes looking up, THINKING; a big empty white thought cloud with three small bubbles above his head (the cloud is empty - no letters, no symbols). Style: bright, friendly flat 2D cartoon illustration for young Indian children (age 6-8), clean bold dark-brown outlines, soft cel shading with gentle highlights, warm saturated colours, rounded chunky cute shapes, same look as a modern kids' learning-app sticker. No pink anywhere (use red, orange, yellow, purple or tan instead). No text, no letters, no words, no numbers, no watermark, no logo, no border, not photorealistic, not a 3D render. Single object sticker: the whole object in the centre, filling about 75% of the frame, slight 3/4 view, on a plain flat pure white background (#FFFFFF) - it will be cut out automatically - no ground, no shadow, nothing else in the picture. Square 1024x1024.
```

### 4. `scn_baarish.png` — Bachcha chhaata lekar baarish mein
- **Kahan:** T2 demo · «बच्चे के हाथ में क्या है?» → छाता · «बाहर कैसा मौसम है?» → बारिश  ·  **Folder:** `HI03H04_L02_S01/assets/Images/`
- **Size:** 1600x900 (16:9)  ·  **Background:** Full scene
- **Note:** Abhi haath se bani chaukor (square) placeholder hai - yeh usko badlegi. Aane ke baad sanket (clue) ki jagah dobara naapi jaayegi.

```
An Indian boy in a yellow raincoat and red gumboots standing on a village street, holding a big open BLUE UMBRELLA high in one hand (the umbrella in the left-centre of the picture); dark grey RAIN CLOUDS in the top-right corner with clearly drawn falling RAIN DROPS everywhere, small puddles with ripples on the ground. The children look 7-9 years old, with big friendly eyes and clear, easy-to-read faces. IMPORTANT for this lesson: every clue named above must be BIG, clearly drawn and easy to spot for a 7-year-old, and nothing else in the picture may suggest a different answer. Style: bright, friendly flat 2D cartoon illustration for young Indian children (age 6-8), clean bold dark-brown outlines, soft cel shading with gentle highlights, warm saturated colours, rounded chunky cute shapes, same look as a modern kids' learning-app sticker. No pink anywhere (use red, orange, yellow, purple or tan instead). No text, no letters, no words, no numbers, no watermark, no logo, no border, not photorealistic, not a 3D render. Composition: a complete little scene that fills the whole WIDE picture edge to edge (no white background, no frame), simple uncluttered background with soft colours so the main subject stands out; the main subject large and in the CENTRE, with nothing important near the edges (the picture is shown with rounded corners). Indian setting, Indian children with dark hair and brown skin, simple Indian clothes. Wide 16:9, 1600x900.
```

### 5. `scn_karela.png` — Bachche ko karela pasand nahi
- **Kahan:** T3 demo · «थाली में क्या है?» → करेला · «बच्चे को करेला कैसा लग रहा है?» → अच्छा नहीं  ·  **Folder:** `HI03H04_L02_S01/assets/Images/`
- **Size:** 1600x900 (16:9)  ·  **Background:** Full scene
- **Note:** Abhi haath se bani chaukor (square) placeholder hai - yeh usko badlegi. Aane ke baad sanket (clue) ki jagah dobara naapi jaayegi.

```
An Indian girl sitting at a low wooden table at home, a steel THALI in front of her (lower centre) with green, bumpy KARELA (bitter gourd) slices clearly visible on it; her FACE (upper centre) is scrunched up in a funny 'yuck' expression, tongue slightly out, one hand pushing the plate away a little. Warm kitchen wall behind. The children look 7-9 years old, with big friendly eyes and clear, easy-to-read faces. IMPORTANT for this lesson: every clue named above must be BIG, clearly drawn and easy to spot for a 7-year-old, and nothing else in the picture may suggest a different answer. Style: bright, friendly flat 2D cartoon illustration for young Indian children (age 6-8), clean bold dark-brown outlines, soft cel shading with gentle highlights, warm saturated colours, rounded chunky cute shapes, same look as a modern kids' learning-app sticker. No pink anywhere (use red, orange, yellow, purple or tan instead). No text, no letters, no words, no numbers, no watermark, no logo, no border, not photorealistic, not a 3D render. Composition: a complete little scene that fills the whole WIDE picture edge to edge (no white background, no frame), simple uncluttered background with soft colours so the main subject stands out; the main subject large and in the CENTRE, with nothing important near the edges (the picture is shown with rounded corners). Indian setting, Indian children with dark hair and brown skin, simple Indian clothes. Wide 16:9, 1600x900.
```

### 6. `scn_janmdin.png` — Janmdin ki taiyaari
- **Kahan:** G1 · «मेज़ पर क्या रखा है?» → केक · G2 · «आज क्या है?» → किसी का जन्मदिन  ·  **Folder:** `HI03H04_L02_S01/assets/Images/`
- **Size:** 1600x900 (16:9)  ·  **Background:** Full scene
- **Note:** G1 ke galat vikalp «किताब» aur «गेंद» - inmein se kuch bhi mez par na ho.

```
A birthday at home: a table with a colourful cloth in the centre, a big round CAKE with lit candles in the middle of the table (the ONLY thing on the table - no book, no ball); colourful balloons, paper streamers and a few wrapped gift boxes around; a smiling boy wearing a party cap standing behind the table, two friends clapping. Do NOT draw any banner with writing. The children look 7-9 years old, with big friendly eyes and clear, easy-to-read faces. IMPORTANT for this lesson: every clue named above must be BIG, clearly drawn and easy to spot for a 7-year-old, and nothing else in the picture may suggest a different answer. Style: bright, friendly flat 2D cartoon illustration for young Indian children (age 6-8), clean bold dark-brown outlines, soft cel shading with gentle highlights, warm saturated colours, rounded chunky cute shapes, same look as a modern kids' learning-app sticker. No pink anywhere (use red, orange, yellow, purple or tan instead). No text, no letters, no words, no numbers, no watermark, no logo, no border, not photorealistic, not a 3D render. Composition: a complete little scene that fills the whole WIDE picture edge to edge (no white background, no frame), simple uncluttered background with soft colours so the main subject stands out; the main subject large and in the CENTRE, with nothing important near the edges (the picture is shown with rounded corners). Indian setting, Indian children with dark hair and brown skin, simple Indian clothes. Wide 16:9, 1600x900.
```

### 7. `scn_beemar.png` — Bimaar bachcha bistar par
- **Kahan:** G3 · «बच्चा बीमार है। सुराग पर टैप कीजिए।»  ·  **Folder:** `HI03H04_L02_S01/assets/Images/`
- **Size:** 1600x900 (16:9)  ·  **Background:** Full scene
- **Note:** Sahi sanket: थर्मामीटर, गीला कपड़ा, दवा. Galat: खिलौना गाड़ी, खिड़की - paanchon alag-alag aur saaf dikhein.

```
A sick Indian boy lying in bed under a blanket, looking tired, a THERMOMETER in his mouth (centre), a folded wet white CLOTH on his forehead (centre-left), a bottle of MEDICINE with a spoon on a small bedside table in the bottom-left corner; a red TOY CAR on the floor in the bottom-right corner and a WINDOW with curtains in the top-right corner (these two are the wrong taps, keep them clear and separate). The children look 7-9 years old, with big friendly eyes and clear, easy-to-read faces. IMPORTANT for this lesson: every clue named above must be BIG, clearly drawn and easy to spot for a 7-year-old, and nothing else in the picture may suggest a different answer. Style: bright, friendly flat 2D cartoon illustration for young Indian children (age 6-8), clean bold dark-brown outlines, soft cel shading with gentle highlights, warm saturated colours, rounded chunky cute shapes, same look as a modern kids' learning-app sticker. No pink anywhere (use red, orange, yellow, purple or tan instead). No text, no letters, no words, no numbers, no watermark, no logo, no border, not photorealistic, not a 3D render. Composition: a complete little scene that fills the whole WIDE picture edge to edge (no white background, no frame), simple uncluttered background with soft colours so the main subject stands out; the main subject large and in the CENTRE, with nothing important near the edges (the picture is shown with rounded corners). Indian setting, Indian children with dark hair and brown skin, simple Indian clothes. Wide 16:9, 1600x900.
```

### 8. `scn_medal.png` — Ladki ko padak mila
- **Kahan:** G4 · «लड़की कैसा महसूस कर रही है?» → खुश  ·  **Folder:** `HI03H04_L02_S01/assets/Images/`
- **Size:** 1600x900 (16:9)  ·  **Background:** Full scene
- **Note:** Abhi haath se bani chaukor (square) placeholder hai - yeh usko badlegi. Aane ke baad sanket (clue) ki jagah dobara naapi jaayegi.

```
School sports day: an Indian girl in a sports T-shirt standing on a small winners' podium, a shiny gold MEDAL on a red ribbon around her neck, a BIG happy smile, both arms raised in joy (her face clearly in the upper centre); friends clapping in the background, small flags on a string. The children look 7-9 years old, with big friendly eyes and clear, easy-to-read faces. IMPORTANT for this lesson: every clue named above must be BIG, clearly drawn and easy to spot for a 7-year-old, and nothing else in the picture may suggest a different answer. Style: bright, friendly flat 2D cartoon illustration for young Indian children (age 6-8), clean bold dark-brown outlines, soft cel shading with gentle highlights, warm saturated colours, rounded chunky cute shapes, same look as a modern kids' learning-app sticker. No pink anywhere (use red, orange, yellow, purple or tan instead). No text, no letters, no words, no numbers, no watermark, no logo, no border, not photorealistic, not a 3D render. Composition: a complete little scene that fills the whole WIDE picture edge to edge (no white background, no frame), simple uncluttered background with soft colours so the main subject stands out; the main subject large and in the CENTRE, with nothing important near the edges (the picture is shown with rounded corners). Indian setting, Indian children with dark hair and brown skin, simple Indian clothes. Wide 16:9, 1600x900.
```

### 9. `scn_icecream.png` — Bachchi ki ice-cream gir gayi
- **Kahan:** G5 · «बच्ची उदास है क्योंकि उसकी ___ गिर गई।» → आइसक्रीम  ·  **Folder:** `HI03H04_L02_S01/assets/Images/`
- **Size:** 1600x900 (16:9)  ·  **Background:** Full scene
- **Note:** Vikalp «किताब» aur «टोपी» chitra mein na hon.

```
An Indian girl in a park looking SAD with a tear on her cheek, holding an EMPTY ice-cream cone; the scoop of orange-vanilla ICE-CREAM has fallen and lies melting on the ground right in front of her feet (centre-bottom). No book and no cap anywhere in the picture. The children look 7-9 years old, with big friendly eyes and clear, easy-to-read faces. IMPORTANT for this lesson: every clue named above must be BIG, clearly drawn and easy to spot for a 7-year-old, and nothing else in the picture may suggest a different answer. Style: bright, friendly flat 2D cartoon illustration for young Indian children (age 6-8), clean bold dark-brown outlines, soft cel shading with gentle highlights, warm saturated colours, rounded chunky cute shapes, same look as a modern kids' learning-app sticker. No pink anywhere (use red, orange, yellow, purple or tan instead). No text, no letters, no words, no numbers, no watermark, no logo, no border, not photorealistic, not a 3D render. Composition: a complete little scene that fills the whole WIDE picture edge to edge (no white background, no frame), simple uncluttered background with soft colours so the main subject stands out; the main subject large and in the CENTRE, with nothing important near the edges (the picture is shown with rounded corners). Indian setting, Indian children with dark hair and brown skin, simple Indian clothes. Wide 16:9, 1600x900.
```

### 10. `scn_aam_ped.png` — Bachcha aam tod raha hai
- **Kahan:** G6 · «बच्चा आगे क्या करेगा?» → आम टोकरी में रखेगा  ·  **Folder:** `HI03H04_L02_S01/assets/Images/`
- **Size:** 1600x900 (16:9)  ·  **Background:** Full scene
- **Note:** Galat vikalp «स्कूल जाएगा» - bastaa ya school chitra mein na ho.

```
An Indian boy under a big MANGO TREE full of yellow-green mangoes, reaching up and holding one ripe mango he has just picked; at his feet (bottom-centre) a woven BASKET already half full of mangoes, clearly drawn. Sunny orchard, no school building, no school bag. The children look 7-9 years old, with big friendly eyes and clear, easy-to-read faces. IMPORTANT for this lesson: every clue named above must be BIG, clearly drawn and easy to spot for a 7-year-old, and nothing else in the picture may suggest a different answer. Style: bright, friendly flat 2D cartoon illustration for young Indian children (age 6-8), clean bold dark-brown outlines, soft cel shading with gentle highlights, warm saturated colours, rounded chunky cute shapes, same look as a modern kids' learning-app sticker. No pink anywhere (use red, orange, yellow, purple or tan instead). No text, no letters, no words, no numbers, no watermark, no logo, no border, not photorealistic, not a 3D render. Composition: a complete little scene that fills the whole WIDE picture edge to edge (no white background, no frame), simple uncluttered background with soft colours so the main subject stands out; the main subject large and in the CENTRE, with nothing important near the edges (the picture is shown with rounded corners). Indian setting, Indian children with dark hair and brown skin, simple Indian clothes. Wide 16:9, 1600x900.
```

### 11. `scn_kichad.png` — Farsh par kichad ke panje
- **Kahan:** G7 · «फ़र्श पर कीचड़ किसने किया?» → कुत्ते ने  ·  **Folder:** `HI03H04_L02_S01/assets/Images/`
- **Size:** 1600x900 (16:9)  ·  **Background:** Full scene
- **Note:** Billi aur bachche ke pair saaf dikhein - sirf kutte ke panje kichad wale.

```
Inside a clean Indian home: a trail of brown MUDDY PAW PRINTS on the light floor (bottom-centre) leading from the open door to a happy brown DOG whose four paws are covered in MUD; a white CAT with clean paws sitting on a chair, and a boy with clean bare feet looking surprised. Make the paw prints clearly dog-sized. The children look 7-9 years old, with big friendly eyes and clear, easy-to-read faces. IMPORTANT for this lesson: every clue named above must be BIG, clearly drawn and easy to spot for a 7-year-old, and nothing else in the picture may suggest a different answer. Style: bright, friendly flat 2D cartoon illustration for young Indian children (age 6-8), clean bold dark-brown outlines, soft cel shading with gentle highlights, warm saturated colours, rounded chunky cute shapes, same look as a modern kids' learning-app sticker. No pink anywhere (use red, orange, yellow, purple or tan instead). No text, no letters, no words, no numbers, no watermark, no logo, no border, not photorealistic, not a 3D render. Composition: a complete little scene that fills the whole WIDE picture edge to edge (no white background, no frame), simple uncluttered background with soft colours so the main subject stands out; the main subject large and in the CENTRE, with nothing important near the edges (the picture is shown with rounded corners). Indian setting, Indian children with dark hair and brown skin, simple Indian clothes. Wide 16:9, 1600x900.
```

### 12. `scn_subah.png` — Subah ka gaon
- **Kahan:** G8 · «अभी सुबह है। सुराग पर टैप कीजिए।»  ·  **Folder:** `HI03H04_L02_S01/assets/Images/`
- **Size:** 1600x900 (16:9)  ·  **Background:** Full scene
- **Note:** Sahi: उगता सूरज, बस्ते वाला बच्चा. Galat: पेड़, कुत्ता.

```
Early morning in a village: the orange SUN RISING over the hills on the right (upper right), soft golden sky; a boy in school uniform with a blue SCHOOL BAG walking on the path (centre-left); a single TREE at the far left edge and a small brown DOG resting near the bottom-right (those two are the wrong taps). The children look 7-9 years old, with big friendly eyes and clear, easy-to-read faces. IMPORTANT for this lesson: every clue named above must be BIG, clearly drawn and easy to spot for a 7-year-old, and nothing else in the picture may suggest a different answer. Style: bright, friendly flat 2D cartoon illustration for young Indian children (age 6-8), clean bold dark-brown outlines, soft cel shading with gentle highlights, warm saturated colours, rounded chunky cute shapes, same look as a modern kids' learning-app sticker. No pink anywhere (use red, orange, yellow, purple or tan instead). No text, no letters, no words, no numbers, no watermark, no logo, no border, not photorealistic, not a 3D render. Composition: a complete little scene that fills the whole WIDE picture edge to edge (no white background, no frame), simple uncluttered background with soft colours so the main subject stands out; the main subject large and in the CENTRE, with nothing important near the edges (the picture is shown with rounded corners). Indian setting, Indian children with dark hair and brown skin, simple Indian clothes. Wide 16:9, 1600x900.
```

### 13. `scn_kisan.png` — Khush kisaan aur achchhi fasal
- **Kahan:** G9 · «किसान खुश है क्योंकि उसकी ___ अच्छी हुई।» → फसल  ·  **Folder:** `HI03H04_L02_S01/assets/Images/`
- **Size:** 1600x900 (16:9)  ·  **Background:** Full scene
- **Note:** Vikalp «गाय» aur «साइकिल» chitra mein na hon.

```
A happy Indian farmer in a white kurta-dhoti and orange turban standing in a big field of tall, golden, heavy WHEAT, holding a bundle of wheat and smiling widely; blue sky. No cow and no bicycle anywhere in the picture. The children look 7-9 years old, with big friendly eyes and clear, easy-to-read faces. IMPORTANT for this lesson: every clue named above must be BIG, clearly drawn and easy to spot for a 7-year-old, and nothing else in the picture may suggest a different answer. Style: bright, friendly flat 2D cartoon illustration for young Indian children (age 6-8), clean bold dark-brown outlines, soft cel shading with gentle highlights, warm saturated colours, rounded chunky cute shapes, same look as a modern kids' learning-app sticker. No pink anywhere (use red, orange, yellow, purple or tan instead). No text, no letters, no words, no numbers, no watermark, no logo, no border, not photorealistic, not a 3D render. Composition: a complete little scene that fills the whole WIDE picture edge to edge (no white background, no frame), simple uncluttered background with soft colours so the main subject stands out; the main subject large and in the CENTRE, with nothing important near the edges (the picture is shown with rounded corners). Indian setting, Indian children with dark hair and brown skin, simple Indian clothes. Wide 16:9, 1600x900.
```

### 14. `obj_kitab.png` — Kitaab
- **Kahan:** G5 · vikalp «किताब»  ·  **Folder:** `HI03H04_L02_S01/assets/Images/`
- **Size:** 1024x1024  ·  **Background:** Plain white
- **Note:** Vaakya poora karne wale tile par dikhega (chhota). Safed background apne aap katega.

```
A closed blue school book with a yellow bookmark ribbon. Style: bright, friendly flat 2D cartoon illustration for young Indian children (age 6-8), clean bold dark-brown outlines, soft cel shading with gentle highlights, warm saturated colours, rounded chunky cute shapes, same look as a modern kids' learning-app sticker. No pink anywhere (use red, orange, yellow, purple or tan instead). No text, no letters, no words, no numbers, no watermark, no logo, no border, not photorealistic, not a 3D render. Single object sticker: the whole object in the centre, filling about 75% of the frame, slight 3/4 view, on a plain flat pure white background (#FFFFFF) - it will be cut out automatically - no ground, no shadow, nothing else in the picture. Square 1024x1024.
```

### 15. `obj_icecream.png` — Ice-cream cone
- **Kahan:** G5 · vikalp «आइसक्रीम» (sahi)  ·  **Folder:** `HI03H04_L02_S01/assets/Images/`
- **Size:** 1024x1024  ·  **Background:** Plain white
- **Note:** Vaakya poora karne wale tile par dikhega (chhota). Safed background apne aap katega.

```
An ice-cream cone with one big round orange-and-vanilla scoop. Style: bright, friendly flat 2D cartoon illustration for young Indian children (age 6-8), clean bold dark-brown outlines, soft cel shading with gentle highlights, warm saturated colours, rounded chunky cute shapes, same look as a modern kids' learning-app sticker. No pink anywhere (use red, orange, yellow, purple or tan instead). No text, no letters, no words, no numbers, no watermark, no logo, no border, not photorealistic, not a 3D render. Single object sticker: the whole object in the centre, filling about 75% of the frame, slight 3/4 view, on a plain flat pure white background (#FFFFFF) - it will be cut out automatically - no ground, no shadow, nothing else in the picture. Square 1024x1024.
```

### 16. `obj_topi.png` — Topi
- **Kahan:** G5 · vikalp «टोपी»  ·  **Folder:** `HI03H04_L02_S01/assets/Images/`
- **Size:** 1024x1024  ·  **Background:** Plain white
- **Note:** Vaakya poora karne wale tile par dikhega (chhota). Safed background apne aap katega.

```
A red-and-yellow children's cap with a peak. Style: bright, friendly flat 2D cartoon illustration for young Indian children (age 6-8), clean bold dark-brown outlines, soft cel shading with gentle highlights, warm saturated colours, rounded chunky cute shapes, same look as a modern kids' learning-app sticker. No pink anywhere (use red, orange, yellow, purple or tan instead). No text, no letters, no words, no numbers, no watermark, no logo, no border, not photorealistic, not a 3D render. Single object sticker: the whole object in the centre, filling about 75% of the frame, slight 3/4 view, on a plain flat pure white background (#FFFFFF) - it will be cut out automatically - no ground, no shadow, nothing else in the picture. Square 1024x1024.
```

### 17. `obj_gaay.png` — Gaay
- **Kahan:** G9 · vikalp «गाय»  ·  **Folder:** `HI03H04_L02_S01/assets/Images/`
- **Size:** 1024x1024  ·  **Background:** Plain white
- **Note:** Vaakya poora karne wale tile par dikhega (chhota). Safed background apne aap katega.

```
A cute white-and-brown Indian cow standing, side view. Style: bright, friendly flat 2D cartoon illustration for young Indian children (age 6-8), clean bold dark-brown outlines, soft cel shading with gentle highlights, warm saturated colours, rounded chunky cute shapes, same look as a modern kids' learning-app sticker. No pink anywhere (use red, orange, yellow, purple or tan instead). No text, no letters, no words, no numbers, no watermark, no logo, no border, not photorealistic, not a 3D render. Single object sticker: the whole object in the centre, filling about 75% of the frame, slight 3/4 view, on a plain flat pure white background (#FFFFFF) - it will be cut out automatically - no ground, no shadow, nothing else in the picture. Square 1024x1024.
```

### 18. `obj_cycle.png` — Cycle
- **Kahan:** G9 · vikalp «साइकिल»  ·  **Folder:** `HI03H04_L02_S01/assets/Images/`
- **Size:** 1024x1024  ·  **Background:** Plain white
- **Note:** Vaakya poora karne wale tile par dikhega (chhota). Safed background apne aap katega.

```
A small red children's bicycle, side view. Style: bright, friendly flat 2D cartoon illustration for young Indian children (age 6-8), clean bold dark-brown outlines, soft cel shading with gentle highlights, warm saturated colours, rounded chunky cute shapes, same look as a modern kids' learning-app sticker. No pink anywhere (use red, orange, yellow, purple or tan instead). No text, no letters, no words, no numbers, no watermark, no logo, no border, not photorealistic, not a 3D render. Single object sticker: the whole object in the centre, filling about 75% of the frame, slight 3/4 view, on a plain flat pure white background (#FFFFFF) - it will be cut out automatically - no ground, no shadow, nothing else in the picture. Square 1024x1024.
```

### 19. `obj_fasal.png` — Fasal (gehun ki baali)
- **Kahan:** G9 · vikalp «फसल» (sahi)  ·  **Folder:** `HI03H04_L02_S01/assets/Images/`
- **Size:** 1024x1024  ·  **Background:** Plain white
- **Note:** Vaakya poora karne wale tile par dikhega (chhota). Safed background apne aap katega.

```
A tied bundle of golden ripe wheat stalks with full heavy ears. Style: bright, friendly flat 2D cartoon illustration for young Indian children (age 6-8), clean bold dark-brown outlines, soft cel shading with gentle highlights, warm saturated colours, rounded chunky cute shapes, same look as a modern kids' learning-app sticker. No pink anywhere (use red, orange, yellow, purple or tan instead). No text, no letters, no words, no numbers, no watermark, no logo, no border, not photorealistic, not a 3D render. Single object sticker: the whole object in the centre, filling about 75% of the frame, slight 3/4 view, on a plain flat pure white background (#FFFFFF) - it will be cut out automatically - no ground, no shadow, nothing else in the picture. Square 1024x1024.
```


## Landing

Pehli screen ki chaar chidiyaan - har ek ke haath mein jaasoos ka lens, neeche khaali takhti (engine likhega क्या? कौन? कहाँ? क्यों?).

### 20. `ld_kya.png` — Turquoise-blue chidiya, haath mein jaasoos ka lens + khaali takhti
- **Kahan:** Landing - क्या?  ·  **Folder:** `HI03H04_L02_S01/assets/Images/`
- **Size:** 1024x1536  ·  **Background:** Plain white
- **Note:** Takhti KHAALI rahe - engine us par «क्या?» khud likhega (AI se Hindi akshar galat bante hain).

```
A cute round turquoise-blue bird with a white belly songbird, smiling, looking through the magnifying glass with one big eye, standing on a short branch; it holds a small round magnifying glass in one wing and a small light-wood board hangs from the branch under it on two strings. The board is completely BLANK (no letters, no symbols). Style: bright, friendly flat 2D cartoon illustration for young Indian children (age 6-8), clean bold dark-brown outlines, soft cel shading with gentle highlights, warm saturated colours, rounded chunky cute shapes, same look as a modern kids' learning-app sticker. No pink anywhere (use red, orange, yellow, purple or tan instead). No text, no letters, no words, no numbers, no watermark, no logo, no border, not photorealistic, not a 3D render. Single character, whole bird and board inside the frame with a margin, plain flat pure white background (#FFFFFF) - it will be cut out - no ground. Portrait 1024x1536.
```

### 21. `ld_kaun.png` — Golden-yellow chidiya, haath mein jaasoos ka lens + khaali takhti
- **Kahan:** Landing - कौन?  ·  **Folder:** `HI03H04_L02_S01/assets/Images/`
- **Size:** 1024x1536  ·  **Background:** Plain white
- **Note:** Takhti KHAALI rahe - engine us par «कौन?» khud likhega (AI se Hindi akshar galat bante hain).

```
A cute round golden-yellow bird with a cream belly songbird, smiling, pointing forward with its wing, standing on a short branch; it holds a small round magnifying glass in one wing and a small light-wood board hangs from the branch under it on two strings. The board is completely BLANK (no letters, no symbols). Style: bright, friendly flat 2D cartoon illustration for young Indian children (age 6-8), clean bold dark-brown outlines, soft cel shading with gentle highlights, warm saturated colours, rounded chunky cute shapes, same look as a modern kids' learning-app sticker. No pink anywhere (use red, orange, yellow, purple or tan instead). No text, no letters, no words, no numbers, no watermark, no logo, no border, not photorealistic, not a 3D render. Single character, whole bird and board inside the frame with a margin, plain flat pure white background (#FFFFFF) - it will be cut out - no ground. Portrait 1024x1536.
```

### 22. `ld_kahan.png` — Leaf-green chidiya, haath mein jaasoos ka lens + khaali takhti
- **Kahan:** Landing - कहाँ?  ·  **Folder:** `HI03H04_L02_S01/assets/Images/`
- **Size:** 1024x1536  ·  **Background:** Plain white
- **Note:** Takhti KHAALI rahe - engine us par «कहाँ?» khud likhega (AI se Hindi akshar galat bante hain).

```
A cute round leaf-green bird with a lemon belly songbird, smiling, shading its eyes with a wing, looking far away, standing on a short branch; it holds a small round magnifying glass in one wing and a small light-wood board hangs from the branch under it on two strings. The board is completely BLANK (no letters, no symbols). Style: bright, friendly flat 2D cartoon illustration for young Indian children (age 6-8), clean bold dark-brown outlines, soft cel shading with gentle highlights, warm saturated colours, rounded chunky cute shapes, same look as a modern kids' learning-app sticker. No pink anywhere (use red, orange, yellow, purple or tan instead). No text, no letters, no words, no numbers, no watermark, no logo, no border, not photorealistic, not a 3D render. Single character, whole bird and board inside the frame with a margin, plain flat pure white background (#FFFFFF) - it will be cut out - no ground. Portrait 1024x1536.
```

### 23. `ld_kyon.png` — Purple chidiya, haath mein jaasoos ka lens + khaali takhti
- **Kahan:** Landing - क्यों?  ·  **Folder:** `HI03H04_L02_S01/assets/Images/`
- **Size:** 1024x1536  ·  **Background:** Plain white
- **Note:** Takhti KHAALI rahe - engine us par «क्यों?» khud likhega (AI se Hindi akshar galat bante hain).

```
A cute round purple bird with a light lilac belly songbird, smiling, tilting its head, one wing on its chin, thinking, standing on a short branch; it holds a small round magnifying glass in one wing and a small light-wood board hangs from the branch under it on two strings. The board is completely BLANK (no letters, no symbols). Style: bright, friendly flat 2D cartoon illustration for young Indian children (age 6-8), clean bold dark-brown outlines, soft cel shading with gentle highlights, warm saturated colours, rounded chunky cute shapes, same look as a modern kids' learning-app sticker. No pink anywhere (use red, orange, yellow, purple or tan instead). No text, no letters, no words, no numbers, no watermark, no logo, no border, not photorealistic, not a 3D render. Single character, whole bird and board inside the frame with a margin, plain flat pure white background (#FFFFFF) - it will be cut out - no ground. Portrait 1024x1536.
```


## Game Art

Puzzle khel «चित्र जासूस» - sawaalon ke 7 chitra (16:9), puzzle ki badi tasveer, background, tray, Swiftee jaasoos.

### 24. `scn_g_patang.png` — Tez hawa mein gubbaara aur patang
- **Kahan:** A1 «बच्चे के हाथ में क्या है?» → गुब्बारा · D1 «तेज़ हवा - सुराग»  ·  **Folder:** `HI03H04_L02_S01/Swiftee_Chitra_Jasoos/assets/Art/`
- **Size:** 1600x900 (16:9)  ·  **Background:** Full scene
- **Note:** SME badlaav (A1): sawaal ab «बच्चे के हाथ में क्या है?», sahi «गुब्बारा» - isliye gubbaara bachche ke haath mein, patang aasmaan mein (haath mein nahi). Chidiya chitra mein na ho (vikalp hai). Khel ke sawaal isi chitra par hain - sanket (clue) bade aur saaf hon. Aane ke baad sanket ki jagah dobara naapi jaayegi.

```
A windy day in a green park: a small Indian boy in the centre-front holding the string of a big RED BALLOON in his hand (the balloon pulled sideways by the wind); high in the sky (upper right) a colourful KITE flying, its string going down out of the picture on the right edge (nobody in the picture holds the kite); a TREE on the left BENDING strongly in the wind with leaves blowing away; a small sun in the top-left corner. No bird. The children look 7-9 years old, with big friendly eyes and clear, easy-to-read faces. IMPORTANT for this lesson: every clue named above must be BIG, clearly drawn and easy to spot for a 7-year-old, and nothing else in the picture may suggest a different answer. Style: bright, friendly flat 2D cartoon illustration for young Indian children (age 6-8), clean bold dark-brown outlines, soft cel shading with gentle highlights, warm saturated colours, rounded chunky cute shapes, same look as a modern kids' learning-app sticker. No pink anywhere (use red, orange, yellow, purple or tan instead). No text, no letters, no words, no numbers, no watermark, no logo, no border, not photorealistic, not a 3D render. Composition: a complete little scene that fills the whole WIDE picture edge to edge (no white background, no frame), simple uncluttered background with soft colours so the main subject stands out; the main subject large and in the CENTRE, with nothing important near the edges (the picture is shown with rounded corners). Indian setting, Indian children with dark hair and brown skin, simple Indian clothes. Wide 16:9, 1600x900.
```

### 25. `scn_g_tuta.png` — Toota phooldaan aur geele panjon wali billi
- **Kahan:** A2 «फ़र्श पर क्या टूटा पड़ा है?» → फूलदान · D2 «फूलदान किसने गिराया?»  ·  **Folder:** `HI03H04_L02_S01/Swiftee_Chitra_Jasoos/assets/Art/`
- **Size:** 1600x900 (16:9)  ·  **Background:** Full scene
- **Note:** Sahi sanket: geele panjon wali billi. Galat: टोकरी में सोता कुत्ता, घड़ी. Khel ke sawaal isi chitra par hain - sanket (clue) bade aur saaf hon. Aane ke baad sanket ki jagah dobara naapi jaayegi.

```
A living room: a blue flower VASE lies BROKEN on the floor in the bottom-centre, pieces, flowers and a puddle of water spread around; a CAT sitting on the table edge (right) with WET PAWS and wet paw prints on the table; a DOG fast asleep in its basket far away in the bottom-left corner; a wall CLOCK in the top-left corner. A book lies closed on a shelf, not broken. The children look 7-9 years old, with big friendly eyes and clear, easy-to-read faces. IMPORTANT for this lesson: every clue named above must be BIG, clearly drawn and easy to spot for a 7-year-old, and nothing else in the picture may suggest a different answer. Style: bright, friendly flat 2D cartoon illustration for young Indian children (age 6-8), clean bold dark-brown outlines, soft cel shading with gentle highlights, warm saturated colours, rounded chunky cute shapes, same look as a modern kids' learning-app sticker. No pink anywhere (use red, orange, yellow, purple or tan instead). No text, no letters, no words, no numbers, no watermark, no logo, no border, not photorealistic, not a 3D render. Composition: a complete little scene that fills the whole WIDE picture edge to edge (no white background, no frame), simple uncluttered background with soft colours so the main subject stands out; the main subject large and in the CENTRE, with nothing important near the edges (the picture is shown with rounded corners). Indian setting, Indian children with dark hair and brown skin, simple Indian clothes. Wide 16:9, 1600x900.
```

### 26. `scn_g_rasoi.png` — Maa rasoi mein khaana bana rahi hai
- **Kahan:** A3 «माँ क्या बना रही है?» → खाना · C1 «आगे क्या होगा?» → सब मिलकर खाना खाएँगे  ·  **Folder:** `HI03H04_L02_S01/Swiftee_Chitra_Jasoos/assets/Art/`
- **Size:** 1600x900 (16:9)  ·  **Background:** Full scene
- **Note:** SME badlaav (A3): sahi vikalp «खाना». Galat vikalp «खिलौना», «पतंग» chitra mein na hon. Khel ke sawaal isi chitra par hain - sanket (clue) bade aur saaf hon. Aane ke baad sanket ki jagah dobara naapi jaayegi.

```
An Indian home kitchen: a mother in a saree standing at the stove on the right, cooking ROTI on a TAWA and a pot of dal with steam rising; on a floor mat in the bottom-left two children sitting with EMPTY steel plates and glasses of water in front of them, waiting happily. No toy and no kite in the picture. The children look 7-9 years old, with big friendly eyes and clear, easy-to-read faces. IMPORTANT for this lesson: every clue named above must be BIG, clearly drawn and easy to spot for a 7-year-old, and nothing else in the picture may suggest a different answer. Style: bright, friendly flat 2D cartoon illustration for young Indian children (age 6-8), clean bold dark-brown outlines, soft cel shading with gentle highlights, warm saturated colours, rounded chunky cute shapes, same look as a modern kids' learning-app sticker. No pink anywhere (use red, orange, yellow, purple or tan instead). No text, no letters, no words, no numbers, no watermark, no logo, no border, not photorealistic, not a 3D render. Composition: a complete little scene that fills the whole WIDE picture edge to edge (no white background, no frame), simple uncluttered background with soft colours so the main subject stands out; the main subject large and in the CENTRE, with nothing important near the edges (the picture is shown with rounded corners). Indian setting, Indian children with dark hair and brown skin, simple Indian clothes. Wide 16:9, 1600x900.
```

### 27. `scn_g_baal.png` — Cycle se giri ladki ka chhila ghutna
- **Kahan:** B1 «लड़की क्यों रो रही है?» → उसे चोट लगी है · D3 «चोट - सुराग»  ·  **Folder:** `HI03H04_L02_S01/Swiftee_Chitra_Jasoos/assets/Art/`
- **Size:** 1600x900 (16:9)  ·  **Background:** Full scene
- **Note:** SME badlaav (B1): vikalp चोट / भूख / नींद - isliye khaana ya bistar chitra mein na ho. Khel ke sawaal isi chitra par hain - sanket (clue) bade aur saaf hon. Aane ke baad sanket ki jagah dobara naapi jaayegi.

```
An Indian girl sitting on a park path CRYING with tears, holding her SCRAPED KNEE (a small red scrape, clearly visible, centre); her bicycle lies FALLEN on its side next to her on the right; a helmet on the ground on the left. Daytime, she does not look sleepy, no food anywhere. The children look 7-9 years old, with big friendly eyes and clear, easy-to-read faces. IMPORTANT for this lesson: every clue named above must be BIG, clearly drawn and easy to spot for a 7-year-old, and nothing else in the picture may suggest a different answer. Style: bright, friendly flat 2D cartoon illustration for young Indian children (age 6-8), clean bold dark-brown outlines, soft cel shading with gentle highlights, warm saturated colours, rounded chunky cute shapes, same look as a modern kids' learning-app sticker. No pink anywhere (use red, orange, yellow, purple or tan instead). No text, no letters, no words, no numbers, no watermark, no logo, no border, not photorealistic, not a 3D render. Composition: a complete little scene that fills the whole WIDE picture edge to edge (no white background, no frame), simple uncluttered background with soft colours so the main subject stands out; the main subject large and in the CENTRE, with nothing important near the edges (the picture is shown with rounded corners). Indian setting, Indian children with dark hair and brown skin, simple Indian clothes. Wide 16:9, 1600x900.
```

### 28. `scn_g_raat.png` — Raat ko jamhaai leta bachcha
- **Kahan:** B2 «बच्चे के बारे में कौन-सी बात सही है?» → उसे नींद आ रही है · C2 «आगे क्या करेगा?» → सो जाएगा  ·  **Folder:** `HI03H04_L02_S01/Swiftee_Chitra_Jasoos/assets/Art/`
- **Size:** 1600x900 (16:9)  ·  **Background:** Full scene
- **Note:** SME badlaav (B2): galat vikalp «गुस्से में है», «पढ़ रहा है» - kitaab chitra mein na ho. Khel ke sawaal isi chitra par hain - sanket (clue) bade aur saaf hon. Aane ke baad sanket ki jagah dobara naapi jaayegi.

```
Night in a child's bedroom: a boy in pyjamas sitting on his bed, giving a BIG YAWN, eyes half closed, one arm stretched up, hugging a teddy bear; through the window the dark sky with the MOON and stars; a soft night lamp. He does NOT look angry, and there is NO book anywhere in the picture. The children look 7-9 years old, with big friendly eyes and clear, easy-to-read faces. IMPORTANT for this lesson: every clue named above must be BIG, clearly drawn and easy to spot for a 7-year-old, and nothing else in the picture may suggest a different answer. Style: bright, friendly flat 2D cartoon illustration for young Indian children (age 6-8), clean bold dark-brown outlines, soft cel shading with gentle highlights, warm saturated colours, rounded chunky cute shapes, same look as a modern kids' learning-app sticker. No pink anywhere (use red, orange, yellow, purple or tan instead). No text, no letters, no words, no numbers, no watermark, no logo, no border, not photorealistic, not a 3D render. Composition: a complete little scene that fills the whole WIDE picture edge to edge (no white background, no frame), simple uncluttered background with soft colours so the main subject stands out; the main subject large and in the CENTRE, with nothing important near the edges (the picture is shown with rounded corners). Indian setting, Indian children with dark hair and brown skin, simple Indian clothes. Wide 16:9, 1600x900.
```

### 29. `scn_g_sardi.png` — Sardi mein aag taapte bachche
- **Kahan:** B3 «बच्चों ने स्वेटर क्यों पहने हैं?» → बहुत ठंड हो रही है · C3 «आग के पास क्या करेंगे?» → हाथ सेंकेंगे  ·  **Folder:** `HI03H04_L02_S01/Swiftee_Chitra_Jasoos/assets/Art/`
- **Size:** 1600x900 (16:9)  ·  **Background:** Full scene
- **Note:** SME badlaav (B3): galat vikalp «धूप», «बरसात» - isliye chitra mein na tez dhoop ho na baarish. Khel ke sawaal isi chitra par hain - sanket (clue) bade aur saaf hon. Aane ke baad sanket ki jagah dobara naapi jaayegi.

```
A cold winter morning in a village: three children in thick woollen SWEATERS, caps and mufflers sitting around a small wood FIRE, holding their hands towards it; white BREATH steam coming from their mouths; bare trees with no leaves, a misty grey-white sky. NO bright sun and NO rain anywhere. The children look 7-9 years old, with big friendly eyes and clear, easy-to-read faces. IMPORTANT for this lesson: every clue named above must be BIG, clearly drawn and easy to spot for a 7-year-old, and nothing else in the picture may suggest a different answer. Style: bright, friendly flat 2D cartoon illustration for young Indian children (age 6-8), clean bold dark-brown outlines, soft cel shading with gentle highlights, warm saturated colours, rounded chunky cute shapes, same look as a modern kids' learning-app sticker. No pink anywhere (use red, orange, yellow, purple or tan instead). No text, no letters, no words, no numbers, no watermark, no logo, no border, not photorealistic, not a 3D render. Composition: a complete little scene that fills the whole WIDE picture edge to edge (no white background, no frame), simple uncluttered background with soft colours so the main subject stands out; the main subject large and in the CENTRE, with nothing important near the edges (the picture is shown with rounded corners). Indian setting, Indian children with dark hair and brown skin, simple Indian clothes. Wide 16:9, 1600x900.
```

### 30. `scn_g_gila_farsh.png` — Geele farsh par daudta bachcha, adhyaapika rok rahi hain
- **Kahan:** B4 (naya, SME) «अध्यापिका बच्चे को क्यों रोक रही होंगी?» → बच्चा गीले फर्श पर फिसल सकता है  ·  **Folder:** `HI03H04_L02_S01/Swiftee_Chitra_Jasoos/assets/Art/`
- **Size:** 1600x900 (16:9)  ·  **Background:** Full scene
- **Note:** SME ne yeh chitra deck mein diya hai (_masters/images/from_sme/scn_g_gila_farsh_SME.png). Use hi le sakte hain - tab sirf 1600x900 mein kaatkar naam badlein; yeh prompt usi ko kit ki shaili mein dobara banane ke liye hai. Khel ke sawaal isi chitra par hain - sanket (clue) bade aur saaf hon. Aane ke baad sanket ki jagah dobara naapi jaayegi.

```
A bright school corridor: a TEACHER in a yellow saree with an ID card on the left, holding up her open palm to say STOP, looking worried; a boy in school uniform with a blue backpack RUNNING towards her from the right; a big shiny PUDDLE OF WATER on the floor between them (bottom-centre), right in front of his feet. His shoes are clean and his books are inside the closed bag. The children look 7-9 years old, with big friendly eyes and clear, easy-to-read faces. IMPORTANT for this lesson: every clue named above must be BIG, clearly drawn and easy to spot for a 7-year-old, and nothing else in the picture may suggest a different answer. Style: bright, friendly flat 2D cartoon illustration for young Indian children (age 6-8), clean bold dark-brown outlines, soft cel shading with gentle highlights, warm saturated colours, rounded chunky cute shapes, same look as a modern kids' learning-app sticker. No pink anywhere (use red, orange, yellow, purple or tan instead). No text, no letters, no words, no numbers, no watermark, no logo, no border, not photorealistic, not a 3D render. Composition: a complete little scene that fills the whole WIDE picture edge to edge (no white background, no frame), simple uncluttered background with soft colours so the main subject stands out; the main subject large and in the CENTRE, with nothing important near the edges (the picture is shown with rounded corners). Indian setting, Indian children with dark hair and brown skin, simple Indian clothes. Wide 16:9, 1600x900.
```

### 31. `puzzle_picture.png` — Gaon ka mela - poori puzzle tasveer
- **Kahan:** Puzzle - 12 tukdon wali badi tasveer (khel ka inaam)  ·  **Folder:** `HI03H04_L02_S01/Swiftee_Chitra_Jasoos/assets/Art/`
- **Size:** 1600x1200 (4:3)  ·  **Background:** Full scene
- **Note:** Code ise 4x3 = 12 jigsaw tukdon mein kaatega - har sahi jawab par ek tukda board par aata hai. Bade khaali hisse (saada aasmaan) na hon.

```
A big, joyful Indian village fair seen from a little above: a giant wheel and a small merry-go-round, stalls with colourful balloons, jalebi and toys, children on swings, a man selling ice-golas, a decorated bullock cart, bunting flags, a big banyan tree, families walking. Lots of small happy details spread EVENLY over the WHOLE picture (every part of the picture is interesting on its own, because it is cut into 12 puzzle pieces, 4 across x 3 down). The children look 7-9 years old, with big friendly eyes and clear, easy-to-read faces. Style: bright, friendly flat 2D cartoon illustration for young Indian children (age 6-8), clean bold dark-brown outlines, soft cel shading with gentle highlights, warm saturated colours, rounded chunky cute shapes, same look as a modern kids' learning-app sticker. No pink anywhere (use red, orange, yellow, purple or tan instead). No text, no letters, no words, no numbers, no watermark, no logo, no border, not photorealistic, not a 3D render. Fills the whole frame edge to edge, 4:3, 1600x1200.
```

### 32. `bg_game_desk.png` — Jaasoos ki mez (background)
- **Kahan:** Khel ki poori screen - pichhe ka background  ·  **Folder:** `HI03H04_L02_S01/Swiftee_Chitra_Jasoos/assets/Art/`
- **Size:** 1920x1080 (16:9)  ·  **Background:** Full

```
A cosy children's detective corner seen from the front: a big warm wooden desk filling the bottom third, on it at the far left a small lamp and a notebook, at the far right a cup of pencils and a little potted plant; a soft light-teal wall with a round window and a cork board with blank paper notes at the top corners. The whole CENTRE must be calm and empty - the picture card, the question and the puzzle board are placed on top. Style: bright, friendly flat 2D cartoon background for a children's learning app (age 6-8), clean soft outlines, gentle gradients, warm saturated colours, calm and uncluttered. No pink. No text, no letters, no numbers, no watermark, no logo, no characters. Wide 16:9, 1920x1080, fills the frame edge to edge.
```

### 33. `puzzle_tray.png` — Lakdi ki khaali puzzle tray
- **Kahan:** Puzzle board - jahan tukde lagte hain  ·  **Folder:** `HI03H04_L02_S01/Swiftee_Chitra_Jasoos/assets/Art/`
- **Size:** 1200x960  ·  **Background:** Plain white
- **Note:** Andar ka 4:3 hissa khaali rahe - tukdon ki lakeerein code banata hai.

```
An empty wooden jigsaw puzzle tray seen straight from the front: a rounded light-wood frame with a slightly darker, recessed flat inside area of exact 4:3 shape (the empty inside is plain light-brown, no piece lines drawn), small brass corner studs. Style: polished 2D mobile puzzle-game art for young children (an ORIGINAL design, not copied from any existing game): bright cheerful colours, clean bold dark outlines, soft cel shading and gentle gradients, chunky toy-like proportions, crisp edges, Indian setting. No pink. No text, no letters, no numbers, no watermark, no logo. Game sprite: the whole object inside the frame with a small margin, on a plain flat pure white background (#FFFFFF) - it will be cut out automatically - no ground, no shadow. 1200x960.
```

### 34. `swiftee_detective.png` — Swiftee jaasoos ke roop mein
- **Kahan:** Khel - kone mein Swiftee (jaasoos)  ·  **Folder:** `HI03H04_L02_S01/Swiftee_Chitra_Jasoos/assets/Art/`
- **Size:** 1024x1024  ·  **Background:** Plain white
- **Note:** start_mascot.webp ko reference ki tarah attach karein.

```
Swiftee, the app's mascot: a cute white baby eagle with big round blue eyes, a small orange beak, a bright yellow hooded jacket with a small smiley badge on the chest, a brown satchel bag across the body and short blue shorts (use the attached Swiftee picture as the reference and keep him exactly the same). Here he is dressed as a little DETECTIVE: a brown checked detective cap on his head, holding a big round magnifying glass up to one eye (the eye looks huge through it), friendly smile, standing, full body. Style: polished 2D mobile puzzle-game art for young children (an ORIGINAL design, not copied from any existing game): bright cheerful colours, clean bold dark outlines, soft cel shading and gentle gradients, chunky toy-like proportions, crisp edges, Indian setting. No pink. No text, no letters, no numbers, no watermark, no logo. Game sprite: the whole object inside the frame with a small margin, on a plain flat pure white background (#FFFFFF) - it will be cut out automatically - no ground, no shadow. Square 1024x1024.
```

### 35. `magnifier.png` — Jaasoos ka lens (icon)
- **Kahan:** Khel - sanket par tap ka nishaan / cursor  ·  **Folder:** `HI03H04_L02_S01/Swiftee_Chitra_Jasoos/assets/Art/`
- **Size:** 512x512  ·  **Background:** Plain white

```
One chunky round magnifying glass with a thick golden rim, a light-blue shiny glass with a white shine stripe and a short wooden handle, tilted 30 degrees. Style: polished 2D mobile puzzle-game art for young children (an ORIGINAL design, not copied from any existing game): bright cheerful colours, clean bold dark outlines, soft cel shading and gentle gradients, chunky toy-like proportions, crisp edges, Indian setting. No pink. No text, no letters, no numbers, no watermark, no logo. Game sprite: the whole object inside the frame with a small margin, on a plain flat pure white background (#FFFFFF) - it will be cut out automatically - no ground, no shadow. Square 512x512.
```


## Game UI

Khel ka naam-sticker aur jeeta hua puzzle tukda.

### 36. `title_sticker.png` — «चित्र जासूस» chamakta 3D sticker
- **Kahan:** Khel ki pehli screen - naam ka sticker  ·  **Folder:** `HI03H04_L02_S01/Swiftee_Chitra_Jasoos/assets/Art/`
- **Size:** 2048x720  ·  **Background:** Plain white
- **Note:** Hindi akshar bilkul sahi hone chahiye - spelling dhyan se jaanchein. Galat bane to code wala naam hi rahega.

```
A glossy, chunky 3D-looking title sticker for a children's game that reads exactly «चित्र जासूस» in bold, rounded Devanagari letters (Hindi, spelled exactly: च ि त ् र  ज ा स ू स), deep-blue letters with a thick white outline and a soft golden glow, a small magnifying glass leaning on the last letter and two jigsaw puzzle pieces peeking from behind. Game sprite: the whole object inside the frame with a small margin, on a plain flat pure white background (#FFFFFF) - it will be cut out automatically - no ground, no shadow. No pink. 2048x720.
```

### 37. `piece_badge.png` — Chamakta puzzle tukda (icon)
- **Kahan:** Khel - jeeta hua tukda (sahi jawab ke baad udta hai)  ·  **Folder:** `HI03H04_L02_S01/Swiftee_Chitra_Jasoos/assets/Art/`
- **Size:** 512x512  ·  **Background:** Plain white
- **Note:** Sahi jawab par yeh board ki taraf udta hai, phir wahan asli tasveer ka tukda ban jaata hai.

```
One single jigsaw puzzle piece (classic shape with two knobs and two holes), glossy golden-yellow with a white shine and three small sparkle stars around it. Style: polished 2D mobile puzzle-game art for young children (an ORIGINAL design, not copied from any existing game): bright cheerful colours, clean bold dark outlines, soft cel shading and gentle gradients, chunky toy-like proportions, crisp edges, Indian setting. No pink. No text, no letters, no numbers, no watermark, no logo. Game sprite: the whole object inside the frame with a small margin, on a plain flat pure white background (#FFFFFF) - it will be cut out automatically - no ground, no shadow. Square 512x512.
```


## Lesson GIF Animations

Lesson ki animations - har ek 16 frame (4x4 sprite sheet), ya GIF / MP4. '_masters/anim/' folder mein. Animation kabhi sawaal ka jawaab NAHI dikhaati (sirf T3 demo mein).

### 38. `scn_baarish_sheet.png` — Baarish girti hai, chhaata halka hilta hai
- **Kahan:** T2 · बारिश - छाता  ·  **Folder:** `_masters/anim/`
- **Size:** 4x4 · frame 800x450 (sheet 3200x1800)  ·  **Background:** Full scene
- **Note:** 10 fps, loop. GIF / MP4 bhi chalega: naam scn_baarish_anim.gif / .mp4.

```
The SAME picture as scn_baarish.png (attach it) - same characters, same place, same colours. Rain FALLS steadily; the boy holds the umbrella and it bobs a little. The animation must NOT show the answer to the question asked on this screen - only small life-like movement; the clues stay where they are in every frame. Frames 1-4: rain drops fall from the cloud in slanted lines. Frames 5-8: drops hit the puddles and make small rings. Frames 9-12: the umbrella tips slightly left, then back. Frames 13-16: rain keeps falling, the rings spread and fade. Style: bright, friendly flat 2D cartoon illustration for young Indian children (age 6-8), clean bold dark-brown outlines, soft cel shading with gentle highlights, warm saturated colours, rounded chunky cute shapes, same look as a modern kids' learning-app sticker. No pink anywhere (use red, orange, yellow, purple or tan instead). No text, no letters, no words, no numbers, no watermark, no logo, no border, not photorealistic, not a 3D render. Every frame is the full scene edge to edge. SPRITE SHEET LAYOUT: 16 equal frames in a 4 x 4 grid - frames 1-4 in the top row left to right, 5-8 in the second row, 9-12 in the third, 13-16 in the bottom row - each frame 800x450 px (whole sheet 3200x1800 px). The camera, the background and the subject's size stay EXACTLY the same in every frame; only the movement described changes, a little more in each frame, so the 16 frames play as one smooth animation. No grid lines, no frame borders, no numbers.
```

### 39. `scn_karela_sheet.png` — Ladki muh banaati hai, thaali door karti hai
- **Kahan:** T3 · करेला - «अच्छा नहीं लग रहा»  ·  **Folder:** `_masters/anim/`
- **Size:** 4x4 · frame 800x450 (sheet 3200x1800)  ·  **Background:** Full scene
- **Note:** Yeh T3 demo hai - yahan jawaab dikhana theek hai (Swiftee khud batata hai). 8 fps, ek baar chalke ruk jaata hai. GIF / MP4 bhi chalega: naam scn_karela_anim.gif / .mp4.

```
The SAME picture as scn_karela.png (attach it) - same characters, same place, same colours. The girl looks at the karela and makes a 'yuck' face, then pushes the plate a little. The animation must NOT show the answer to the question asked on this screen - only small life-like movement; the clues stay where they are in every frame. Frames 1-4: she looks down at the plate, normal face. Frames 5-8: her face scrunches up, eyes squeeze shut. Frames 9-12: tongue out a little, she shakes her head slightly. Frames 13-16: her hand pushes the plate a few centimetres away and stops. Style: bright, friendly flat 2D cartoon illustration for young Indian children (age 6-8), clean bold dark-brown outlines, soft cel shading with gentle highlights, warm saturated colours, rounded chunky cute shapes, same look as a modern kids' learning-app sticker. No pink anywhere (use red, orange, yellow, purple or tan instead). No text, no letters, no words, no numbers, no watermark, no logo, no border, not photorealistic, not a 3D render. Every frame is the full scene edge to edge. SPRITE SHEET LAYOUT: 16 equal frames in a 4 x 4 grid - frames 1-4 in the top row left to right, 5-8 in the second row, 9-12 in the third, 13-16 in the bottom row - each frame 800x450 px (whole sheet 3200x1800 px). The camera, the background and the subject's size stay EXACTLY the same in every frame; only the movement described changes, a little more in each frame, so the 16 frames play as one smooth animation. No grid lines, no frame borders, no numbers.
```

### 40. `scn_janmdin_sheet.png` — Mombattiyaan timtimaati hain, gubbaare hilte hain
- **Kahan:** G1 / G2 · जन्मदिन  ·  **Folder:** `_masters/anim/`
- **Size:** 4x4 · frame 800x450 (sheet 3200x1800)  ·  **Background:** Full scene
- **Note:** 8 fps, loop. GIF / MP4 bhi chalega: naam scn_janmdin_anim.gif / .mp4.

```
The SAME picture as scn_janmdin.png (attach it) - same characters, same place, same colours. The candle flames flicker and the balloons sway; the friends clap. The animation must NOT show the answer to the question asked on this screen - only small life-like movement; the clues stay where they are in every frame. Frames 1-4: candle flames lean left, balloons sway left. Frames 5-8: flames stand up, the friends' hands come together. Frames 9-12: flames lean right, balloons sway right. Frames 13-16: flames stand up, hands apart again. Style: bright, friendly flat 2D cartoon illustration for young Indian children (age 6-8), clean bold dark-brown outlines, soft cel shading with gentle highlights, warm saturated colours, rounded chunky cute shapes, same look as a modern kids' learning-app sticker. No pink anywhere (use red, orange, yellow, purple or tan instead). No text, no letters, no words, no numbers, no watermark, no logo, no border, not photorealistic, not a 3D render. Every frame is the full scene edge to edge. SPRITE SHEET LAYOUT: 16 equal frames in a 4 x 4 grid - frames 1-4 in the top row left to right, 5-8 in the second row, 9-12 in the third, 13-16 in the bottom row - each frame 800x450 px (whole sheet 3200x1800 px). The camera, the background and the subject's size stay EXACTLY the same in every frame; only the movement described changes, a little more in each frame, so the 16 frames play as one smooth animation. No grid lines, no frame borders, no numbers.
```

### 41. `scn_beemar_sheet.png` — Bachcha dheere saans leta hai, aankhein jhapakti hain
- **Kahan:** G3 · बीमार बच्चा  ·  **Folder:** `_masters/anim/`
- **Size:** 4x4 · frame 800x450 (sheet 3200x1800)  ·  **Background:** Full scene
- **Note:** 6 fps, loop. GIF / MP4 bhi chalega: naam scn_beemar_anim.gif / .mp4.

```
The SAME picture as scn_beemar.png (attach it) - same characters, same place, same colours. The sick boy breathes slowly under the blanket and blinks tiredly. The animation must NOT show the answer to the question asked on this screen - only small life-like movement; the clues stay where they are in every frame. Frames 1-4: the blanket rises slowly with a breath. Frames 5-8: the blanket goes down; his eyes half close. Frames 9-12: a slow blink. Frames 13-16: the curtain at the window moves very slightly. Style: bright, friendly flat 2D cartoon illustration for young Indian children (age 6-8), clean bold dark-brown outlines, soft cel shading with gentle highlights, warm saturated colours, rounded chunky cute shapes, same look as a modern kids' learning-app sticker. No pink anywhere (use red, orange, yellow, purple or tan instead). No text, no letters, no words, no numbers, no watermark, no logo, no border, not photorealistic, not a 3D render. Every frame is the full scene edge to edge. SPRITE SHEET LAYOUT: 16 equal frames in a 4 x 4 grid - frames 1-4 in the top row left to right, 5-8 in the second row, 9-12 in the third, 13-16 in the bottom row - each frame 800x450 px (whole sheet 3200x1800 px). The camera, the background and the subject's size stay EXACTLY the same in every frame; only the movement described changes, a little more in each frame, so the 16 frames play as one smooth animation. No grid lines, no frame borders, no numbers.
```

### 42. `scn_medal_sheet.png` — Ladki khushi se uchhalti hai, padak chamakta hai
- **Kahan:** G4 · पदक  ·  **Folder:** `_masters/anim/`
- **Size:** 4x4 · frame 800x450 (sheet 3200x1800)  ·  **Background:** Full scene
- **Note:** 8 fps, loop. GIF / MP4 bhi chalega: naam scn_medal_anim.gif / .mp4.

```
The SAME picture as scn_medal.png (attach it) - same characters, same place, same colours. The girl jumps a little for joy, the medal swings and shines. The animation must NOT show the answer to the question asked on this screen - only small life-like movement; the clues stay where they are in every frame. Frames 1-4: she bends her knees, arms up. Frames 5-8: she hops up, the medal swings out. Frames 9-12: she lands, a shine star twinkles on the medal. Frames 13-16: friends clap, flags flutter. Style: bright, friendly flat 2D cartoon illustration for young Indian children (age 6-8), clean bold dark-brown outlines, soft cel shading with gentle highlights, warm saturated colours, rounded chunky cute shapes, same look as a modern kids' learning-app sticker. No pink anywhere (use red, orange, yellow, purple or tan instead). No text, no letters, no words, no numbers, no watermark, no logo, no border, not photorealistic, not a 3D render. Every frame is the full scene edge to edge. SPRITE SHEET LAYOUT: 16 equal frames in a 4 x 4 grid - frames 1-4 in the top row left to right, 5-8 in the second row, 9-12 in the third, 13-16 in the bottom row - each frame 800x450 px (whole sheet 3200x1800 px). The camera, the background and the subject's size stay EXACTLY the same in every frame; only the movement described changes, a little more in each frame, so the 16 frames play as one smooth animation. No grid lines, no frame borders, no numbers.
```

### 43. `scn_icecream_sheet.png` — Ladki ki aankh se aansu girta hai
- **Kahan:** G5 · आइसक्रीम गिर गई  ·  **Folder:** `_masters/anim/`
- **Size:** 4x4 · frame 800x450 (sheet 3200x1800)  ·  **Background:** Full scene
- **Note:** 8 fps, ek baar chalke ruk jaata hai. GIF / MP4 bhi chalega: naam scn_icecream_anim.gif / .mp4.

```
The SAME picture as scn_icecream.png (attach it) - same characters, same place, same colours. The girl looks down at the fallen ice-cream; a tear rolls down; the scoop melts a little. The animation must NOT show the answer to the question asked on this screen - only small life-like movement; the clues stay where they are in every frame. Frames 1-4: she looks down, lip trembling. Frames 5-8: a tear rolls down her cheek. Frames 9-12: the melting puddle under the scoop grows a little. Frames 13-16: she sniffs, shoulders drop. Style: bright, friendly flat 2D cartoon illustration for young Indian children (age 6-8), clean bold dark-brown outlines, soft cel shading with gentle highlights, warm saturated colours, rounded chunky cute shapes, same look as a modern kids' learning-app sticker. No pink anywhere (use red, orange, yellow, purple or tan instead). No text, no letters, no words, no numbers, no watermark, no logo, no border, not photorealistic, not a 3D render. Every frame is the full scene edge to edge. SPRITE SHEET LAYOUT: 16 equal frames in a 4 x 4 grid - frames 1-4 in the top row left to right, 5-8 in the second row, 9-12 in the third, 13-16 in the bottom row - each frame 800x450 px (whole sheet 3200x1800 px). The camera, the background and the subject's size stay EXACTLY the same in every frame; only the movement described changes, a little more in each frame, so the 16 frames play as one smooth animation. No grid lines, no frame borders, no numbers.
```

### 44. `scn_aam_ped_sheet.png` — Patte hilte hain, bachcha aam ko dekhta hai
- **Kahan:** G6 · आम का पेड़  ·  **Folder:** `_masters/anim/`
- **Size:** 4x4 · frame 800x450 (sheet 3200x1800)  ·  **Background:** Full scene
- **Note:** Bachcha aam ko tokri mein NAHI daalta - woh is sawaal ka jawaab hai. 8 fps, loop. GIF / MP4 bhi chalega: naam scn_aam_ped_anim.gif / .mp4.

```
The SAME picture as scn_aam_ped.png (attach it) - same characters, same place, same colours. Leaves rustle in the breeze; the boy looks at the mango in his hand and smiles. The animation must NOT show the answer to the question asked on this screen - only small life-like movement; the clues stay where they are in every frame. Frames 1-4: leaves sway left. Frames 5-8: the boy turns the mango in his hand, looking at it. Frames 9-12: leaves sway right. Frames 13-16: he smiles; leaves settle. Style: bright, friendly flat 2D cartoon illustration for young Indian children (age 6-8), clean bold dark-brown outlines, soft cel shading with gentle highlights, warm saturated colours, rounded chunky cute shapes, same look as a modern kids' learning-app sticker. No pink anywhere (use red, orange, yellow, purple or tan instead). No text, no letters, no words, no numbers, no watermark, no logo, no border, not photorealistic, not a 3D render. Every frame is the full scene edge to edge. SPRITE SHEET LAYOUT: 16 equal frames in a 4 x 4 grid - frames 1-4 in the top row left to right, 5-8 in the second row, 9-12 in the third, 13-16 in the bottom row - each frame 800x450 px (whole sheet 3200x1800 px). The camera, the background and the subject's size stay EXACTLY the same in every frame; only the movement described changes, a little more in each frame, so the 16 frames play as one smooth animation. No grid lines, no frame borders, no numbers.
```

### 45. `scn_kichad_sheet.png` — Kutta poonchh hilaata hai
- **Kahan:** G7 · कीचड़  ·  **Folder:** `_masters/anim/`
- **Size:** 4x4 · frame 800x450 (sheet 3200x1800)  ·  **Background:** Full scene
- **Note:** Kutta chalta nahi - panjon ke nishaan wahi rahen. 8 fps, loop. GIF / MP4 bhi chalega: naam scn_kichad_anim.gif / .mp4.

```
The SAME picture as scn_kichad.png (attach it) - same characters, same place, same colours. The muddy dog wags its tail happily; the cat blinks on the chair. The animation must NOT show the answer to the question asked on this screen - only small life-like movement; the clues stay where they are in every frame. Frames 1-4: tail to the left, tongue out. Frames 5-8: tail to the right. Frames 9-12: tail left again, the cat blinks. Frames 13-16: tail right, the dog tilts its head. Style: bright, friendly flat 2D cartoon illustration for young Indian children (age 6-8), clean bold dark-brown outlines, soft cel shading with gentle highlights, warm saturated colours, rounded chunky cute shapes, same look as a modern kids' learning-app sticker. No pink anywhere (use red, orange, yellow, purple or tan instead). No text, no letters, no words, no numbers, no watermark, no logo, no border, not photorealistic, not a 3D render. Every frame is the full scene edge to edge. SPRITE SHEET LAYOUT: 16 equal frames in a 4 x 4 grid - frames 1-4 in the top row left to right, 5-8 in the second row, 9-12 in the third, 13-16 in the bottom row - each frame 800x450 px (whole sheet 3200x1800 px). The camera, the background and the subject's size stay EXACTLY the same in every frame; only the movement described changes, a little more in each frame, so the 16 frames play as one smooth animation. No grid lines, no frame borders, no numbers.
```

### 46. `scn_subah_sheet.png` — Sooraj pahaadi ke peeche se ugta hai
- **Kahan:** G8 · सुबह  ·  **Folder:** `_masters/anim/`
- **Size:** 4x4 · frame 800x450 (sheet 3200x1800)  ·  **Background:** Full scene
- **Note:** 8 fps, ek baar chalke ruk jaata hai. GIF / MP4 bhi chalega: naam scn_subah_anim.gif / .mp4.

```
The SAME picture as scn_subah.png (attach it) - same characters, same place, same colours. The sun RISES slowly over the hills; the sky gets warmer; the boy takes a few steps. The animation must NOT show the answer to the question asked on this screen - only small life-like movement; the clues stay where they are in every frame. Frames 1-4: only the top of the sun shows, sky pale gold. Frames 5-8: half the sun is up, light rays appear. Frames 9-12: the sun is almost fully up, the boy takes a step. Frames 13-16: the full sun above the hills, birds fly past. Style: bright, friendly flat 2D cartoon illustration for young Indian children (age 6-8), clean bold dark-brown outlines, soft cel shading with gentle highlights, warm saturated colours, rounded chunky cute shapes, same look as a modern kids' learning-app sticker. No pink anywhere (use red, orange, yellow, purple or tan instead). No text, no letters, no words, no numbers, no watermark, no logo, no border, not photorealistic, not a 3D render. Every frame is the full scene edge to edge. SPRITE SHEET LAYOUT: 16 equal frames in a 4 x 4 grid - frames 1-4 in the top row left to right, 5-8 in the second row, 9-12 in the third, 13-16 in the bottom row - each frame 800x450 px (whole sheet 3200x1800 px). The camera, the background and the subject's size stay EXACTLY the same in every frame; only the movement described changes, a little more in each frame, so the 16 frames play as one smooth animation. No grid lines, no frame borders, no numbers.
```

### 47. `scn_kisan_sheet.png` — Gehun ki baaliyaan lahraati hain
- **Kahan:** G9 · किसान  ·  **Folder:** `_masters/anim/`
- **Size:** 4x4 · frame 800x450 (sheet 3200x1800)  ·  **Background:** Full scene
- **Note:** 6 fps, loop. GIF / MP4 bhi chalega: naam scn_kisan_anim.gif / .mp4.

```
The SAME picture as scn_kisan.png (attach it) - same characters, same place, same colours. The golden wheat waves in the wind; the farmer smiles and nods. The animation must NOT show the answer to the question asked on this screen - only small life-like movement; the clues stay where they are in every frame. Frames 1-4: the wheat bends left in a wave. Frames 5-8: the wave moves across the field. Frames 9-12: the wheat bends right, the farmer nods. Frames 13-16: the wheat settles. Style: bright, friendly flat 2D cartoon illustration for young Indian children (age 6-8), clean bold dark-brown outlines, soft cel shading with gentle highlights, warm saturated colours, rounded chunky cute shapes, same look as a modern kids' learning-app sticker. No pink anywhere (use red, orange, yellow, purple or tan instead). No text, no letters, no words, no numbers, no watermark, no logo, no border, not photorealistic, not a 3D render. Every frame is the full scene edge to edge. SPRITE SHEET LAYOUT: 16 equal frames in a 4 x 4 grid - frames 1-4 in the top row left to right, 5-8 in the second row, 9-12 in the third, 13-16 in the bottom row - each frame 800x450 px (whole sheet 3200x1800 px). The camera, the background and the subject's size stay EXACTLY the same in every frame; only the movement described changes, a little more in each frame, so the 16 frames play as one smooth animation. No grid lines, no frame borders, no numbers.
```

### 48. `obj_aankh_sheet.png` — Aankh jhapakti hai, lens chamakta hai
- **Kahan:** T1 · «देखकर» card  ·  **Folder:** `_masters/anim/`
- **Size:** 4x4 · frame 512x512 (sheet 2048x2048)  ·  **Background:** Plain white
- **Note:** Sticker ki animation: tile par loop mein halki si chalti hai. 10 fps, loop. GIF / MP4 bhi chalega: naam obj_aankh_anim.gif / .mp4.

```
The SAME object as obj_aankh.png (attach it) - same shape, same colours, same size in every frame. Frames 1-4: the eye looks left. Frames 5-8: the eye looks right. Frames 9-11: a quick blink (lid closes, opens). Frames 12-16: a white shine slides across the magnifying glass. Style: bright, friendly flat 2D cartoon illustration for young Indian children (age 6-8), clean bold dark-brown outlines, soft cel shading with gentle highlights, warm saturated colours, rounded chunky cute shapes, same look as a modern kids' learning-app sticker. No pink anywhere (use red, orange, yellow, purple or tan instead). No text, no letters, no words, no numbers, no watermark, no logo, no border, not photorealistic, not a 3D render. Plain flat pure white background (#FFFFFF) in every frame - it will be cut out. SPRITE SHEET LAYOUT: 16 equal frames in a 4 x 4 grid - frames 1-4 in the top row left to right, 5-8 in the second row, 9-12 in the third, 13-16 in the bottom row - each frame 512x512 px (whole sheet 2048x2048 px). The camera, the background and the subject's size stay EXACTLY the same in every frame; only the movement described changes, a little more in each frame, so the 16 frames play as one smooth animation. No grid lines, no frame borders, no numbers.
```

### 49. `obj_soch_sheet.png` — Bachcha sochta hai, badal phoolta hai
- **Kahan:** T1 · «सोचकर» card  ·  **Folder:** `_masters/anim/`
- **Size:** 4x4 · frame 512x512 (sheet 2048x2048)  ·  **Background:** Plain white
- **Note:** Sticker ki animation: tile par loop mein halki si chalti hai. 10 fps, loop. GIF / MP4 bhi chalega: naam obj_soch_anim.gif / .mp4.

```
The SAME object as obj_soch.png (attach it) - same shape, same colours, same size in every frame. Frames 1-4: the boy taps his chin with a finger. Frames 5-8: the three small bubbles pop up one by one. Frames 9-12: the thought cloud grows a little bigger. Frames 13-16: his eyes move up and he smiles. Style: bright, friendly flat 2D cartoon illustration for young Indian children (age 6-8), clean bold dark-brown outlines, soft cel shading with gentle highlights, warm saturated colours, rounded chunky cute shapes, same look as a modern kids' learning-app sticker. No pink anywhere (use red, orange, yellow, purple or tan instead). No text, no letters, no words, no numbers, no watermark, no logo, no border, not photorealistic, not a 3D render. Plain flat pure white background (#FFFFFF) in every frame - it will be cut out. SPRITE SHEET LAYOUT: 16 equal frames in a 4 x 4 grid - frames 1-4 in the top row left to right, 5-8 in the second row, 9-12 in the third, 13-16 in the bottom row - each frame 512x512 px (whole sheet 2048x2048 px). The camera, the background and the subject's size stay EXACTLY the same in every frame; only the movement described changes, a little more in each frame, so the 16 frames play as one smooth animation. No grid lines, no frame borders, no numbers.
```

### 50. `obj_kitab_sheet.png` — Kitaab khulti-band hoti hai
- **Kahan:** G5 · vikalp «किताब»  ·  **Folder:** `_masters/anim/`
- **Size:** 4x4 · frame 512x512 (sheet 2048x2048)  ·  **Background:** Plain white
- **Note:** Sticker ki animation: tile par loop mein halki si chalti hai. 10 fps, loop. GIF / MP4 bhi chalega: naam obj_kitab_anim.gif / .mp4.

```
The SAME object as obj_kitab.png (attach it) - same shape, same colours, same size in every frame. Frames 1-4: the book is closed. Frames 5-8: the cover opens a little. Frames 9-12: a page flutters. Frames 13-16: the cover closes again. Style: bright, friendly flat 2D cartoon illustration for young Indian children (age 6-8), clean bold dark-brown outlines, soft cel shading with gentle highlights, warm saturated colours, rounded chunky cute shapes, same look as a modern kids' learning-app sticker. No pink anywhere (use red, orange, yellow, purple or tan instead). No text, no letters, no words, no numbers, no watermark, no logo, no border, not photorealistic, not a 3D render. Plain flat pure white background (#FFFFFF) in every frame - it will be cut out. SPRITE SHEET LAYOUT: 16 equal frames in a 4 x 4 grid - frames 1-4 in the top row left to right, 5-8 in the second row, 9-12 in the third, 13-16 in the bottom row - each frame 512x512 px (whole sheet 2048x2048 px). The camera, the background and the subject's size stay EXACTLY the same in every frame; only the movement described changes, a little more in each frame, so the 16 frames play as one smooth animation. No grid lines, no frame borders, no numbers.
```

### 51. `obj_icecream_sheet.png` — Ice-cream par chamak, halka hilna
- **Kahan:** G5 · vikalp «आइसक्रीम»  ·  **Folder:** `_masters/anim/`
- **Size:** 4x4 · frame 512x512 (sheet 2048x2048)  ·  **Background:** Plain white
- **Note:** Sticker ki animation: tile par loop mein halki si chalti hai. 10 fps, loop. GIF / MP4 bhi chalega: naam obj_icecream_anim.gif / .mp4.

```
The SAME object as obj_icecream.png (attach it) - same shape, same colours, same size in every frame. Frames 1-4: the cone tilts left. Frames 5-8: a shine sparkle on the scoop. Frames 9-12: the cone tilts right. Frames 13-16: back upright. Style: bright, friendly flat 2D cartoon illustration for young Indian children (age 6-8), clean bold dark-brown outlines, soft cel shading with gentle highlights, warm saturated colours, rounded chunky cute shapes, same look as a modern kids' learning-app sticker. No pink anywhere (use red, orange, yellow, purple or tan instead). No text, no letters, no words, no numbers, no watermark, no logo, no border, not photorealistic, not a 3D render. Plain flat pure white background (#FFFFFF) in every frame - it will be cut out. SPRITE SHEET LAYOUT: 16 equal frames in a 4 x 4 grid - frames 1-4 in the top row left to right, 5-8 in the second row, 9-12 in the third, 13-16 in the bottom row - each frame 512x512 px (whole sheet 2048x2048 px). The camera, the background and the subject's size stay EXACTLY the same in every frame; only the movement described changes, a little more in each frame, so the 16 frames play as one smooth animation. No grid lines, no frame borders, no numbers.
```

### 52. `obj_topi_sheet.png` — Topi uchhalti hai
- **Kahan:** G5 · vikalp «टोपी»  ·  **Folder:** `_masters/anim/`
- **Size:** 4x4 · frame 512x512 (sheet 2048x2048)  ·  **Background:** Plain white
- **Note:** Sticker ki animation: tile par loop mein halki si chalti hai. 10 fps, loop. GIF / MP4 bhi chalega: naam obj_topi_anim.gif / .mp4.

```
The SAME object as obj_topi.png (attach it) - same shape, same colours, same size in every frame. Frames 1-4: the cap sits. Frames 5-8: it hops up a little. Frames 9-12: it spins a quarter turn in the air. Frames 13-16: it lands and settles. Style: bright, friendly flat 2D cartoon illustration for young Indian children (age 6-8), clean bold dark-brown outlines, soft cel shading with gentle highlights, warm saturated colours, rounded chunky cute shapes, same look as a modern kids' learning-app sticker. No pink anywhere (use red, orange, yellow, purple or tan instead). No text, no letters, no words, no numbers, no watermark, no logo, no border, not photorealistic, not a 3D render. Plain flat pure white background (#FFFFFF) in every frame - it will be cut out. SPRITE SHEET LAYOUT: 16 equal frames in a 4 x 4 grid - frames 1-4 in the top row left to right, 5-8 in the second row, 9-12 in the third, 13-16 in the bottom row - each frame 512x512 px (whole sheet 2048x2048 px). The camera, the background and the subject's size stay EXACTLY the same in every frame; only the movement described changes, a little more in each frame, so the 16 frames play as one smooth animation. No grid lines, no frame borders, no numbers.
```

### 53. `obj_gaay_sheet.png` — Gaay poonchh hilaati hai, sir hilaati hai
- **Kahan:** G9 · vikalp «गाय»  ·  **Folder:** `_masters/anim/`
- **Size:** 4x4 · frame 512x512 (sheet 2048x2048)  ·  **Background:** Plain white
- **Note:** Sticker ki animation: tile par loop mein halki si chalti hai. 8 fps, loop. GIF / MP4 bhi chalega: naam obj_gaay_anim.gif / .mp4.

```
The SAME object as obj_gaay.png (attach it) - same shape, same colours, same size in every frame. Frames 1-4: tail to the left. Frames 5-8: tail to the right, ears flick. Frames 9-12: head nods down. Frames 13-16: head up, a blink. Style: bright, friendly flat 2D cartoon illustration for young Indian children (age 6-8), clean bold dark-brown outlines, soft cel shading with gentle highlights, warm saturated colours, rounded chunky cute shapes, same look as a modern kids' learning-app sticker. No pink anywhere (use red, orange, yellow, purple or tan instead). No text, no letters, no words, no numbers, no watermark, no logo, no border, not photorealistic, not a 3D render. Plain flat pure white background (#FFFFFF) in every frame - it will be cut out. SPRITE SHEET LAYOUT: 16 equal frames in a 4 x 4 grid - frames 1-4 in the top row left to right, 5-8 in the second row, 9-12 in the third, 13-16 in the bottom row - each frame 512x512 px (whole sheet 2048x2048 px). The camera, the background and the subject's size stay EXACTLY the same in every frame; only the movement described changes, a little more in each frame, so the 16 frames play as one smooth animation. No grid lines, no frame borders, no numbers.
```

### 54. `obj_cycle_sheet.png` — Cycle ke pahiye ghoomte hain
- **Kahan:** G9 · vikalp «साइकिल»  ·  **Folder:** `_masters/anim/`
- **Size:** 4x4 · frame 512x512 (sheet 2048x2048)  ·  **Background:** Plain white
- **Note:** Sticker ki animation: tile par loop mein halki si chalti hai. 12 fps, loop. GIF / MP4 bhi chalega: naam obj_cycle_anim.gif / .mp4.

```
The SAME object as obj_cycle.png (attach it) - same shape, same colours, same size in every frame. Frames 1-4: wheels turn a quarter. Frames 5-8: wheels turn more, spokes blur. Frames 9-12: the bell shines. Frames 13-16: wheels keep turning. Style: bright, friendly flat 2D cartoon illustration for young Indian children (age 6-8), clean bold dark-brown outlines, soft cel shading with gentle highlights, warm saturated colours, rounded chunky cute shapes, same look as a modern kids' learning-app sticker. No pink anywhere (use red, orange, yellow, purple or tan instead). No text, no letters, no words, no numbers, no watermark, no logo, no border, not photorealistic, not a 3D render. Plain flat pure white background (#FFFFFF) in every frame - it will be cut out. SPRITE SHEET LAYOUT: 16 equal frames in a 4 x 4 grid - frames 1-4 in the top row left to right, 5-8 in the second row, 9-12 in the third, 13-16 in the bottom row - each frame 512x512 px (whole sheet 2048x2048 px). The camera, the background and the subject's size stay EXACTLY the same in every frame; only the movement described changes, a little more in each frame, so the 16 frames play as one smooth animation. No grid lines, no frame borders, no numbers.
```

### 55. `obj_fasal_sheet.png` — Gehun ki baaliyaan lahraati hain
- **Kahan:** G9 · vikalp «फसल»  ·  **Folder:** `_masters/anim/`
- **Size:** 4x4 · frame 512x512 (sheet 2048x2048)  ·  **Background:** Plain white
- **Note:** Sticker ki animation: tile par loop mein halki si chalti hai. 8 fps, loop. GIF / MP4 bhi chalega: naam obj_fasal_anim.gif / .mp4.

```
The SAME object as obj_fasal.png (attach it) - same shape, same colours, same size in every frame. Frames 1-4: the ears bend left. Frames 5-8: upright. Frames 9-12: the ears bend right. Frames 13-16: upright, a few golden sparkles. Style: bright, friendly flat 2D cartoon illustration for young Indian children (age 6-8), clean bold dark-brown outlines, soft cel shading with gentle highlights, warm saturated colours, rounded chunky cute shapes, same look as a modern kids' learning-app sticker. No pink anywhere (use red, orange, yellow, purple or tan instead). No text, no letters, no words, no numbers, no watermark, no logo, no border, not photorealistic, not a 3D render. Plain flat pure white background (#FFFFFF) in every frame - it will be cut out. SPRITE SHEET LAYOUT: 16 equal frames in a 4 x 4 grid - frames 1-4 in the top row left to right, 5-8 in the second row, 9-12 in the third, 13-16 in the bottom row - each frame 512x512 px (whole sheet 2048x2048 px). The camera, the background and the subject's size stay EXACTLY the same in every frame; only the movement described changes, a little more in each frame, so the 16 frames play as one smooth animation. No grid lines, no frame borders, no numbers.
```


## Landing GIF Animations

Landing ki chidiyon ki animations - 16 frame, safed background (apne aap katega).

### 56. `ld_kya_sheet.png` — Chidiya phudakti hai, takhti jhoolti hai (loop)
- **Kahan:** Landing - क्या?  ·  **Folder:** `_masters/anim/`
- **Size:** 4x4 · frame 512x768 (sheet 2048x3072)  ·  **Background:** Plain white
- **Note:** 10 fps, loop. GIF / MP4 bhi chalega: naam ld_kya_anim.gif / .mp4.

```
The SAME bird as ld_kya.png (attach it) - same colours, same blank board. Frames 1-4: the bird bobs down a little. Frames 5-8: it hops up, the board swings. Frames 9-12: it lifts the magnifying glass to its eye. Frames 13-16: it lowers it and smiles, the board settles. Style: bright, friendly flat 2D cartoon illustration for young Indian children (age 6-8), clean bold dark-brown outlines, soft cel shading with gentle highlights, warm saturated colours, rounded chunky cute shapes, same look as a modern kids' learning-app sticker. No pink anywhere (use red, orange, yellow, purple or tan instead). No text, no letters, no words, no numbers, no watermark, no logo, no border, not photorealistic, not a 3D render. Plain flat pure white background (#FFFFFF) in every frame - it will be cut out. SPRITE SHEET LAYOUT: 16 equal frames in a 4 x 4 grid - frames 1-4 in the top row left to right, 5-8 in the second row, 9-12 in the third, 13-16 in the bottom row - each frame 512x768 px (whole sheet 2048x3072 px). The camera, the background and the subject's size stay EXACTLY the same in every frame; only the movement described changes, a little more in each frame, so the 16 frames play as one smooth animation. No grid lines, no frame borders, no numbers.
```

### 57. `ld_kaun_sheet.png` — Chidiya phudakti hai, takhti jhoolti hai (loop)
- **Kahan:** Landing - कौन?  ·  **Folder:** `_masters/anim/`
- **Size:** 4x4 · frame 512x768 (sheet 2048x3072)  ·  **Background:** Plain white
- **Note:** 10 fps, loop. GIF / MP4 bhi chalega: naam ld_kaun_anim.gif / .mp4.

```
The SAME bird as ld_kaun.png (attach it) - same colours, same blank board. Frames 1-4: the bird bobs down a little. Frames 5-8: it hops up, the board swings. Frames 9-12: it lifts the magnifying glass to its eye. Frames 13-16: it lowers it and smiles, the board settles. Style: bright, friendly flat 2D cartoon illustration for young Indian children (age 6-8), clean bold dark-brown outlines, soft cel shading with gentle highlights, warm saturated colours, rounded chunky cute shapes, same look as a modern kids' learning-app sticker. No pink anywhere (use red, orange, yellow, purple or tan instead). No text, no letters, no words, no numbers, no watermark, no logo, no border, not photorealistic, not a 3D render. Plain flat pure white background (#FFFFFF) in every frame - it will be cut out. SPRITE SHEET LAYOUT: 16 equal frames in a 4 x 4 grid - frames 1-4 in the top row left to right, 5-8 in the second row, 9-12 in the third, 13-16 in the bottom row - each frame 512x768 px (whole sheet 2048x3072 px). The camera, the background and the subject's size stay EXACTLY the same in every frame; only the movement described changes, a little more in each frame, so the 16 frames play as one smooth animation. No grid lines, no frame borders, no numbers.
```

### 58. `ld_kahan_sheet.png` — Chidiya phudakti hai, takhti jhoolti hai (loop)
- **Kahan:** Landing - कहाँ?  ·  **Folder:** `_masters/anim/`
- **Size:** 4x4 · frame 512x768 (sheet 2048x3072)  ·  **Background:** Plain white
- **Note:** 10 fps, loop. GIF / MP4 bhi chalega: naam ld_kahan_anim.gif / .mp4.

```
The SAME bird as ld_kahan.png (attach it) - same colours, same blank board. Frames 1-4: the bird bobs down a little. Frames 5-8: it hops up, the board swings. Frames 9-12: it lifts the magnifying glass to its eye. Frames 13-16: it lowers it and smiles, the board settles. Style: bright, friendly flat 2D cartoon illustration for young Indian children (age 6-8), clean bold dark-brown outlines, soft cel shading with gentle highlights, warm saturated colours, rounded chunky cute shapes, same look as a modern kids' learning-app sticker. No pink anywhere (use red, orange, yellow, purple or tan instead). No text, no letters, no words, no numbers, no watermark, no logo, no border, not photorealistic, not a 3D render. Plain flat pure white background (#FFFFFF) in every frame - it will be cut out. SPRITE SHEET LAYOUT: 16 equal frames in a 4 x 4 grid - frames 1-4 in the top row left to right, 5-8 in the second row, 9-12 in the third, 13-16 in the bottom row - each frame 512x768 px (whole sheet 2048x3072 px). The camera, the background and the subject's size stay EXACTLY the same in every frame; only the movement described changes, a little more in each frame, so the 16 frames play as one smooth animation. No grid lines, no frame borders, no numbers.
```

### 59. `ld_kyon_sheet.png` — Chidiya phudakti hai, takhti jhoolti hai (loop)
- **Kahan:** Landing - क्यों?  ·  **Folder:** `_masters/anim/`
- **Size:** 4x4 · frame 512x768 (sheet 2048x3072)  ·  **Background:** Plain white
- **Note:** 10 fps, loop. GIF / MP4 bhi chalega: naam ld_kyon_anim.gif / .mp4.

```
The SAME bird as ld_kyon.png (attach it) - same colours, same blank board. Frames 1-4: the bird bobs down a little. Frames 5-8: it hops up, the board swings. Frames 9-12: it lifts the magnifying glass to its eye. Frames 13-16: it lowers it and smiles, the board settles. Style: bright, friendly flat 2D cartoon illustration for young Indian children (age 6-8), clean bold dark-brown outlines, soft cel shading with gentle highlights, warm saturated colours, rounded chunky cute shapes, same look as a modern kids' learning-app sticker. No pink anywhere (use red, orange, yellow, purple or tan instead). No text, no letters, no words, no numbers, no watermark, no logo, no border, not photorealistic, not a 3D render. Plain flat pure white background (#FFFFFF) in every frame - it will be cut out. SPRITE SHEET LAYOUT: 16 equal frames in a 4 x 4 grid - frames 1-4 in the top row left to right, 5-8 in the second row, 9-12 in the third, 13-16 in the bottom row - each frame 512x768 px (whole sheet 2048x3072 px). The camera, the background and the subject's size stay EXACTLY the same in every frame; only the movement described changes, a little more in each frame, so the 16 frames play as one smooth animation. No grid lines, no frame borders, no numbers.
```


## Game GIF Animations

Khel ki animations - 16 frame ki sprite sheet (4x4). Swiftee wali safed background par.

### 60. `swiftee_detective_idle_sheet.png` — Swiftee lens se idhar-udhar dekhta hai
- **Kahan:** Khel - kone mein Swiftee, intezaar  ·  **Folder:** `HI03H04_L02_S01/Swiftee_Chitra_Jasoos/assets/Art/`
- **Size:** 4x4 · frame 512x512 (sheet 2048x2048)  ·  **Background:** Plain white
- **Note:** 8 fps, loop.

```
The SAME Swiftee detective as swiftee_detective.png (attach it and the Swiftee picture), full body. Frames 1-4: he looks left through the magnifying glass. Frames 5-8: he moves the glass to the centre, curious. Frames 9-12: he looks right through the glass. Frames 13-16: he lowers the glass and blinks. Style: polished 2D mobile puzzle-game art for young children (an ORIGINAL design, not copied from any existing game): bright cheerful colours, clean bold dark outlines, soft cel shading and gentle gradients, chunky toy-like proportions, crisp edges, Indian setting. No pink. No text, no letters, no numbers, no watermark, no logo. Plain flat pure white background (#FFFFFF) in every frame - it will be cut out. SPRITE SHEET LAYOUT: 16 equal frames in a 4 x 4 grid - frames 1-4 in the top row left to right, 5-8 in the second row, 9-12 in the third, 13-16 in the bottom row - each frame 512x512 px (whole sheet 2048x2048 px). The camera, the background and the subject's size stay EXACTLY the same in every frame; only the movement described changes, a little more in each frame, so the 16 frames play as one smooth animation. No grid lines, no frame borders, no numbers.
```

### 61. `swiftee_detective_cheer_sheet.png` — Swiftee khush hokar uchhalta hai
- **Kahan:** Khel - sahi jawaab par  ·  **Folder:** `HI03H04_L02_S01/Swiftee_Chitra_Jasoos/assets/Art/`
- **Size:** 4x4 · frame 512x512 (sheet 2048x2048)  ·  **Background:** Plain white
- **Note:** Sahi jawaab ke baad 1.6 second chalta hai. 10 fps, loop.

```
The SAME Swiftee detective as swiftee_detective.png (attach it and the Swiftee picture), full body. Frames 1-4: he crouches a little, smiling. Frames 5-8: he jumps up, wings and the magnifying glass raised. Frames 9-12: he lands with a big smile. Frames 13-16: he gives a thumbs-up with his wing. Style: polished 2D mobile puzzle-game art for young children (an ORIGINAL design, not copied from any existing game): bright cheerful colours, clean bold dark outlines, soft cel shading and gentle gradients, chunky toy-like proportions, crisp edges, Indian setting. No pink. No text, no letters, no numbers, no watermark, no logo. Plain flat pure white background (#FFFFFF) in every frame - it will be cut out. SPRITE SHEET LAYOUT: 16 equal frames in a 4 x 4 grid - frames 1-4 in the top row left to right, 5-8 in the second row, 9-12 in the third, 13-16 in the bottom row - each frame 512x512 px (whole sheet 2048x2048 px). The camera, the background and the subject's size stay EXACTLY the same in every frame; only the movement described changes, a little more in each frame, so the 16 frames play as one smooth animation. No grid lines, no frame borders, no numbers.
```

### 62. `swiftee_detective_think_sheet.png` — Swiftee sochta hai
- **Kahan:** Khel - galat jawaab / hint par  ·  **Folder:** `HI03H04_L02_S01/Swiftee_Chitra_Jasoos/assets/Art/`
- **Size:** 4x4 · frame 512x512 (sheet 2048x2048)  ·  **Background:** Plain white
- **Note:** 8 fps, loop.

```
The SAME Swiftee detective as swiftee_detective.png (attach it and the Swiftee picture), full body. Frames 1-4: he tilts his head, wing on his chin. Frames 5-8: his eyes look up, thinking. Frames 9-12: he looks at the viewer kindly. Frames 13-16: he points forward with the magnifying glass, encouraging. Style: polished 2D mobile puzzle-game art for young children (an ORIGINAL design, not copied from any existing game): bright cheerful colours, clean bold dark outlines, soft cel shading and gentle gradients, chunky toy-like proportions, crisp edges, Indian setting. No pink. No text, no letters, no numbers, no watermark, no logo. Plain flat pure white background (#FFFFFF) in every frame - it will be cut out. SPRITE SHEET LAYOUT: 16 equal frames in a 4 x 4 grid - frames 1-4 in the top row left to right, 5-8 in the second row, 9-12 in the third, 13-16 in the bottom row - each frame 512x512 px (whole sheet 2048x2048 px). The camera, the background and the subject's size stay EXACTLY the same in every frame; only the movement described changes, a little more in each frame, so the 16 frames play as one smooth animation. No grid lines, no frame borders, no numbers.
```

### 63. `puzzle_picture_sheet.png` — Mela jaag uthta hai (ek baar)
- **Kahan:** Khel ka ant - puzzle poori hone par  ·  **Folder:** `HI03H04_L02_S01/Swiftee_Chitra_Jasoos/assets/Art/`
- **Size:** 4x4 · frame 800x600 (sheet 3200x2400)  ·  **Background:** Full scene
- **Note:** 12 vaan tukda lagte hi chalta hai. 10 fps, ek baar chalke ruk jaata hai.

```
The SAME picture as puzzle_picture.png (attach it) - same place, same colours. Frames 1-4: the whole fair is still. Frames 5-8: the giant wheel and the merry-go-round start turning. Frames 9-12: balloons rise, flags flutter, children on the swings swing up. Frames 13-16: fireworks of confetti pop in the sky, everything keeps moving. Style: polished 2D mobile puzzle-game art for young children (an ORIGINAL design, not copied from any existing game): bright cheerful colours, clean bold dark outlines, soft cel shading and gentle gradients, chunky toy-like proportions, crisp edges, Indian setting. No pink. No text, no letters, no numbers, no watermark, no logo. Every frame is the full scene edge to edge. SPRITE SHEET LAYOUT: 16 equal frames in a 4 x 4 grid - frames 1-4 in the top row left to right, 5-8 in the second row, 9-12 in the third, 13-16 in the bottom row - each frame 800x600 px (whole sheet 3200x2400 px). The camera, the background and the subject's size stay EXACTLY the same in every frame; only the movement described changes, a little more in each frame, so the 16 frames play as one smooth animation. No grid lines, no frame borders, no numbers.
```

### 64. `scn_g_patang_sheet.png` — Hawa mein ped jhukta hai, patang aur gubbaara lahraate hain
- **Kahan:** Khel A1 / D1 · tez hawa  ·  **Folder:** `HI03H04_L02_S01/Swiftee_Chitra_Jasoos/assets/Art/`
- **Size:** 4x4 · frame 800x450 (sheet 3200x1800)  ·  **Background:** Full scene
- **Note:** 10 fps, loop.

```
The SAME picture as scn_g_patang.png (attach it) - same characters, same place, same colours. The wind blows: the tree bends more and back, leaves fly, the kite dances in the sky, the balloon tugs on its string. The animation must NOT show the answer to the question asked on this screen - only small life-like movement; the clues stay where they are in every frame. Frames 1-4: the tree bends right, leaves fly off. Frames 5-8: the kite swoops up, the balloon tugs sideways. Frames 9-12: the tree straightens a little, wind lines swoosh. Frames 13-16: the tree bends again, the kite dips. Style: polished 2D mobile puzzle-game art for young children (an ORIGINAL design, not copied from any existing game): bright cheerful colours, clean bold dark outlines, soft cel shading and gentle gradients, chunky toy-like proportions, crisp edges, Indian setting. No pink. No text, no letters, no numbers, no watermark, no logo. Every frame is the full scene edge to edge. SPRITE SHEET LAYOUT: 16 equal frames in a 4 x 4 grid - frames 1-4 in the top row left to right, 5-8 in the second row, 9-12 in the third, 13-16 in the bottom row - each frame 800x450 px (whole sheet 3200x1800 px). The camera, the background and the subject's size stay EXACTLY the same in every frame; only the movement described changes, a little more in each frame, so the 16 frames play as one smooth animation. No grid lines, no frame borders, no numbers.
```

### 65. `scn_g_tuta_sheet.png` — Billi poonchh hilaati hai, paani chamakta hai
- **Kahan:** Khel A2 / D2 · toota phooldaan  ·  **Folder:** `HI03H04_L02_S01/Swiftee_Chitra_Jasoos/assets/Art/`
- **Size:** 4x4 · frame 800x450 (sheet 3200x1800)  ·  **Background:** Full scene
- **Note:** 8 fps, loop.

```
The SAME picture as scn_g_tuta.png (attach it) - same characters, same place, same colours. The cat on the table flicks its tail and licks a wet paw; the spilled water glints; the dog sleeps and breathes. The animation must NOT show the answer to the question asked on this screen - only small life-like movement; the clues stay where they are in every frame. Frames 1-4: the cat's tail flicks left. Frames 5-8: the cat lifts a wet paw and licks it. Frames 9-12: the water on the floor glints. Frames 13-16: the sleeping dog breathes, a tiny 'z' floats up. Style: polished 2D mobile puzzle-game art for young children (an ORIGINAL design, not copied from any existing game): bright cheerful colours, clean bold dark outlines, soft cel shading and gentle gradients, chunky toy-like proportions, crisp edges, Indian setting. No pink. No text, no letters, no numbers, no watermark, no logo. Every frame is the full scene edge to edge. SPRITE SHEET LAYOUT: 16 equal frames in a 4 x 4 grid - frames 1-4 in the top row left to right, 5-8 in the second row, 9-12 in the third, 13-16 in the bottom row - each frame 800x450 px (whole sheet 3200x1800 px). The camera, the background and the subject's size stay EXACTLY the same in every frame; only the movement described changes, a little more in each frame, so the 16 frames play as one smooth animation. No grid lines, no frame borders, no numbers.
```

### 66. `scn_g_rasoi_sheet.png` — Tawe se bhaap uthti hai, roti phoolti hai
- **Kahan:** Khel A3 / C1 · rasoi  ·  **Folder:** `HI03H04_L02_S01/Swiftee_Chitra_Jasoos/assets/Art/`
- **Size:** 4x4 · frame 800x450 (sheet 3200x1800)  ·  **Background:** Full scene
- **Note:** 8 fps, loop.

```
The SAME picture as scn_g_rasoi.png (attach it) - same characters, same place, same colours. Steam rises from the tawa and the dal pot; the roti puffs up; the children swing their legs, waiting. The animation must NOT show the answer to the question asked on this screen - only small life-like movement; the clues stay where they are in every frame. Frames 1-4: steam curls rise. Frames 5-8: the roti puffs up a little. Frames 9-12: the children swing their legs. Frames 13-16: steam rises again, the mother turns the roti. Style: polished 2D mobile puzzle-game art for young children (an ORIGINAL design, not copied from any existing game): bright cheerful colours, clean bold dark outlines, soft cel shading and gentle gradients, chunky toy-like proportions, crisp edges, Indian setting. No pink. No text, no letters, no numbers, no watermark, no logo. Every frame is the full scene edge to edge. SPRITE SHEET LAYOUT: 16 equal frames in a 4 x 4 grid - frames 1-4 in the top row left to right, 5-8 in the second row, 9-12 in the third, 13-16 in the bottom row - each frame 800x450 px (whole sheet 3200x1800 px). The camera, the background and the subject's size stay EXACTLY the same in every frame; only the movement described changes, a little more in each frame, so the 16 frames play as one smooth animation. No grid lines, no frame borders, no numbers.
```

### 67. `scn_g_baal_sheet.png` — Ladki sisakti hai, cycle ka pahiya ghoomta hai
- **Kahan:** Khel B1 · chot  ·  **Folder:** `HI03H04_L02_S01/Swiftee_Chitra_Jasoos/assets/Art/`
- **Size:** 4x4 · frame 800x450 (sheet 3200x1800)  ·  **Background:** Full scene
- **Note:** 8 fps, ek baar chalke ruk jaata hai.

```
The SAME picture as scn_g_baal.png (attach it) - same characters, same place, same colours. The girl sobs (shoulders shake, a tear falls); the wheel of the fallen bicycle still spins slowly. The animation must NOT show the answer to the question asked on this screen - only small life-like movement; the clues stay where they are in every frame. Frames 1-4: her shoulders shake. Frames 5-8: a tear rolls down. Frames 9-12: the bicycle wheel spins slowly. Frames 13-16: the wheel slows down and stops. Style: polished 2D mobile puzzle-game art for young children (an ORIGINAL design, not copied from any existing game): bright cheerful colours, clean bold dark outlines, soft cel shading and gentle gradients, chunky toy-like proportions, crisp edges, Indian setting. No pink. No text, no letters, no numbers, no watermark, no logo. Every frame is the full scene edge to edge. SPRITE SHEET LAYOUT: 16 equal frames in a 4 x 4 grid - frames 1-4 in the top row left to right, 5-8 in the second row, 9-12 in the third, 13-16 in the bottom row - each frame 800x450 px (whole sheet 3200x1800 px). The camera, the background and the subject's size stay EXACTLY the same in every frame; only the movement described changes, a little more in each frame, so the 16 frames play as one smooth animation. No grid lines, no frame borders, no numbers.
```

### 68. `scn_g_raat_sheet.png` — Bachcha jamhaai leta hai, taare timtimaate hain
- **Kahan:** Khel B2 / C2 · raat  ·  **Folder:** `HI03H04_L02_S01/Swiftee_Chitra_Jasoos/assets/Art/`
- **Size:** 4x4 · frame 800x450 (sheet 3200x1800)  ·  **Background:** Full scene
- **Note:** 6 fps, loop.

```
The SAME picture as scn_g_raat.png (attach it) - same characters, same place, same colours. The boy gives a big slow yawn and rubs his eye; the stars twinkle; the moon glows. The animation must NOT show the answer to the question asked on this screen - only small life-like movement; the clues stay where they are in every frame. Frames 1-4: his mouth opens into a big yawn. Frames 5-8: the yawn ends, he rubs one eye. Frames 9-12: stars twinkle one by one. Frames 13-16: his head droops a little, the night lamp glows. Style: polished 2D mobile puzzle-game art for young children (an ORIGINAL design, not copied from any existing game): bright cheerful colours, clean bold dark outlines, soft cel shading and gentle gradients, chunky toy-like proportions, crisp edges, Indian setting. No pink. No text, no letters, no numbers, no watermark, no logo. Every frame is the full scene edge to edge. SPRITE SHEET LAYOUT: 16 equal frames in a 4 x 4 grid - frames 1-4 in the top row left to right, 5-8 in the second row, 9-12 in the third, 13-16 in the bottom row - each frame 800x450 px (whole sheet 3200x1800 px). The camera, the background and the subject's size stay EXACTLY the same in every frame; only the movement described changes, a little more in each frame, so the 16 frames play as one smooth animation. No grid lines, no frame borders, no numbers.
```

### 69. `scn_g_sardi_sheet.png` — Aag ki lapten naachti hain, saans ki bhaap
- **Kahan:** Khel B3 / C3 · sardi  ·  **Folder:** `HI03H04_L02_S01/Swiftee_Chitra_Jasoos/assets/Art/`
- **Size:** 4x4 · frame 800x450 (sheet 3200x1800)  ·  **Background:** Full scene
- **Note:** 10 fps, loop.

```
The SAME picture as scn_g_sardi.png (attach it) - same characters, same place, same colours. The fire flames dance; white breath puffs come from the children's mouths; they rub their hands. The animation must NOT show the answer to the question asked on this screen - only small life-like movement; the clues stay where they are in every frame. Frames 1-4: flames leap up. Frames 5-8: breath puffs from each child. Frames 9-12: the children rub their hands together. Frames 13-16: flames settle, small sparks rise. Style: polished 2D mobile puzzle-game art for young children (an ORIGINAL design, not copied from any existing game): bright cheerful colours, clean bold dark outlines, soft cel shading and gentle gradients, chunky toy-like proportions, crisp edges, Indian setting. No pink. No text, no letters, no numbers, no watermark, no logo. Every frame is the full scene edge to edge. SPRITE SHEET LAYOUT: 16 equal frames in a 4 x 4 grid - frames 1-4 in the top row left to right, 5-8 in the second row, 9-12 in the third, 13-16 in the bottom row - each frame 800x450 px (whole sheet 3200x1800 px). The camera, the background and the subject's size stay EXACTLY the same in every frame; only the movement described changes, a little more in each frame, so the 16 frames play as one smooth animation. No grid lines, no frame borders, no numbers.
```

### 70. `scn_g_gila_farsh_sheet.png` — Adhyaapika haath uthaati hain, paani chamakta hai
- **Kahan:** Khel B4 · geela farsh  ·  **Folder:** `HI03H04_L02_S01/Swiftee_Chitra_Jasoos/assets/Art/`
- **Size:** 4x4 · frame 800x450 (sheet 3200x1800)  ·  **Background:** Full scene
- **Note:** 8 fps, ek baar chalke ruk jaata hai.

```
The SAME picture as scn_g_gila_farsh.png (attach it) - same characters, same place, same colours. The teacher raises her palm a little higher, the running boy slows down mid-step, the puddle shines and ripples. The animation must NOT show the answer to the question asked on this screen - only small life-like movement; the clues stay where they are in every frame. Frames 1-4: the boy runs, one leg forward. Frames 5-8: the teacher's palm goes up higher. Frames 9-12: the boy slows, arms out. Frames 13-16: the puddle ripples and shines. Style: polished 2D mobile puzzle-game art for young children (an ORIGINAL design, not copied from any existing game): bright cheerful colours, clean bold dark outlines, soft cel shading and gentle gradients, chunky toy-like proportions, crisp edges, Indian setting. No pink. No text, no letters, no numbers, no watermark, no logo. Every frame is the full scene edge to edge. SPRITE SHEET LAYOUT: 16 equal frames in a 4 x 4 grid - frames 1-4 in the top row left to right, 5-8 in the second row, 9-12 in the third, 13-16 in the bottom row - each frame 800x450 px (whole sheet 3200x1800 px). The camera, the background and the subject's size stay EXACTLY the same in every frame; only the movement described changes, a little more in each frame, so the 16 frames play as one smooth animation. No grid lines, no frame borders, no numbers.
```


## Scene SFX

Har chitra ki apni awaaz - chitra aate hi dheemi awaaz mein ek baar bajti hai. ElevenLabs Sound Effects / koi bhi SFX tool: PROMPT copy karein.

### 71. `sfx_scn_baarish.ogg` — Baarish ki boondein
- **Kahan:** T2 · बारिश  ·  **Folder:** `HI03H04_L02_S01/assets/Audio/`
- **Size:** 1.5-3 s  ·  **Background:** -
- **Note:** Chitra aate hi dheemi awaaz mein ek baar bajega (VO ke neeche).

```
Gentle rain falling on an umbrella and puddles, soft pitter-patter, light distant thunder rumble. For a children's learning app: soft, warm, clean, no harsh highs, nothing scary, no voices, no music. Starts and ends gently (fade in / fade out).
```

### 72. `sfx_scn_karela.ogg` — 'Yuck' - plate khiskaana
- **Kahan:** T3 · करेला  ·  **Folder:** `HI03H04_L02_S01/assets/Audio/`
- **Size:** 1.5-3 s  ·  **Background:** -
- **Note:** Chitra aate hi dheemi awaaz mein ek baar bajega (VO ke neeche).

```
A cartoon 'blehh' mouth sound made by a soft squeaky toy, then a steel plate sliding a little on a wooden table. For a children's learning app: soft, warm, clean, no harsh highs, nothing scary, no voices, no music. Starts and ends gently (fade in / fade out).
```

### 73. `sfx_scn_janmdin.ogg` — Party - taaliyaan aur party horn
- **Kahan:** G1 / G2 · जन्मदिन  ·  **Folder:** `HI03H04_L02_S01/assets/Audio/`
- **Size:** 1.5-3 s  ·  **Background:** -
- **Note:** Chitra aate hi dheemi awaaz mein ek baar bajega (VO ke neeche).

```
A small birthday party: a party horn toot, a few children clapping, balloons squeaking. For a children's learning app: soft, warm, clean, no harsh highs, nothing scary, no voices, no music. Starts and ends gently (fade in / fade out).
```

### 74. `sfx_scn_beemar.ogg` — Thermometer beep, dheemi saans
- **Kahan:** G3 · बीमार  ·  **Folder:** `HI03H04_L02_S01/assets/Audio/`
- **Size:** 1.5-3 s  ·  **Background:** -
- **Note:** Chitra aate hi dheemi awaaz mein ek baar bajega (VO ke neeche).

```
A soft digital thermometer beep-beep, then a slow tired breath and a tiny cough of a child. For a children's learning app: soft, warm, clean, no harsh highs, nothing scary, no voices, no music. Starts and ends gently (fade in / fade out).
```

### 75. `sfx_scn_medal.ogg` — Jeet ki chamak + taaliyaan
- **Kahan:** G4 · पदक  ·  **Folder:** `HI03H04_L02_S01/assets/Audio/`
- **Size:** 1.5-3 s  ·  **Background:** -
- **Note:** Chitra aate hi dheemi awaaz mein ek baar bajega (VO ke neeche).

```
A bright medal 'ting' shine sound followed by a short crowd of children cheering and clapping. For a children's learning app: soft, warm, clean, no harsh highs, nothing scary, no voices, no music. Starts and ends gently (fade in / fade out).
```

### 76. `sfx_scn_icecream.ogg` — Ice-cream girne ki 'plop'
- **Kahan:** G5 · आइसक्रीम  ·  **Folder:** `HI03H04_L02_S01/assets/Audio/`
- **Size:** 1.5-3 s  ·  **Background:** -
- **Note:** Chitra aate hi dheemi awaaz mein ek baar bajega (VO ke neeche).

```
A soft wet 'plop' of an ice-cream scoop falling on the ground, then a small sad 'aww' trombone slide (very soft). For a children's learning app: soft, warm, clean, no harsh highs, nothing scary, no voices, no music. Starts and ends gently (fade in / fade out).
```

### 77. `sfx_scn_aam_ped.ogg` — Patton ki sarsaraahat, chidiya
- **Kahan:** G6 · आम का पेड़  ·  **Folder:** `HI03H04_L02_S01/assets/Audio/`
- **Size:** 1.5-3 s  ·  **Background:** -
- **Note:** Chitra aate hi dheemi awaaz mein ek baar bajega (VO ke neeche).

```
Leaves rustling in a light breeze in a mango orchard, one cheerful bird chirping. For a children's learning app: soft, warm, clean, no harsh highs, nothing scary, no voices, no music. Starts and ends gently (fade in / fade out).
```

### 78. `sfx_scn_kichad.ogg` — Kichad mein panjon ki 'chap-chap'
- **Kahan:** G7 · कीचड़  ·  **Folder:** `HI03H04_L02_S01/assets/Audio/`
- **Size:** 1.5-3 s  ·  **Background:** -
- **Note:** Chitra aate hi dheemi awaaz mein ek baar bajega (VO ke neeche).

```
Small squishy muddy paw steps 'squelch squelch', then a happy little dog bark 'woof!'. For a children's learning app: soft, warm, clean, no harsh highs, nothing scary, no voices, no music. Starts and ends gently (fade in / fade out).
```

### 79. `sfx_scn_subah.ogg` — Subah - murga aur chidiyaan
- **Kahan:** G8 · सुबह  ·  **Folder:** `HI03H04_L02_S01/assets/Audio/`
- **Size:** 1.5-3 s  ·  **Background:** -
- **Note:** Chitra aate hi dheemi awaaz mein ek baar bajega (VO ke neeche).

```
An early-morning village: a rooster crowing in the distance, birds chirping, a gentle bright chime as the sun rises. For a children's learning app: soft, warm, clean, no harsh highs, nothing scary, no voices, no music. Starts and ends gently (fade in / fade out).
```

### 80. `sfx_scn_kisan.ogg` — Khet mein hawa, gehun ki sarsaraahat
- **Kahan:** G9 · किसान  ·  **Folder:** `HI03H04_L02_S01/assets/Audio/`
- **Size:** 1.5-3 s  ·  **Background:** -
- **Note:** Chitra aate hi dheemi awaaz mein ek baar bajega (VO ke neeche).

```
Wind over a wheat field, dry golden stalks swishing, a happy distant cow moo (very soft). For a children's learning app: soft, warm, clean, no harsh highs, nothing scary, no voices, no music. Starts and ends gently (fade in / fade out).
```

### 81. `sfx_scn_obj_aankh.ogg` — Aankh jhapakna 'blink' + lens 'ting'
- **Kahan:** T1 · «देखकर» card  ·  **Folder:** `HI03H04_L02_S01/assets/Audio/`
- **Size:** 0.5-1 s  ·  **Background:** -
- **Note:** Chitra aate hi dheemi awaaz mein ek baar bajega (VO ke neeche).

```
A cute cartoon eye blink 'blip' followed by a small glass shine 'ting'. For a children's learning app: soft, warm, clean, no harsh highs, nothing scary, no voices, no music. Starts and ends gently (fade in / fade out).
```

### 82. `sfx_scn_obj_soch.ogg` — Sochne ka 'hmm' bubble
- **Kahan:** T1 · «सोचकर» card  ·  **Folder:** `HI03H04_L02_S01/assets/Audio/`
- **Size:** 0.6-1 s  ·  **Background:** -
- **Note:** Chitra aate hi dheemi awaaz mein ek baar bajega (VO ke neeche).

```
Three soft rising bubble pops 'bloop bloop bloop' like thought bubbles appearing. For a children's learning app: soft, warm, clean, no harsh highs, nothing scary, no voices, no music. Starts and ends gently (fade in / fade out).
```

### 83. `sfx_scn_obj_kitab.ogg` — Panna palatna
- **Kahan:** G5 · vikalp tile «किताब»  ·  **Folder:** `HI03H04_L02_S01/assets/Audio/`
- **Size:** 0.4-0.7 s  ·  **Background:** -
- **Note:** Chitra aate hi dheemi awaaz mein ek baar bajega (VO ke neeche).

```
A single page flip of a paper book. For a children's learning app: soft, warm, clean, no harsh highs, nothing scary, no voices, no music. Starts and ends gently (fade in / fade out).
```

### 84. `sfx_scn_obj_icecream.ogg` — Ice-cream 'sparkle'
- **Kahan:** G5 · vikalp tile «आइसक्रीम»  ·  **Folder:** `HI03H04_L02_S01/assets/Audio/`
- **Size:** 0.4-0.7 s  ·  **Background:** -
- **Note:** Chitra aate hi dheemi awaaz mein ek baar bajega (VO ke neeche).

```
A cool, sweet sparkly chime, like something cold and yummy. For a children's learning app: soft, warm, clean, no harsh highs, nothing scary, no voices, no music. Starts and ends gently (fade in / fade out).
```

### 85. `sfx_scn_obj_topi.ogg` — Topi 'boing'
- **Kahan:** G5 · vikalp tile «टोपी»  ·  **Folder:** `HI03H04_L02_S01/assets/Audio/`
- **Size:** 0.4-0.6 s  ·  **Background:** -
- **Note:** Chitra aate hi dheemi awaaz mein ek baar bajega (VO ke neeche).

```
A small soft cartoon boing of a cap hopping. For a children's learning app: soft, warm, clean, no harsh highs, nothing scary, no voices, no music. Starts and ends gently (fade in / fade out).
```

### 86. `sfx_scn_obj_gaay.ogg` — Gaay 'moo' + ghanti
- **Kahan:** G9 · vikalp tile «गाय»  ·  **Folder:** `HI03H04_L02_S01/assets/Audio/`
- **Size:** 0.8-1.2 s  ·  **Background:** -
- **Note:** Chitra aate hi dheemi awaaz mein ek baar bajega (VO ke neeche).

```
A short friendly cow 'moo' with a small cow-bell clink. For a children's learning app: soft, warm, clean, no harsh highs, nothing scary, no voices, no music. Starts and ends gently (fade in / fade out).
```

### 87. `sfx_scn_obj_cycle.ogg` — Cycle ki ghanti
- **Kahan:** G9 · vikalp tile «साइकिल»  ·  **Folder:** `HI03H04_L02_S01/assets/Audio/`
- **Size:** 0.6-0.9 s  ·  **Background:** -
- **Note:** Chitra aate hi dheemi awaaz mein ek baar bajega (VO ke neeche).

```
A bicycle bell 'tring tring'. For a children's learning app: soft, warm, clean, no harsh highs, nothing scary, no voices, no music. Starts and ends gently (fade in / fade out).
```

### 88. `sfx_scn_obj_fasal.ogg` — Gehun ki 'swish'
- **Kahan:** G9 · vikalp tile «फसल»  ·  **Folder:** `HI03H04_L02_S01/assets/Audio/`
- **Size:** 0.5-0.8 s  ·  **Background:** -
- **Note:** Chitra aate hi dheemi awaaz mein ek baar bajega (VO ke neeche).

```
A soft swish of dry wheat stalks. For a children's learning app: soft, warm, clean, no harsh highs, nothing scary, no voices, no music. Starts and ends gently (fade in / fade out).
```

### 89. `sfx_scn_g_patang.ogg` — Tez hawa ka 'whoosh'
- **Kahan:** Khel · tez hawa  ·  **Folder:** `HI03H04_L02_S01/Swiftee_Chitra_Jasoos/assets/Audio/`
- **Size:** 1.5-3 s  ·  **Background:** -
- **Note:** Chitra aate hi dheemi awaaz mein ek baar bajega (VO ke neeche).

```
A gusty wind whoosh, leaves rustling, a kite flapping in the wind. For a children's learning app: soft, warm, clean, no harsh highs, nothing scary, no voices, no music. Starts and ends gently (fade in / fade out).
```

### 90. `sfx_scn_g_tuta.ogg` — Phooldaan tootne ki khanak (halki)
- **Kahan:** Khel · toota phooldaan  ·  **Folder:** `HI03H04_L02_S01/Swiftee_Chitra_Jasoos/assets/Audio/`
- **Size:** 1.5-3 s  ·  **Background:** -
- **Note:** Chitra aate hi dheemi awaaz mein ek baar bajega (VO ke neeche).

```
A small ceramic vase breaking 'crash-clink' heard softly, then a cat's short 'meow'. For a children's learning app: soft, warm, clean, no harsh highs, nothing scary, no voices, no music. Starts and ends gently (fade in / fade out).
```

### 91. `sfx_scn_g_rasoi.ogg` — Tawa 'chhunn' + bartan
- **Kahan:** Khel · rasoi  ·  **Folder:** `HI03H04_L02_S01/Swiftee_Chitra_Jasoos/assets/Audio/`
- **Size:** 1.5-3 s  ·  **Background:** -
- **Note:** Chitra aate hi dheemi awaaz mein ek baar bajega (VO ke neeche).

```
A roti sizzling softly on a hot tawa, a steel spoon clinking a pot, a pressure-cooker-free calm kitchen. For a children's learning app: soft, warm, clean, no harsh highs, nothing scary, no voices, no music. Starts and ends gently (fade in / fade out).
```

### 92. `sfx_scn_g_baal.ogg` — Cycle girne ki khadkhad (halki)
- **Kahan:** Khel · chot  ·  **Folder:** `HI03H04_L02_S01/Swiftee_Chitra_Jasoos/assets/Audio/`
- **Size:** 1.5-3 s  ·  **Background:** -
- **Note:** Chitra aate hi dheemi awaaz mein ek baar bajega (VO ke neeche).

```
A small bicycle falling over 'clatter', the wheel ticking as it spins slowly. For a children's learning app: soft, warm, clean, no harsh highs, nothing scary, no voices, no music. Starts and ends gently (fade in / fade out).
```

### 93. `sfx_scn_g_raat.ogg` — Raat - jhingur aur jamhaai
- **Kahan:** Khel · raat  ·  **Folder:** `HI03H04_L02_S01/Swiftee_Chitra_Jasoos/assets/Audio/`
- **Size:** 1.5-3 s  ·  **Background:** -
- **Note:** Chitra aate hi dheemi awaaz mein ek baar bajega (VO ke neeche).

```
Quiet night crickets, a soft cartoon child yawn 'aaahm'. For a children's learning app: soft, warm, clean, no harsh highs, nothing scary, no voices, no music. Starts and ends gently (fade in / fade out).
```

### 94. `sfx_scn_g_sardi.ogg` — Aag ki chatchat, thandi hawa
- **Kahan:** Khel · sardi  ·  **Folder:** `HI03H04_L02_S01/Swiftee_Chitra_Jasoos/assets/Audio/`
- **Size:** 1.5-3 s  ·  **Background:** -
- **Note:** Chitra aate hi dheemi awaaz mein ek baar bajega (VO ke neeche).

```
A small wood fire crackling, a cold wind breeze, a child's 'brrr'. For a children's learning app: soft, warm, clean, no harsh highs, nothing scary, no voices, no music. Starts and ends gently (fade in / fade out).
```

### 95. `sfx_scn_g_gila_farsh.ogg` — Daudte kadam + paani 'chhapak'
- **Kahan:** Khel · geela farsh  ·  **Folder:** `HI03H04_L02_S01/Swiftee_Chitra_Jasoos/assets/Audio/`
- **Size:** 1.5-3 s  ·  **Background:** -
- **Note:** Chitra aate hi dheemi awaaz mein ek baar bajega (VO ke neeche).

```
Quick little shoe footsteps on a tiled corridor, then a soft 'splish' of a water puddle and a teacher's gentle 'shh' (no words). For a children's learning app: soft, warm, clean, no harsh highs, nothing scary, no voices, no music. Starts and ends gently (fade in / fade out).
```

### 96. `sfx_scn_puzzle_picture.ogg` — Mele ki chahal-pahal
- **Kahan:** Khel ka ant · mela  ·  **Folder:** `HI03H04_L02_S01/Swiftee_Chitra_Jasoos/assets/Audio/`
- **Size:** 4-6 s  ·  **Background:** -
- **Note:** Chitra aate hi dheemi awaaz mein ek baar bajega (VO ke neeche).

```
A happy village fair: a merry-go-round tune box, children laughing, a toy whistle, balloons, a distant dhol beat. For a children's learning app: soft, warm, clean, no harsh highs, nothing scary, no voices, no music. Starts and ends gently (fade in / fade out).
```


## SFX & Music

Khel ki awaazein aur sangeet - '_tools/game/kit/' folder mein daalein (wahan se khel mein copy hoti hain).

### 97. `bgm_chitra_jasoos.ogg` — Khel ka halka sangeet (loop)
- **Kahan:** Puzzle khel  ·  **Folder:** `_tools/game/kit/`
- **Size:** 60-90 s, loop  ·  **Background:** -
- **Note:** Dheemi awaaz par bajega; VO ke waqt aur dheema ho jaata hai.

```
A light, curious, playful background music loop for a children's detective puzzle game: soft pizzicato strings, a gentle marimba and a little Indian flute melody, slow and calm (about 90 bpm), tiptoe-like, never scary. No vocals. Loops seamlessly.
```

### 98. `sfx_gm_piece_fly.ogg` — Tukda udkar board ki taraf jaata hai
- **Kahan:** Puzzle khel  ·  **Folder:** `_tools/game/kit/`
- **Size:** 0.6-0.8 s  ·  **Background:** -

```
A short, soft, magical 'whoosh' with a light sparkle tail for a children's game, rising in pitch, friendly.
```

### 99. `sfx_gm_piece_snap.ogg` — Tukda board mein 'khat' se baithta hai
- **Kahan:** Puzzle khel  ·  **Folder:** `_tools/game/kit/`
- **Size:** 0.3 s  ·  **Background:** -

```
A short, satisfying wooden 'click-clack' of a jigsaw piece snapping into place, with a tiny bright chime after it.
```

### 100. `sfx_gm_correct.ogg` — Sahi jawaab
- **Kahan:** Puzzle khel  ·  **Folder:** `_tools/game/kit/`
- **Size:** 0.6-0.9 s  ·  **Background:** -

```
A bright, happy three-note rising chime for a correct answer in a children's game, xylophone, cheerful.
```

### 101. `sfx_gm_wrong.ogg` — Galat jawaab (naram)
- **Kahan:** Puzzle khel  ·  **Folder:** `_tools/game/kit/`
- **Size:** 0.4-0.6 s  ·  **Background:** -

```
A soft, gentle two-note 'boop-boop' going down for a wrong answer in a children's game - kind, never harsh or scary.
```

### 102. `sfx_gm_magnify.ogg` — Chitra mein sanket par tap
- **Kahan:** Puzzle khel  ·  **Folder:** `_tools/game/kit/`
- **Size:** 0.3 s  ·  **Background:** -

```
A short, light 'bloop' with a tiny lens-shine sparkle, for tapping a spot in a picture in a children's game.
```

### 103. `sfx_gm_puzzle_done.ogg` — Puzzle poori! (fanfare)
- **Kahan:** Puzzle khel - ant  ·  **Folder:** `_tools/game/kit/`
- **Size:** 2-3 s  ·  **Background:** -

```
A joyful short fanfare for completing a puzzle in a children's game: a rising marimba run, a bright brass 'ta-da', confetti pops and a short happy cheer of children.
```

### 104. `sfx_gm_tap.ogg` — Button tap
- **Kahan:** Puzzle khel  ·  **Folder:** `_tools/game/kit/`
- **Size:** 0.15 s  ·  **Background:** -

```
A soft, rounded UI tap 'pop' for a children's game.
```

