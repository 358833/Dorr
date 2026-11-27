# 204 条真实视频提示词（优化版）

共 222 条，第二次优化于 2026-11-27；2026-11-27 全量迁移后编号为 224–445（旧编号 1–223，对照见 id-mapping-2026-11-27.json）。204 条为截图示例提示词（迁移后 isExample 已重置为 false），18 条为 li 自己的真实提示词（含 4 条通用模块）。

本文件展示的是空间当前正文（即优化版，optimized_body）。迁移前原文完整保留在 prompts.json 的 `original_body` 字段中，未做任何改动。

优化原则（第二次）：只加画质与电影感——4K、真人电影实拍质感、ARRI ALEXA 35 电影质感、低饱和柔和对比、色彩克制、保留真实细节、自然光、适当胶片颗粒、环境声；单镜头提示词可加一镜到底，多镜头/多段提示词保持原结构。主题、场景、动作、人物、语言、分类、画幅与时长全部保留；列车/隧道/阿尔卑斯场景不套用到其他提示词；长度控制在原文约 1.5 倍以内（平均 1.32 倍，最高 1.49 倍）。4 条通用模块（通用画质增强、真人细节增强、专业电影运镜、通用负面提示词）仅轻微润色，未并入其他提示词。

改动统计：大改 54 条，轻改 162 条，近原样 6 条。

## 古风 / 历史（22 条）

### 224. 唐长安 vlog 20 秒

- 语言：mixed｜画幅：9:16｜时长：20 秒｜日期：2026-11-27

Format: 20-second vertical 9:16 lifestyle vlog, photorealistic historical environment, natural handheld smartphone-style filming, authentic Mandarin dialogue with ambient market sounds. Scene: a young woman in Tang dynasty hanfu holds the phone at arm's length in Chang'an's West Market at dawn, silk stalls and Hu merchants unloading spices behind her. She whispers to the camera like a modern vlogger: 「家人们，带你们逛一千三百年前的早市。」 Cut to her bargaining for a Persian glass cup, tasting a hot hu bing and burning her tongue, laughing. A camel bell rings past frame. Golden morning light, dust in the air, shallow depth of field, real skin texture, no filters, no subtitles, continuous selfie framing with slight walking bounce, 4K smartphone texture, low-saturation soft contrast, subtle film grain, preserved real detail.

### 237. 宋朝市集叫卖 vlog

- 语言：mixed｜画幅：9:16｜时长：25 秒｜日期：2026-11-27

Vertical 9:16 photorealistic vlog set in a Song dynasty market street: a tea-seller films himself selfie-style walking past noodle stalls and lantern shops, shouting his wares in Mandarin with a Bianjing accent, crowd noise, wooden signboards swaying, natural daylight, handheld smartphone realism, 4K phone texture, soft natural light, low-saturation gentle contrast, subtle film grain.

### 250. 汉服园林漫步

- 语言：en｜画幅：9:16｜时长：15 秒｜日期：2026-11-27

Photorealistic vertical video: a woman in pale-green Ming dynasty hanfu walks slowly through a Suzhou garden, trailing her hand over a carved stone railing, koi pond reflections, bamboo shadows on white walls, soft overcast light, gentle tracking shot, serene classical mood, 4K, ARRI ALEXA 35 cinematic texture, low-saturation soft contrast, fine film grain.

### 262. 唐宫夜宴一角

- 语言：en｜画幅：16:9｜时长：18 秒｜日期：2026-11-27

Cinematic wide shot inside a Tang dynasty palace banquet: dancers in flowing sleeves perform in the hall center, officials at low tables with bronze cups, hundreds of candles, drifting incense smoke, rich red and gold palette, slow dolly-in, photorealistic historical detail, 4K, ARRI ALEXA 35 cinematic texture, low-saturation soft contrast, fine film grain.

### 274. 明制婚礼迎亲

- 语言：mixed｜画幅：16:9｜时长：30 秒｜日期：2026-11-27

Photorealistic Ming dynasty wedding procession: red sedan chair carried through a Jiangnan alley, suona and drums, the bride's embroidered veil glimpsed through the curtain, villagers scattering flower petals, morning light, documentary handheld style with Mandarin ambient chatter, 4K, low-saturation soft contrast, fine film grain, natural light.

### 286. 江南烟雨乌篷船

- 语言：en｜画幅：16:9｜时长：20 秒｜日期：2026-11-27

A black-awning boat glides through a misty Jiangnan water town canal in 4K, live-action cinematic quality with an ARRI ALEXA 35 look: an old boatman rows standing at the stern, white walls and black tiles reflected in green water, fine rain ripples, ink-painting atmosphere, photorealistic, slow lateral tracking, soft natural light, restrained color.

### 296. 敦煌壁画活起来

- 语言：en｜画幅：9:16｜时长：15 秒｜日期：2026-11-27

A Mogao cave mural gradually comes alive in 4K, cinematic live-action quality: a flying apsara detaches from the wall in flowing ribbons, mineral pigments turning into real silk and skin, dust motes in a shaft of light, reverent museum quiet, seamless morph from painting to photorealistic figure, soft natural light, restrained color, fine detail.

### 306. 兵马俑苏醒瞬间

- 语言：en｜画幅：16:9｜时长：12 秒｜日期：2026-11-27

Photorealistic in 4K, ARRI ALEXA 35 cinematic quality: in the Terracotta Army pit at night, one warrior's eyes slowly open, clay cracks flake off revealing skin beneath, torchlight flicker, absolute silence except falling dust, epic restrained tension, no dialogue, fine detail.

### 316. 三国赤壁江雾

- 语言：zh｜画幅：16:9｜时长：20 秒｜日期：2026-11-27

电影感横屏，4K 电影质感：长江赤壁清晨大雾，战船桅杆在雾中若隐若现，一名谋士立于船头，羽扇轻摇，江水声与远处号角，中文旁白低沉念白，写实历史质感，雾气流动真实、细腻胶片颗粒。

### 326. 大唐不夜城夜游

- 语言：mixed｜画幅：9:16｜时长：22 秒｜日期：2026-11-27

Vertical night vlog in a Tang-style ancient street, in 4K natural handheld quality: lanterns in rows, a performer dressed as a Tang poet recites to the camera in Mandarin, street snacks steaming, crowds in hanfu, warm golden light everywhere, energetic handheld selfie segments mixed with wide establishing shots, restrained color, real street ambient sound.

### 335. 宋代点茶特写

- 语言：zh｜画幅：9:16｜时长：14 秒｜日期：2026-11-27

特写竖屏，4K 真人电影实拍质感：宋代点茶全过程，茶筅快速击拂，茶汤表面浮现白色沫饽，茶艺师在沫上以茶粉作画，一盏茶的工夫拉花成山水，环境安静，只有击拂声与水声，画面写实细腻，自然光。

### 344. 古代书院晨读

- 语言：zh｜画幅：16:9｜时长：16 秒｜日期：2026-11-27

清晨的古代书院，少年学子们齐声朗读，声音在木质讲堂里回响，夫子踱步其间，阳光从格窗斜射入室， dust 在光束中漂浮，中文朗读声真实自然，纪录片质感。4K 真人实拍，低饱和柔和对比，自然光，胶片颗粒细腻。

### 352. 塞上牧歌

- 语言：en｜画幅：16:9｜时长：18 秒｜日期：2026-11-27

Photorealistic steppe scene in northern frontier style: a herder in historical nomad dress gallops across autumn grassland driving sheep, dust trailing, distant beacon tower on the ridge, vast sky, epic but documentary realism. 4K, subtle film grain.

### 358. 宫廷御膳房

- 语言：mixed｜画幅：9:16｜时长：15 秒｜日期：2026-11-27

Vertical video inside an imperial kitchen: chefs in period dress plate an elaborate roast duck, steam and knife work in close-up, a eunuch taster nods approval, Mandarin kitchen shouts in the background, rich warm firelight, photorealistic food detail. 4K live-action, soft muted grade, subtle film grain.

### 364. 江南造船厂

- 语言：zh｜画幅：16:9｜时长：20 秒｜日期：2026-11-27

纪录片风格：明代江南造船厂，工匠们合力敲打船钉，木屑飞溅，新船龙骨在船坞中成形，号子声整齐，江面在远处闪光，写实历史场景，横屏。4K 电影实拍质感，低饱和柔和对比，自然光，环境声真实。

### 368. 茶马古道驼队

- 语言：en｜画幅：16:9｜时长：24 秒｜日期：2026-11-27

A tea-horse caravan crosses a misty mountain pass at dawn: mules loaded with tea bricks, bells jingling, a handler leads the line along a cliff path, clouds below the trail, photorealistic, epic scale, natural sound. 4K, muted grade, subtle film grain.

### 372. 丝路驼队黄昏

- 语言：en｜画幅：16:9｜时长：18 秒｜日期：2026-11-27

Silk Road camel caravan at golden hour: long shadows across desert dunes, a merchant in Tang-era dress checks his map scroll, wind lifting sand, warm cinematic grade, photorealistic. 4K, subtle film grain.

### 376. 元宵灯会猜灯谜

- 语言：mixed｜画幅：9:16｜时长：16 秒｜日期：2026-11-27

Vertical Lantern Festival scene: a girl in Song dynasty dress stands on tiptoe to read a riddle lantern, crowds with rabbit lanterns pass by, she turns to the camera and asks the riddle in Mandarin, festive warm glow, photorealistic night market. 4K live-action, soft muted grade, warm lantern light, subtle film grain.

### 380. 端午龙舟竞渡

- 语言：zh｜画幅：16:9｜时长：15 秒｜日期：2026-11-27

横屏纪实：端午龙舟竞渡，鼓声急促，桨手动作整齐，水花四溅，岸边人群欢呼，航拍与近景交替，中文现场声，阳光明亮，真实热闹。4K 电影实拍质感，低饱和柔和对比，自然光，现场声真实。

### 384. 中秋宫宴赏月

- 语言：en｜画幅：16:9｜时长：18 秒｜日期：2026-11-27

Mid-Autumn palace banquet under a huge full moon: nobles at low tables with mooncakes and osmanthus wine, a dancer performs with long sleeves in the courtyard center, lanterns reflected in a pond, elegant and quiet, photorealistic. 4K ARRI ALEXA 35 cinematic look, muted grade, soft moonlight, subtle film grain.

### 388. 冬至饺子宴

- 语言：zh｜画幅：9:16｜时长：14 秒｜日期：2026-11-27

竖屏生活气息：北方冬至夜，一家人围坐包饺子，奶奶擀皮手法利落，孩子把硬币包进饺子，热气糊了镜头又散开，中文家常对话，暖黄灯光，写实温馨。4K 电影实拍质感，低饱和柔和对比，暖黄自然光，胶片颗粒细腻。

### 392. 清代茶馆说书

- 语言：zh｜画幅：4:3｜时长：20 秒｜日期：2026-11-27

老茶馆里说书人醒木一拍，全场安静，茶客们端着盖碗茶听得入神，说书人讲到关键处戛然而止，中文原声，木质桌椅与窗外市声，复古 4:3 画幅，纪录片质感。4K 电影实拍质感，低饱和柔和对比，自然光。

## 男友 POV（39 条）

### 225. 便利店夜宵 POV

- 语言：en｜画幅：9:16｜时长：10 秒｜日期：2026-11-27

POV from the boyfriend's perspective: late-night convenience store, his hand reaching for two cups of instant noodles while his girlfriend in an oversized hoodie points at the onigiri shelf, fluorescent light, candid smartphone footage, playful Mandarin banter, vertical 9:16, 4K phone texture, natural color, soft contrast, fine film grain, crisp ambient sound.

### 238. 咖啡店拉花 POV

- 语言：en｜画幅：9:16｜时长：12 秒｜日期：2026-11-27

Boyfriend POV across a small café table: girlfriend watches the barista pour latte art, steam rising, she slides the cup toward the camera and smiles, warm afternoon window light, shallow depth of field, handheld realism, 4K, low-saturation soft contrast, fine film grain, natural light.

### 251. 雨天共伞 POV

- 语言：en｜画幅：9:16｜时长：15 秒｜日期：2026-11-27

POV under one umbrella on a rainy evening street: girlfriend squeezes closer to stay dry, neon reflections on wet pavement, raindrops on the umbrella edge, camera slightly tilted as they dodge puddles together, cinematic yet candid, 4K, low-saturation soft contrast, fine film grain, natural neon light.

### 263. 海边日落 POV

- 语言：en｜画幅：9:16｜时长：14 秒｜日期：2026-11-27

Boyfriend POV walking barefoot along the shoreline at sunset, girlfriend runs ahead and turns back laughing, golden light on wet sand, waves washing over footprints, hair blowing in the sea breeze, dreamy handheld motion, 4K, low-saturation soft contrast, fine film grain, natural golden light.

### 275. 旋转木马 POV

- 语言：en｜画幅：9:16｜时长：12 秒｜日期：2026-11-27

POV from the horse next to hers at a night carnival carousel: girlfriend in a pastel dress waves at the camera as the ride spins, string lights blurring into bokeh, joyful laughter, whimsical warm tones, 4K, low-saturation soft contrast, fine film grain, natural carnival light.

### 287. 超市推车 POV

- 语言：en｜画幅：9:16｜时长：10 秒｜日期：2026-11-27

Boyfriend POV pushing a shopping cart while girlfriend sits inside it holding a bag of oranges, supermarket aisles sliding past, she points at snacks like a kid, bright fluorescent light, spontaneous and funny smartphone style, crisp phone-camera detail, natural color, real ambient supermarket sound, vertical one continuous shot.

### 297. 厨房做饭 POV

- 语言：mixed｜画幅：9:16｜时长：13 秒｜日期：2026-11-27

POV in a cozy home kitchen in 4K, natural handheld camera quality: girlfriend in an apron tastes soup from a ladle and offers the camera a spoonful, steam fogging the lens briefly, evening warm light, homey and intimate, natural handheld shake, soft restrained color, real kitchen ambient sound, a line of Mandarin: 「你尝尝，咸不咸？」

### 307. 公园野餐 POV

- 语言：en｜画幅：9:16｜时长：12 秒｜日期：2026-11-27

Boyfriend POV lying on a picnic blanket in 4K, live-action cinematic quality: girlfriend feeds him a strawberry, picnic basket and lemonade beside them, dappled sunlight through plane trees, gentle breeze moving the blanket corner, relaxed weekend mood, soft natural light, restrained color, real ambient sound.

### 317. 旧书店 POV

- 语言：en｜画幅：9:16｜时长：11 秒｜日期：2026-11-27

POV following girlfriend through a narrow old bookstore in 4K, live-action cinematic quality: she pulls a book from a high shelf and dust floats in a shaft of light, she reads a line aloud to the camera, quiet literary atmosphere, soft natural light, restrained color, fine detail.

### 327. 猫咖一下午 POV

- 语言：en｜画幅：9:16｜时长：12 秒｜日期：2026-11-27

Boyfriend POV at a cat café in 4K, natural phone-camera quality: girlfriend crouches with a feather toy while three cats circle her, one cat jumps toward the camera, soft indoor light, giggles and gentle meows, candid vertical video, restrained color, one continuous shot.

### 336. 滑冰场 POV

- 语言：en｜画幅：9:16｜时长：13 秒｜日期：2026-11-27

POV holding girlfriend's hands while skating backward on an ice rink, she wobbles and laughs, colored lights around the rink, breath visible in cold air, joyful winter date energy. 4K live-action, soft muted grade, natural light, one continuous shot.

### 345. 烘焙课 POV

- 语言：en｜画幅：9:16｜时长：11 秒｜日期：2026-11-27

Boyfriend POV in a baking studio: girlfriend pipes cream onto a cake and smears a dot on the camera lens playfully, flour dust in the air, pastel aprons, sweet and lighthearted. 4K live-action, soft natural light, muted pastel grade, subtle film grain.

### 353. 夜市小吃 POV

- 语言：mixed｜画幅：9:16｜时长：14 秒｜日期：2026-11-27

POV strolling a night market with girlfriend: she holds up grilled squid and corn for the camera to 'taste', steam and neon signs, crowd sounds, she says in Mandarin 「这个你肯定喜欢」, vibrant handheld street footage. 4K live-action, restrained grade, real street ambience, one continuous shot.

### 359. 摩天轮 POV

- 语言：en｜画幅：9:16｜时长：15 秒｜日期：2026-11-27

Boyfriend POV inside a Ferris wheel cabin at dusk: girlfriend presses against the glass pointing at the city lights below, cabin sways gently, romantic orange-blue twilight. 4K live-action, soft muted grade, natural twilight light, one continuous shot.

### 365. 樱花大道 POV

- 语言：en｜画幅：9:16｜时长：12 秒｜日期：2026-11-27

POV walking hand in hand under cherry blossom trees, girlfriend catches falling petals and shows them to the camera, soft pink light, spring breeze, slow romantic pace. 4K live-action, soft muted grade, natural spring light, one continuous shot.

### 369. 银杏林 POV

- 语言：en｜画幅：9:16｜时长：12 秒｜日期：2026-11-27

Boyfriend POV in a golden ginkgo avenue in late autumn: girlfriend kicks up fallen leaves toward the camera, golden hour glow, crisp air, cinematic color grade. 4K live-action, soft muted grade, natural golden-hour light.

### 373. 雪夜路灯 POV

- 语言：en｜画幅：9:16｜时长：11 秒｜日期：2026-11-27

POV on a snowy street at night: girlfriend catches snowflakes on her tongue under a streetlamp, snow settling on her scarf, quiet muffled city sounds, warm lamp halo. 4K live-action, soft muted grade, warm lamp light, one continuous shot.

### 377. 车站告别 POV

- 语言：mixed｜画幅：9:16｜时长：16 秒｜日期：2026-11-27

Boyfriend POV at a train station platform: girlfriend hugs the camera goodbye saying 「到了给我打电话」, train doors beeping, she runs alongside the window waving as it departs, bittersweet cinematic mood. 4K photorealistic live-action, soft muted grade, natural platform light, subtle film grain.

### 381. 生日惊喜 POV

- 语言：en｜画幅：9:16｜时长：13 秒｜日期：2026-11-27

POV carrying a birthday cake with lit candles into a dark living room, girlfriend gasps and covers her mouth, friends cheer off-camera, warm candlelight on her face, heartfelt moment. 4K live-action, soft muted grade, warm candlelight, one continuous shot.

### 385. 电影院 POV

- 语言：en｜画幅：9:16｜时长：10 秒｜日期：2026-11-27

Boyfriend POV in a dark cinema: girlfriend steals popcorn from the bucket on his lap and reacts to a jump scare, screen light flickering across her face, cozy date night. 4K live-action, soft muted grade, natural screen light, one continuous shot.

### 389. 单车后座 POV

- 语言：en｜画幅：9:16｜时长：12 秒｜日期：2026-11-27

POV riding a bicycle with girlfriend on the back seat holding his waist, riverside path at golden hour, her scarf fluttering, carefree laughter, gentle camera sway. 4K live-action, soft muted grade, natural golden-hour light.

### 393. 露营帐篷 POV

- 语言：en｜画幅：9:16｜时长：14 秒｜日期：2026-11-27

Boyfriend POV unzipping a tent at dawn: girlfriend sits outside with a mug of coffee, mist over the lake, campfire smoke, peaceful mountain morning. 4K live-action, natural light, one continuous shot.

### 396. 海边烟花 POV

- 语言：en｜画幅：9:16｜时长：13 秒｜日期：2026-11-27

POV watching fireworks over the sea, girlfriend silhouetted against bursts of color, she turns and shouts something lost in the boom, summer festival dress, magical night. 4K live-action, natural light, one continuous shot.

### 399. 圣诞集市 POV

- 语言：en｜画幅：9:16｜时长：12 秒｜日期：2026-11-27

Boyfriend POV at a Christmas market: girlfriend holds two mugs of hot chocolate, fairy lights and wooden stalls, she picks a gingerbread heart for the camera, festive and warm. 4K live-action, natural light, one continuous shot.

### 402. 跨年倒数 POV

- 语言：mixed｜画幅：9:16｜时长：12 秒｜日期：2026-11-27

POV at a rooftop countdown party: girlfriend counts down with the crowd in Mandarin and hugs the camera at zero, confetti falling, city skyline sparkling, euphoric New Year energy. 4K live-action, natural night light, one continuous shot.

### 405. 温泉旅馆 POV

- 语言：en｜画幅：9:16｜时长：14 秒｜日期：2026-11-27

Boyfriend POV in a Japanese-style inn courtyard: girlfriend in a yukata walks ahead through light snow toward the open-air bath steam, lanterns glowing, serene winter stillness. 4K live-action, natural light, one continuous shot.

### 408. 樱花树下读书 POV

- 语言：en｜画幅：9:16｜时长：11 秒｜日期：2026-11-27

POV approaching girlfriend reading under a blooming cherry tree, she looks up and marks her page with a petal, soft spring light, quiet romantic slice of life. 4K live-action, natural light, one continuous shot.

### 411. 雨后街道 POV

- 语言：en｜画幅：9:16｜时长：10 秒｜日期：2026-11-27

Boyfriend POV after rain: girlfriend jumps over puddles in yellow boots and splashes toward the camera, a faint rainbow in the sky, fresh bright colors. 4K live-action, natural light, one continuous shot.

### 414. 天台晚风 POV

- 语言：en｜画幅：9:16｜时长：12 秒｜日期：2026-11-27

POV on a rooftop at blue hour: girlfriend leans on the railing with two cans of soda, city lights flickering on, evening breeze in her hair, youthful and free. 4K live-action, natural light, one continuous shot.

### 416. 花市清晨 POV

- 语言：en｜画幅：9:16｜时长：11 秒｜日期：2026-11-27

Boyfriend POV in an early-morning flower market: girlfriend holds a bunch of sunflowers bigger than her face, vendors arranging buckets, fresh colors and morning light. 4K live-action, natural light, one continuous shot.

### 418. 陶艺工坊 POV

- 语言：en｜画幅：9:16｜时长：12 秒｜日期：2026-11-27

POV across a pottery wheel: girlfriend shapes a clay bowl, hands muddy, she laughs when it wobbles, sunlight through workshop windows, earthy calm mood. 4K live-action, natural light, one continuous shot.

### 420. 画展 POV

- 语言：en｜画幅：9:16｜时长：11 秒｜日期：2026-11-27

Boyfriend POV in a quiet gallery: girlfriend stands before a huge abstract painting and mimics its pose for the camera, minimalist white space, soft footsteps, playful elegance. 4K live-action, natural light, one continuous shot.

### 421. 音乐节草坪 POV

- 语言：en｜画幅：9:16｜时长：13 秒｜日期：2026-11-27

POV on a festival lawn at sunset: girlfriend dances with a glow stick as the stage lights flare, crowd singing along, summer night energy. 4K live-action, natural light, one continuous shot.

### 422. 渔港清晨 POV

- 语言：en｜画幅：9:16｜时长：12 秒｜日期：2026-11-27

Boyfriend POV at a fishing harbor at dawn: girlfriend in a fisherman's jacket helps pull a net, seagulls circling, boats returning, salty morning light. 4K live-action, natural light, one continuous shot.

### 423. 山间民宿 POV

- 语言：en｜画幅：9:16｜时长：13 秒｜日期：2026-11-27

POV on a mountain guesthouse balcony: girlfriend stretches as clouds drift below the railing, birdsong, tea steaming on the table, slow healing morning. 4K live-action, natural light, one continuous shot.

### 424. 城市夜景餐厅 POV

- 语言：en｜画幅：9:16｜时长：12 秒｜日期：2026-11-27

Boyfriend POV at a window table in a high-rise restaurant: girlfriend raises a glass with the night skyline behind her, candlelight, elegant and romantic. 4K live-action, natural light, one continuous shot.

### 425. 樱花电车 POV

- 语言：en｜画幅：9:16｜时长：12 秒｜日期：2026-11-27

POV inside a tram passing cherry blossom tunnels, girlfriend by the window catching petals drifting in, spring light flickering through branches, nostalgic mood. 4K live-action, natural light, one continuous shot.

### 426. 海岛浮潜 POV

- 语言：en｜画幅：9:16｜时长：14 秒｜日期：2026-11-27

Boyfriend POV snorkeling: girlfriend in a mask waves underwater and points at a sea turtle, sun rays through turquoise water, bubbles rising, tropical clarity. 4K live-action, natural light, one continuous shot.

### 427. 枫叶庭院 POV

- 语言：en｜画幅：9:16｜时长：12 秒｜日期：2026-11-27

POV in a Japanese garden in autumn: girlfriend in a kimono-style coat gathers red maple leaves and tosses them toward the camera, koi in the pond below, serene and painterly. 4K live-action, natural light, one continuous shot.

## 多镜头卡点（参考图模板）（31 条）

### 226. 四季换装卡点模板

- 语言：en｜画幅：9:16｜时长：12 秒｜日期：2026-11-27

Multi-shot beat-cut template using the four reference photos of the same outfit in different colors: snap fingers on beat 1 spring park, beat 2 summer beach, beat 3 autumn maple street, beat 4 winter snow; same pose and framing each cut, seamless match-cut transitions, energetic pop music rhythm, vertical 9:16, 4K, restrained color grade, sharp match-cut detail, natural light in each season, clean rhythmic sound.

### 239. 旅行地标九连拍

- 语言：en｜画幅：9:16｜时长：15 秒｜日期：2026-11-27

Beat-cut travel template based on the reference landmark photos: the subject jumps in front of nine city landmarks, each landing synced to the drum beat, identical jump pose across cuts, bright daylight, fast joyful pacing, vertical format, 4K, crisp detail, natural daylight, restrained color grade.

### 252. 美食探店卡点

- 语言：mixed｜画幅：9:16｜时长：10 秒｜日期：2026-11-27

Multi-shot food template using reference dish photos: chopsticks lift noodles on beat 1, cheese pull on beat 2, dessert spoon crack on beat 3, final table spread reveal; mouth-watering close-ups, warm restaurant light, Mandarin caption style kept out of frame, rhythmic cuts, 4K, warm restrained grade, fine film grain, preserved food texture.

### 264. 汉服变装卡点

- 语言：zh｜画幅：9:16｜时长：12 秒｜日期：2026-11-27

参考图模板：日常装扮对镜自拍起手，鼓点一响转场至汉服全妆，广袖一甩接园林全景，再卡点切回特写回眸，三段同机位匹配剪辑，竖屏，国风音乐节奏，4K 画质，色彩克制，自然光，保留真实细节。

### 276. 城市夜景跑酷卡点

- 语言：en｜画幅：9:16｜时长：14 秒｜日期：2026-11-27

Neon night city template from reference frames: subject runs toward camera, each footstep lands on a beat, background shifts between neon alleys, rooftop and subway entrance, motion blur trails, cyberpunk color, vertical, 4K, restrained neon grade, fine detail, crisp rhythmic sound.

### 288. 校园青春卡点

- 语言：zh｜画幅：9:16｜时长：12 秒｜日期：2026-11-27

参考图多镜头模板，4K 真人电影实拍质感：教室、操场、图书馆、天台四个场景，同一人物同一动作（抬头微笑）在不同场景间卡点切换，阳光明亮，青春气息，保留真实细节，竖屏 9:16。

### 298. 海岛度假卡点

- 语言：en｜画幅：9:16｜时长：13 秒｜日期：2026-11-27

Island vacation beat-cut template using reference beach photos, in 4K live-action cinematic quality: sunglasses snap transition, coconut toast, cliff jump freeze-frame, sunset silhouette spin; each shot lands on the chorus beat, turquoise and coral palette, soft natural light, restrained color, crisp real detail.

### 308. 复古胶片卡点

- 语言：en｜画幅：4:3｜时长：11 秒｜日期：2026-11-27

Retro film template from reference portraits, in 4K with authentic film texture: flash-photo style cuts on every beat, 4:3 frame with film grain and date stamp, outfits change per cut while the pose stays, nostalgic 90s magazine mood, restrained color, crisp detail.

### 318. 婚礼跟拍卡点

- 语言：mixed｜画幅：16:9｜时长：15 秒｜日期：2026-11-27

Wedding highlight template using reference stills, in 4K live-action cinematic quality with an ARRI ALEXA 35 look: ring close-up, veil toss, first look, confetti walk — four beats matched to the music swell, cinematic warm grade, Mandarin vows audible softly under the music, horizontal 16:9, restrained color, fine film grain.

### 328. 宠物变装卡点

- 语言：en｜画幅：9:16｜时长：9 秒｜日期：2026-11-27

Pet costume beat-cut template from reference photos, in 4K crisp live-action quality: a cat in four tiny outfits, head tilt synced to each beat, final shot all outfits in a split-screen grid, soft studio light, adorable and crisp, restrained color, fine detail.

### 337. 滑雪卡点混剪

- 语言：en｜画幅：16:9｜时长：14 秒｜日期：2026-11-27

Ski montage template based on reference action frames: carve left on beat 1, powder spray on beat 2, chairlift laugh on beat 3, summit panorama finale; GoPro perspective mixed with drone shots, crisp alpine light. 4K cinematic look, restrained color, natural light, real ambient mountain sound.

### 346. 潜水卡点模板

- 语言：en｜画幅：9:16｜时长：12 秒｜日期：2026-11-27

Underwater beat-cut template using reference dive photos: bubble ring on beat 1, turtle pass on beat 2, coral garden glide on beat 3, surface sunburst ending; blue-green grade, serene rhythm. 4K cinematic look, natural underwater light, restrained color, real ambient water sound.

### 354. 露营星空卡点

- 语言：en｜画幅：16:9｜时长：13 秒｜日期：2026-11-27

Camping template from reference frames: tent zip on beat 1, campfire spark on beat 2, marshmallow pull on beat 3, Milky Way timelapse finale; warm firelight against deep blue night. 4K cinematic look, natural light, real ambient sound.

### 360. 音乐节现场卡点

- 语言：en｜画幅：9:16｜时长：12 秒｜日期：2026-11-27

Festival crowd template using reference stage photos: hands up on the drop, confetti cannon sync, singer close-up, crowd wave; strobing stage light, euphoric pacing, vertical. 4K live-action, restrained grade, real crowd ambience, sharp detail.

### 366. 圣诞变装卡点

- 语言：en｜画幅：9:16｜时长：10 秒｜日期：2026-11-27

Christmas outfit template from reference portraits: plain sweater snap to elf costume, reindeer headband, Santa dress, final group pose by the tree; jingle beat sync, cozy warm light. 4K live-action, soft warm grade, natural cozy light, real festive ambience.

### 370. 万圣节变装卡点

- 语言：zh｜画幅：9:16｜时长：10 秒｜日期：2026-11-27

参考图模板：素颜对镜，鼓点起依次切换女巫、吸血鬼、小丑、幽灵四套妆造，每次切换伴随烛光闪烁，南瓜灯背景，竖屏，节奏紧凑。4K 电影感，烛光柔和，色彩克制。

### 374. 新年红装卡点

- 语言：mixed｜画幅：9:16｜时长：11 秒｜日期：2026-11-27

New Year template using reference red-outfit photos: red sweater, qipao, red coat, final fireworks rooftop shot; each cut on firecracker beats, Mandarin greeting shouted on the last frame, festive gold-red palette. 4K live-action, gold-red palette kept restrained, real firecracker ambience.

### 378. 樱花季卡点

- 语言：en｜画幅：9:16｜时长：12 秒｜日期：2026-11-27

Cherry blossom template from reference frames: petal catch, umbrella spin, picnic wave, train window pass — four beats in soft pink grade, dreamy spring pacing. 4K live-action, soft pink grade, natural spring light.

### 382. 枫叶季卡点

- 语言：en｜画幅：9:16｜时长：12 秒｜日期：2026-11-27

Autumn maple template using reference photos: leaf toss on beat 1, scarf wrap on beat 2, hot tea steam on beat 3, temple steps wide shot finale; amber grade, cozy rhythm. 4K live-action, amber grade kept restrained, natural light.

### 386. 雪景卡点模板

- 语言：en｜画幅：9:16｜时长：12 秒｜日期：2026-11-27

Snow scene beat-cut template from reference frames: snowball throw, ice skate glide, cabin window wave, hot spring steam finale; white-blue palette with warm accents. 4K live-action, palette kept restrained, natural light, real winter ambience.

### 390. 沙漠旅拍卡点

- 语言：en｜画幅：16:9｜时长：14 秒｜日期：2026-11-27

Desert travel template using reference dune photos: scarf wave on beat 1, dune run on beat 2, camel silhouette on beat 3, sunset camp wide finale; golden cinematic grade. 4K live-action, golden grade kept restrained, natural light.

### 394. 草原骑马卡点

- 语言：zh｜画幅：16:9｜时长：13 秒｜日期：2026-11-27

参考图模板：上马、慢跑、疾驰、勒马回望四段卡点，草原与远山背景递进，鼓点与马蹄声同步，横屏，辽阔明亮。4K 电影质感，自然光，胶片颗粒。

### 397. 古镇夜游卡点

- 语言：mixed｜画幅：9:16｜时长：12 秒｜日期：2026-11-27

Ancient town night template from reference frames: lantern light-up on beat 1, bridge crossing on beat 2, boat lantern release on beat 3, street food close-up finale; warm reflections on canal water, Mandarin street ambience. 4K cinematic texture, natural light, ambient sound.

### 400. 港风复古卡点

- 语言：zh｜画幅：4:3｜时长：11 秒｜日期：2026-11-27

参考图港风模板：茶餐厅、霓虹街道、电车、唱片店四场景卡点切换，人物同姿势不同造型，胶片颗粒与偏绿调色，4:3 画幅，粤语老歌节奏。4K 电影质感，自然光。

### 403. 运动燃剪卡点

- 语言：en｜画幅：16:9｜时长：12 秒｜日期：2026-11-27

Sports hype template using reference action frames: sprint start, slam dunk freeze, boxing combo, finish-line roar — each impact synced to the bass drop, high contrast grade, adrenaline pacing. 4K cinematic texture, natural light.

### 406. 汽车旅拍卡点

- 语言：en｜画幅：16:9｜时长：13 秒｜日期：2026-11-27

Road trip template from reference car photos: key turn on beat 1, window hair-blow shot on beat 2, gas station snack run on beat 3, coastal highway drone finale; sunny nostalgic grade. 4K cinematic texture, natural light, ambient sound.

### 409. 舞台灯光卡点

- 语言：en｜画幅：9:16｜时长：10 秒｜日期：2026-11-27

Stage light template using reference performance frames: spotlight snap on each beat, costume glitter close-ups, final pose under confetti rain; dramatic contrast, vertical. 4K cinematic texture, natural stage light.

### 412. 旗袍风情卡点

- 语言：zh｜画幅：9:16｜时长：12 秒｜日期：2026-11-27

参考图模板：老洋房楼梯、石库门弄堂、茶室、外滩夜色四景，旗袍人物同姿势卡点切换，旗袍纹样特写穿插，优雅复古调色，竖屏。4K 电影质感，自然光，胶片颗粒。

### 415. 宝宝成长卡点

- 语言：mixed｜画幅：9:16｜时长：12 秒｜日期：2026-11-27

Baby growth template using family reference photos: newborn wrap, first crawl, first steps, first birthday cake smash — one beat per milestone, soft natural light, Mandarin lullaby under, heartwarming pacing. 4K cinematic texture, ambient sound.

### 417. 毕业季卡点

- 语言：mixed｜画幅：9:16｜时长：13 秒｜日期：2026-11-27

Graduation template from reference campus photos: gown toss on beat 1, diploma raise on beat 2, dorm goodbye on beat 3, cap-throw finale in slow motion; Mandarin graduation song rhythm, bright nostalgic grade. 4K cinematic texture, natural light.

### 419. 城市地标延时卡点

- 语言：en｜画幅：16:9｜时长：15 秒｜日期：2026-11-27

City landmark timelapse template using reference skyline frames: dawn, noon, dusk, night of the same skyline cut on four beats, clouds racing, lights blooming at nightfall, epic orchestral hits. 4K cinematic texture, natural light.

## 自拍 / Vlog（28 条）

### 227. 晨间日常 vlog

- 语言：mixed｜画幅：9:16｜时长：30 秒｜日期：2026-11-27

Vertical morning routine vlog: alarm at 6:30, curtains open to city dawn, skincare close-ups, oat latte making, outfit check in the mirror, Mandarin soft narration throughout, natural light, real smartphone texture, unhurried pacing, 4K, soft natural light, low-saturation gentle contrast, subtle film grain, real ambient sound.

### 240. 城市漫步 vlog

- 语言：zh｜画幅：9:16｜时长：35 秒｜日期：2026-11-27

竖屏城市漫步 vlog：从老城骑楼出发，路过菜市场、旧书店、江边步道，主播边走边聊城市变化，中文旁白，环境声真实，午后光线，手持轻微晃动，4K 手机实拍质感，低饱和柔和对比。

### 253. 探店 vlog：巷子里的面馆

- 语言：mixed｜画幅：9:16｜时长：28 秒｜日期：2026-11-27

Vertical food vlog: finding a hidden noodle shop in an old alley, chef hand-pulling noodles in close-up, first bite reaction, Mandarin commentary with shop ambience, steam on lens, honest portions and prices shown on the menu board, 4K smartphone texture, natural light, low-saturation gentle contrast, subtle film grain.

### 265. 旅行日记：大理三天

- 语言：zh｜画幅：16:9｜时长：45 秒｜日期：2026-11-27

横屏旅行 vlog：大理三天两夜，洱海骑行、喜洲古镇、苍山索道，主播中文日记式旁白，航拍与手持交替，记录真实花费与踩坑提醒，节奏舒缓，4K 画质，自然光，低饱和柔和对比，适当胶片颗粒。

### 277. 健身打卡 vlog

- 语言：en｜画幅：9:16｜时长：25 秒｜日期：2026-11-27

Vertical gym vlog: 5am alarm, empty gym, deadlift sets filmed from a tripod, protein shake making, honest talk about a plateau week, raw lighting, no filters, motivational but real, 4K smartphone texture, natural gym light, low-saturation gentle contrast.

### 289. 自习室学习 vlog

- 语言：zh｜画幅：9:16｜时长：32 秒｜日期：2026-11-27

竖屏学习 vlog，手机实拍质感：图书馆自习一整天，番茄钟节奏剪辑，笔记特写，午休趴桌，傍晚复盘，中文轻声旁白，只有翻书与写字声，治愈系节奏，自然光。

### 299. 一人食做饭 vlog

- 语言：mixed｜画幅：9:16｜时长：26 秒｜日期：2026-11-27

Vertical solo-cooking vlog in 4K, natural phone-camera quality: one-person tomato egg noodles and a cucumber salad, chopping sounds, small kitchen evening light, Mandarin narration about living alone in the city, cozy and unpretentious, warm natural light, restrained color, real ambient sound.

### 309. 房间改造 vlog

- 语言：zh｜画幅：16:9｜时长：40 秒｜日期：2026-11-27

横屏房间改造 vlog，4K 真实记录质感：出租屋小卧室三天改造全程，量尺寸、刷漆、组装书架、布置灯串，前后对比镜头，中文旁白记录预算明细，自然光，真实生活气息。

### 319. 一周穿搭 vlog

- 语言：en｜画幅：9:16｜时长：22 秒｜日期：2026-11-27

Vertical weekly outfits vlog in 4K, natural phone-camera quality: seven looks filmed in the same hallway mirror spot, quick spin transitions, honest comments on comfort and price, natural daylight changing across the week, restrained color, crisp real detail.

### 329. 夜跑 vlog

- 语言：zh｜画幅：9:16｜时长：20 秒｜日期：2026-11-27

竖屏夜跑 vlog，4K 手机实拍质感：沿江夜跑五公里，路灯与桥影，跑步呼吸声真实，途中买水的小插曲，中文碎碎念旁白，城市夜色明亮，真实环境声。

### 338. 周末市集 vlog

- 语言：mixed｜画幅：9:16｜时长：27 秒｜日期：2026-11-27

Vertical weekend market vlog: handmade stalls, vinyl records corner, street coffee cart, the vlogger buys a ceramic cup and chats with the maker in Mandarin, sunny crowds, cheerful pacing. Shot on phone, handheld feel, warm daylight, true-to-life color.

### 347. 咖啡日常 vlog

- 语言：en｜画幅：9:16｜时长：18 秒｜日期：2026-11-27

Vertical coffee vlog: home espresso routine, dialing in a new bean, latte art attempt that half-fails, honest taste notes, morning kitchen light, calm ASMR-leaning sound design. Shot on phone, handheld natural feel, soft morning light, true-to-life color.

### 355. 宠物日常 vlog

- 语言：zh｜画幅：9:16｜时长：21 秒｜日期：2026-11-27

竖屏宠物 vlog：一只橘猫的一天，晨起踩奶、窗台晒太阳、拆快递纸箱、晚饭罐头，猫视角低机位穿插，中文旁白配音内心戏，轻松好笑，手机实拍质感，自然光，色彩真实。

### 361. 校园生活 vlog

- 语言：mixed｜画幅：9:16｜时长：29 秒｜日期：2026-11-27

Vertical campus vlog: morning classes, canteen lunch queue, club rehearsal, library at dusk, dorm roommates chatting in Mandarin, youthful handheld energy, real university ambience. Shot on phone, handheld natural feel, true-to-life color, natural light.

### 367. 通勤日记 vlog

- 语言：zh｜画幅：9:16｜时长：19 秒｜日期：2026-11-27

竖屏通勤 vlog：早高峰地铁全程，早餐在便利店解决，车厢里读完一章书，到公司楼下整理心情，中文旁白，打工人的真实节奏，手机实拍质感，自然光，色彩真实。

### 371. 海边假期 vlog

- 语言：en｜画幅：16:9｜时长：38 秒｜日期：2026-11-27

Horizontal beach holiday vlog: ferry ride, seafood market haggling, afternoon swim, sunset beach barbecue with friends, bonfire guitar, tropical light, joyful documentary style. Shot on phone, handheld documentary feel, natural tropical light, true-to-life color.

### 375. 山间徒步 vlog

- 语言：zh｜画幅：16:9｜时长：42 秒｜日期：2026-11-27

横屏徒步 vlog：两天一夜山间穿越，登山杖与背包特写，云海日出，山顶自热米饭，中文旁白记录路线与体力分配，风景壮阔，手机实拍质感，自然光，风声与环境声自然。

### 379. 冬日温泉 vlog

- 语言：mixed｜画幅：9:16｜时长：24 秒｜日期：2026-11-27

Vertical winter onsen vlog: snowy path to an outdoor bath, steam rising into cold air, kaiseki dinner close-ups, Mandarin soft narration, quiet healing mood, no people in bath shots, scenery only. Shot on phone, handheld natural feel, soft natural light, muted calm grade.

### 383. 樱花季出游 vlog

- 语言：zh｜画幅：9:16｜时长：26 秒｜日期：2026-11-27

竖屏樱花季 vlog：公园樱花大道野餐，樱花树下拍照小技巧，樱花限定甜品开箱，中文旁白，粉白花瓣飘落，春日明亮色调，手机实拍质感，自然光，色彩真实柔和。

### 387. 夜市觅食 vlog

- 语言：mixed｜画幅：9:16｜时长：23 秒｜日期：2026-11-27

Vertical night market food vlog: five stalls in one street, oyster omelette, papaya milk, grilled corn; the vlogger rates each in Mandarin with honest reactions, neon and steam everywhere. Shot on phone, handheld natural feel, neon with restrained grade, real market ambience.

### 391. 书店一下午 vlog

- 语言：en｜画幅：9:16｜时长：17 秒｜日期：2026-11-27

Vertical bookstore afternoon vlog: browsing staff-pick shelves, reading corner with pour-over coffee, buying two novels, quiet page-turning sounds, warm wood interior light. Shot on phone, handheld feel, warm wood light, true-to-life color.

### 395. 烘焙新手 vlog

- 语言：zh｜画幅：9:16｜时长：25 秒｜日期：2026-11-27

竖屏烘焙新手 vlog：第一次做巴斯克蛋糕，称量翻车、搅拌补救、烤箱前的等待，出炉切面特写，中文旁白自嘲又治愈，厨房暖光。4K 电影实拍质感，自然光，环境声。

### 398. 阳台花园 vlog

- 语言：en｜画幅：9:16｜时长：16 秒｜日期：2026-11-27

Vertical balcony garden vlog: repotting herbs, a tomato plant's first fruit, watering at golden hour, small harvest for dinner, gentle narration, green and calm. 4K live-action, natural golden-hour light, ambient sound.

### 401. 雨天宅家 vlog

- 语言：zh｜画幅：9:16｜时长：22 秒｜日期：2026-11-27

竖屏雨天宅家 vlog：窗外大雨，屋里煲汤、拼图、看老电影，猫蜷在沙发角，中文轻声旁白，雨声贯穿全片，慢节奏治愈。4K 电影实拍质感，自然光，胶片颗粒。

### 404. 生日记录 vlog

- 语言：mixed｜画幅：9:16｜时长：20 秒｜日期：2026-11-27

Vertical birthday vlog: friends secretly decorating the living room, cake reveal, wishes in Mandarin and English, photo booth silliness, warm string lights, genuine laughter. 4K live-action, natural warm light, ambient sound.

### 407. 跨年夜 vlog

- 语言：mixed｜画幅：9:16｜时长：30 秒｜日期：2026-11-27

Vertical New Year's Eve vlog: hotpot with friends, rooftop countdown, fireworks over the river, everyone shouting resolutions in Mandarin, confetti and cold air, euphoric ending. 4K live-action, natural light, ambient sound.

### 410. 开学第一天 vlog

- 语言：zh｜画幅：9:16｜时长：21 秒｜日期：2026-11-27

竖屏开学 vlog：新生报到全程，领军训服、逛校园、食堂第一餐、宿舍初见室友，中文旁白，阳光明亮，青春纪实感。4K 电影实拍质感，自然光。

### 413. 老家过年 vlog

- 语言：zh｜画幅：16:9｜时长：36 秒｜日期：2026-11-27

横屏返乡过年 vlog：贴春联、赶大集、年夜饭十六道菜、守岁放烟花，中文家常对话满屏，年味浓郁，纪实手持风格。4K 电影实拍质感，自然光。

## 舞蹈（14 条）

### 228. 街舞齐舞燃炸现场

- 语言：en｜画幅：16:9｜时长：20 秒｜日期：2026-11-27

High-energy street dance crew performance: six dancers in matching oversized outfits, synchronized hip-hop choreography on a graffiti stage, sharp isolations and a floor-freeze finale, strobing lights, crowd cheers, dynamic low-angle shots, 4K, ARRI ALEXA 35 cinematic texture, restrained color, fine film grain, crisp stage sound.

### 241. 芭蕾独舞《天鹅》

- 语言：en｜画幅：16:9｜时长：25 秒｜日期：2026-11-27

Ballet solo performance: a ballerina in a white tutu performs the Swan variation on a dark stage, single spotlight, feather-light pointe work, orchestra strings, elegant slow-motion on the final arabesque, 4K, ARRI ALEXA 35 cinematic texture, low-saturation soft contrast, fine film grain.

### 254. 傣族孔雀舞

- 语言：zh｜画幅：9:16｜时长：22 秒｜日期：2026-11-27

竖屏民族舞：傣族孔雀舞，舞者指尖与手臂模仿孔雀开屏，孔雀羽毛长裙旋转，竹楼与芭蕉背景，葫芦丝伴奏，画面明亮柔美，4K 画质，自然光，色彩克制。

### 266. 爵士 solo 椅子舞

- 语言：en｜画幅：9:16｜时长：18 秒｜日期：2026-11-27

Jazz solo with a chair prop: confident sharp movements, hair flips and floor work around the chair, moody club lighting with a single warm spotlight, vertical framing, sultry but tasteful, 4K, ARRI ALEXA 35 cinematic texture, low-saturation soft contrast, fine film grain.

### 278. 拉丁双人舞

- 语言：en｜画幅：16:9｜时长：20 秒｜日期：2026-11-27

Latin ballroom duo: cha-cha in sparkling costumes, fast footwork and dramatic dips, competition floor with judges in the background blur, glittering light, passionate energy, 4K, ARRI ALEXA 35 cinematic texture, low-saturation soft contrast, fine film grain.

### 290. 现代舞双人《引力》

- 语言：en｜画幅：16:9｜时长：28 秒｜日期：2026-11-27

Contemporary dance duet about gravity in 4K, ARRI ALEXA 35 cinematic quality: lifts, counterbalances and floor rolls in a bare concrete space, one shaft of window light, breath audible, minimalist piano, emotionally restrained, soft natural light.

### 300. 宅舞翻跳

- 语言：mixed｜画幅：9:16｜时长：15 秒｜日期：2026-11-27

Vertical anime-song dance cover in a bedroom studio setup, in 4K crisp live-action quality: maid-style outfit, precise cute choreography synced to the track, ring light glow, quick zoom cuts on the chorus, cheerful energy, Mandarin intro line, clean color, sharp detail.

### 310. K-pop 女团翻跳

- 语言：en｜画幅：9:16｜时长：19 秒｜日期：2026-11-27

K-pop girl group dance cover in 4K, crisp live-action cinematic quality: five dancers in coordinated stage outfits, razor-sharp formations in a dance studio mirror room, chorus point choreography in close-up, LED strip lighting, clean color, sharp detail.

### 320. Breaking 地板动作

- 语言：en｜画幅：16:9｜时长：16 秒｜日期：2026-11-27

Breakdance showcase in 4K, cinematic quality: a b-boy's power moves — windmill, headspin, freeze stack — in a cypher circle, sneakers squeaking on the floor, old-school hip-hop beat, raw underground vibe, natural light, restrained color, sharp detail.

### 330. 国风扇子舞

- 语言：zh｜画幅：9:16｜时长：21 秒｜日期：2026-11-27

竖屏国风舞蹈，4K 真人电影实拍质感：红衣舞者持折扇，水袖与扇面开合如花，古亭与荷塘背景，古筝伴奏，动作行云流水，画面唯美写意，自然光。

### 339. 华尔兹大旋转

- 语言：en｜画幅：16:9｜时长：24 秒｜日期：2026-11-27

Ballroom waltz in a grand hall: a couple in evening dress glides through continuous turns, chandelier light, orchestra swell, the dress hem sweeping the marble floor, timeless elegance. 4K cinematic live-action, soft muted grade, warm natural light, subtle film grain.

### 348. 弗拉明戈独舞

- 语言：en｜画幅：9:16｜时长：20 秒｜日期：2026-11-27

Flamenco solo: a dancer in a red ruffled dress stamps intricate rhythms on a wooden floor, castanet clicks, guitar and handclaps, dramatic side light, fierce expression. 4K ARRI ALEXA 35 look, soft muted grade, subtle film grain.

### 356. 肚皮舞律动

- 语言：en｜画幅：9:16｜时长：17 秒｜日期：2026-11-27

Belly dance performance: coin-belt shimmies and fluid hip circles, jewel-toned costume catching warm stage light, Arabic percussion, joyful confident presence, tasteful framing. 4K cinematic live-action, soft muted grade, warm stage light, subtle film grain.

### 362. 少儿舞蹈考级展示

- 语言：zh｜画幅：9:16｜时长：18 秒｜日期：2026-11-27

竖屏少儿舞蹈展示：一群小朋友穿统一练功服跳考级组合，动作认真可爱，老师在旁打拍子，教室阳光明亮，中文儿歌伴奏，家长掌声收尾，手机实拍质感，现场声自然。

## 奇幻 / 动画 CG（18 条）

### 229. 魔法学院开学日

- 语言：en｜画幅：16:9｜时长：25 秒｜日期：2026-11-27

Fantasy CG: first day at a floating magic academy, students in robes ride broom lifts between tower classrooms, spell books flutter like birds, golden clouds below the school, wonder-filled orchestral score, high-detail CGI, cinematic 3D quality, 4K render, volumetric light, restrained color grade.

### 242. 龙骑士巡空

- 语言：en｜画幅：16:9｜时长：20 秒｜日期：2026-11-27

CGI dragon rider patrol: an armored knight on a emerald dragon banks through canyon clouds, wing membranes translucent in sunlight, distant castle below, epic scale, volumetric light, high-detail CGI, cinematic 3D quality, 4K render, restrained color grade.

### 255. 精灵森林秘境

- 语言：en｜画幅：16:9｜时长：22 秒｜日期：2026-11-27

Fantasy CG: an elf archer walks through a bioluminescent forest, giant ferns and glowing spores, a spirit deer watches from the mist, ethereal choir tones, lush detail, high-detail CGI, cinematic 3D quality, 4K render, volumetric mist light.

### 267. 赛博城市追逐

- 语言：en｜画幅：16:9｜时长：18 秒｜日期：2026-11-27

Cyberpunk CG chase: a courier on a light-cycle weaves through rain-slick neon megacity streets, hologram ads reflecting on wet asphalt, drones in pursuit, synthwave pulse, cinematic CG, high-detail CGI, cinematic 3D quality, 4K render, volumetric neon light.

### 279. 机甲决战废墟

- 语言：en｜画幅：16:9｜时长：24 秒｜日期：2026-11-27

Mecha battle CG: two giant robots clash in a ruined city, sparks and concrete dust, one mech's eye flickers back to life at the climax, heavy mechanical sound design, blockbuster CG quality, high-detail CGI, cinematic 3D quality, 4K render.

### 291. 魔法药水店

- 语言：en｜画幅：9:16｜时长：16 秒｜日期：2026-11-27

Cozy fantasy CG in high-detail CGI, cinematic 3D quality: inside a witch's potion shop, bottles bubble in rainbow colors, a cat knocks one over and it turns into butterflies, warm lantern light, whimsical vertical video, rich texture, soft glow.

### 301. 星际漫游

- 语言：en｜画幅：16:9｜时长：26 秒｜日期：2026-11-27

Sci-fi CG in high-detail photoreal CGI, cinematic 3D quality: a lone astronaut drifts toward a derelict space station orbiting a ringed planet, stars and nebula reflections on the visor, radio silence, awe and loneliness, photoreal CG, rich detail, restrained color.

### 311. 海底王国庆典

- 语言：en｜画幅：16:9｜时长：21 秒｜日期：2026-11-27

Underwater fantasy CG in high-detail CGI, cinematic 3D quality: a merfolk kingdom celebrates in a coral palace, bioluminescent jellyfish lanterns, a whale passes overhead silhouetted against the surface light, magical and serene, rich texture, soft glow, gentle ambient sound.

### 321. 天空之城降临

- 语言：en｜画幅：16:9｜时长：23 秒｜日期：2026-11-27

Fantasy CG in high-detail CGI, cinematic 3D quality: a floating island city descends through clouds toward a medieval harbor, waterfalls pouring off its edges into the sea, bells ringing, villagers looking up in awe, epic matte-painting scale, rich texture, restrained color, atmospheric light.

### 331. 巫师对决

- 语言：en｜画幅：16:9｜时长：19 秒｜日期：2026-11-27

Wizard duel CG in high-detail CGI, cinematic 3D quality: two sorcerers trade fire and ice spells across a shattered bridge, cloaks whipping, runes igniting in the air, the bridge crumbling between them, dramatic storm light, rich texture, restrained color, epic scale.

### 340. 凤凰涅槃

- 语言：zh｜画幅：16:9｜时长：17 秒｜日期：2026-11-27

国风 CG：凤凰于梧桐之上浴火重生，火焰羽毛化作金色粒子升空，山川在下方苏醒，编钟与笛声，东方奇幻质感，横屏大场面，电影级高细节 CG，光影细腻，色彩克制。

### 349. 时空穿越列车

- 语言：en｜画幅：16:9｜时长：20 秒｜日期：2026-11-27

Sci-fi fantasy CG: a steam train bursts through a tunnel of light, its cars passing through different eras — dinosaurs, ancient Rome, a neon future — passengers' faces lit by shifting centuries, seamless transitions. High-detail cinematic CGI, restrained color, detailed light and texture, immersive ambient sound.

### 357. 巨龙苏醒

- 语言：en｜画幅：16:9｜时长：15 秒｜日期：2026-11-27

CG close-up: a mountain-sized dragon's eye opens after a thousand years, scales like black rock cracking with lava light, a tiny knight frozen below, ground trembling, restrained epic tension. High-detail cinematic CGI, muted color, detailed rock-and-lava textures, deep ambient rumble.

### 363. 仙侠御剑飞行

- 语言：zh｜画幅：9:16｜时长：18 秒｜日期：2026-11-27

竖屏仙侠 CG：白衣剑修御剑穿云，衣袂翻飞，下方是云海与青山宗门，剑光划破晨雾，笛声悠扬，东方美学拉满，电影级高细节 CG，光影细腻，色彩克制。

### 430. 热血动漫战斗（Anime Action Battle）

- 语言：en｜画幅：16:9｜时长：无时长｜日期：2026-11-27

Create an intense high-budget Japanese theatrical anime battle sequence featuring two powerful warriors fighting in an enormous destroyed futuristic city. Use highly detailed character designs, expressive facial emotions, consistent clothing and weapons, anatomically correct body proportions, and exceptionally fluid action animation.

The fighters perform a carefully choreographed sequence of attacks, dodges, jumps, sword clashes, and powerful finishing moves. Every movement must have clear directional continuity, precise body mechanics, and readable action choreography.

Use dynamic tracking shots, dramatic low-angle shots, fast camera movements, impact close-ups, brief cinematic slow motion, and carefully timed wide shots. Sparks scatter during weapon collisions, dust rises from damaged concrete, and environmental debris reacts naturally to the force of impacts.

Create spectacular but visually coherent energy effects, detailed environmental destruction, dramatic cinematic lighting, sophisticated anime color grading, and smooth animation.

Premium theatrical anime production quality, high-detail theatrical anime with rich hand-crafted detail, cinematic color grading, extremely detailed 4K UHD output, smooth 24fps animation.

Negative prompt: inconsistent character identity, broken anatomy, deformed hands, random weapon changes, excessive visual effects, unreadable action, flickering, jittering, duplicated limbs, unnatural movements, inconsistent backgrounds, low-quality animation, watermark, unwanted text.

### 431. 电影级3D动画（Realistic 3D Animation）

- 语言：en｜画幅：16:9｜时长：无时长｜日期：2026-11-27

Create a premium cinematic 3D animated sequence with extremely high visual fidelity and photorealistic rendering. Feature realistic human anatomy, naturally proportioned facial features, detailed skin pores, individual hair strands, lifelike eyes, sophisticated facial expressions, and physically accurate body movements.

Use physically based rendering, advanced global illumination, ray-traced reflections, realistic subsurface scattering, high-resolution texture maps, natural ambient occlusion, realistic shadows, and cinematic depth of field. All materials must have believable physical properties, including skin, hair, fabric, glass, wood, metal, stone, and water. Clothing must respond naturally to gravity and character movement. Maintain consistent character proportions and environmental details throughout the sequence.

Use smooth professional dolly movements, controlled tracking shots, realistic camera inertia, cinematic close-ups, and dramatic wide shots.

High-end animated feature film production quality, next-generation rendering, high-detail CGI with cinematic 3D texture, photorealistic 3D graphics, exceptional texture fidelity, 4K UHD, 24fps.

Negative prompt: low-poly geometry, plastic materials, artificial skin, distorted anatomy, unrealistic physics, unstable textures, inconsistent character models, flickering, jittering, poor lighting, low resolution, cheap game graphics, watermark, unwanted text.

### 432. 日本动漫电影（Japanese Theatrical Anime）

- 语言：en｜画幅：16:9｜时长：无时长｜日期：2026-11-27

Create a breathtaking Japanese theatrical anime film sequence with exceptionally detailed hand-crafted animation and cinematic visual storytelling. Feature beautifully designed anime characters with consistent facial proportions, expressive eyes, detailed hairstyles, carefully illustrated clothing, smooth character animation, and emotionally engaging expressions.

Use exquisite Japanese anime background painting, detailed architectural environments, beautiful atmospheric clouds, sophisticated lighting design, cinematic composition, rich environmental textures, realistic atmospheric perspective, and carefully controlled color palettes.

Character movements must be fluid and consistent, including natural hair movement, clothing animation, realistic body mechanics, expressive gestures, and accurate action continuity.

Use professional anime cinematography, including dramatic close-ups, wide establishing shots, smooth tracking movements, dynamic camera angles, and cinematic depth of field. Create the visual quality of a premium theatrical Japanese animated feature film.

Exceptional hand-drawn aesthetic, detailed backgrounds, smooth animation, beautiful lighting, cinematic atmosphere, high-detail theatrical anime color grading, 4K UHD output, 24fps.

Negative prompt: low-quality animation, inconsistent character design, distorted anatomy, deformed faces, extra limbs, inconsistent clothing, random character changes, flickering, frame instability, poor background details, low resolution, cheap 3D appearance, unwanted text, watermark.

### 436. AAA游戏CG（Epic Game Cinematic）

- 语言：en｜画幅：16:9｜时长：无时长｜日期：2026-11-27

Create an extraordinary AAA video game cinematic with next-generation photorealistic graphics and the visual quality of a high-budget fantasy film. Feature a breathtaking massive fantasy environment with enormous mountains, ancient castles, detailed forests, waterfalls, realistic skies, and atmospheric clouds.

Include highly detailed characters, realistic armor materials, intricate clothing textures, physically accurate environmental interactions, and believable movement.

Use advanced physically based rendering, ray tracing, global illumination, volumetric lighting, realistic water simulation, atmospheric scattering, detailed particle effects, and cinematic depth of field.

The camera begins with an epic wide establishing shot, then smoothly tracks through the environment, revealing the scale and complexity of the world. Every environmental element must behave according to realistic physics.

Epic cinematic atmosphere, monumental environmental scale, premium AAA production quality, high-detail CGI with cinematic 3D texture, ultra-detailed 4K UHD, 24fps.

Negative prompt: cartoon graphics, low-poly assets, unrealistic physics, distorted anatomy, unstable textures, excessive bloom, flickering, inconsistent lighting, poor environmental details, low resolution, watermark, unwanted text.

## 时尚人像（12 条）

### 230. 高级感棚拍人像

- 语言：en｜画幅：9:16｜时长：12 秒｜日期：2026-11-27

High-fashion studio portrait video: model in a sculptural black gown against a warm grey backdrop, slow turn toward camera, dramatic Rembrandt lighting, fabric movement in a gentle wind machine, editorial magazine mood, 4K, ARRI ALEXA 35 cinematic texture, low-saturation soft contrast, fine film grain.

### 243. 街头时尚快剪

- 语言：en｜画幅：9:16｜时长：10 秒｜日期：2026-11-27

Street style video: model strides through a downtown crosswalk in an oversized trench coat, paparazzi-style flash cuts, confident eye contact with the lens, urban energy, crisp daylight, 4K cinematic live-action texture, low-saturation soft contrast, fine film grain.

### 256. 复古港风人像

- 语言：zh｜画幅：4:3｜时长：14 秒｜日期：2026-11-27

复古港风人像视频：红唇卷发女子在老茶餐厅窗边，霓虹招牌透过玻璃映在脸上，胶片颗粒，4:3 画幅，慵懒回眸，九十年代电影氛围，4K，低饱和柔和对比，自然光。

### 268. 法式优雅人像

- 语言：en｜画幅：9:16｜时长：13 秒｜日期：2026-11-27

French elegance portrait: model in a silk slip dress and beret at a Parisian café terrace, croissant and coffee on the marble table, soft morning light, effortless chic, gentle camera drift, 4K, ARRI ALEXA 35 cinematic texture, low-saturation soft contrast, fine film grain.

### 280. 日系清新人像

- 语言：zh｜画幅：9:16｜时长：11 秒｜日期：2026-11-27

日系清新人像，4K 电影质感：白裙少女在夏日海边车站，阳光过曝感，微风吹动裙摆与发丝，胶片色调、细腻颗粒，竖屏，清透治愈。

### 292. 韩系妆容特写

- 语言：en｜画幅：1:1｜时长：10 秒｜日期：2026-11-27

K-beauty close-up video in 4K, cinematic live-action quality: model's dewy makeup in extreme close-up, a brush sweeps blush, glossy lips catching ring light, flawless skin texture preserved in fine detail, square format for social feed.

### 302. 黑白大片人像

- 语言：en｜画幅：9:16｜时长：12 秒｜日期：2026-11-27

Black and white editorial portrait in 4K, ARRI ALEXA 35 cinematic quality: model in a tailored suit under harsh window blinds light, shadow stripes across the face, slow push-in, timeless monochrome contrast, fine film grain.

### 312. 霓虹人像夜拍

- 语言：en｜画幅：9:16｜时长：11 秒｜日期：2026-11-27

Neon portrait at night in 4K, ARRI ALEXA 35 cinematic quality: model under pink and blue signage in a rainy alley, reflections on wet skin and leather jacket, cinematic cyberpunk mood, shallow depth of field, fine film grain.

### 322. 海边度假风人像

- 语言：en｜画幅：9:16｜时长：13 秒｜日期：2026-11-27

Resort portrait video in 4K, ARRI ALEXA 35 cinematic quality: model in a flowing white dress on a cliffside terrace, sea wind lifting the hem, golden hour glow, relaxed luxury travel mood, soft natural light.

### 332. 职场精英人像

- 语言：en｜画幅：9:16｜时长：10 秒｜日期：2026-11-27

Power portrait video in 4K, ARRI ALEXA 35 cinematic quality: a businesswoman in a sharp suit walks through a glass office lobby, confident stride, colleagues blurred in motion around her, clean corporate light, fine detail.

### 341. 旗袍现代演绎

- 语言：zh｜画幅：9:16｜时长：14 秒｜日期：2026-11-27

竖屏时尚短片：现代剪裁旗袍女子穿过老洋房旋转楼梯，高跟鞋声清脆，旗袍盘扣与刺绣特写，东西方美学交融，优雅克制。4K 真人电影实拍质感，低饱和柔和对比，自然光。

### 350. 牛仔西部风人像

- 语言：en｜画幅：16:9｜时长：12 秒｜日期：2026-11-27

Western fashion video: model in denim and a cowboy hat leans on a vintage pickup at desert golden hour, dust in the light, Americana editorial style, horizontal frame. 4K live-action, ARRI ALEXA 35 look, soft muted grade, natural golden-hour light.

## 一句话 / 对话式（12 条）

### 231. 一句话表白

- 语言：zh｜画幅：9:16｜时长：8 秒｜日期：2026-11-27

一句话生成：雨夜便利店门口，男生把伞倾向女生，说：「我等你下班，等了三个春天了。」女生愣住后笑，雨声与霓虹，竖屏写实，4K 电影质感，低饱和柔和对比。

### 244. 一句话分手戏

- 语言：zh｜画幅：9:16｜时长：9 秒｜日期：2026-11-27

一句话生成：女生把戒指轻轻放在桌上，只说：「我们把彼此还给人海吧。」转身离开，咖啡还冒着热气，克制而心碎，竖屏，4K 电影质感，自然光。

### 257. 一句话悬疑开场

- 语言：zh｜画幅：9:16｜时长：10 秒｜日期：2026-11-27

一句话生成：深夜电梯里，陌生人忽然对镜头说：「你身后那个人，我昨天也见过。」电梯灯闪烁，悬疑氛围拉满，竖屏写实，4K 电影质感，低饱和对比。

### 269. 一句话喜剧反转

- 语言：zh｜画幅：9:16｜时长：8 秒｜日期：2026-11-27

一句话生成：健身教练严肃地说：「今天练腿。」镜头下移，他自己坐在轮椅上——原来是陪练康复的玩笑，全员爆笑，竖屏生活喜剧，4K 写实画质，自然光。

### 281. 一句话带货

- 语言：zh｜画幅：9:16｜时长：10 秒｜日期：2026-11-27

一句话生成，4K 真人电影实拍质感：主播举起保温杯说：「开水倒进去，明天这个点，它还烫嘴。」现场倒计时实测，蒸汽特写，竖屏带货风，节奏干脆，环境声真实。

### 293. 一句话求婚

- 语言：zh｜画幅：9:16｜时长：12 秒｜日期：2026-11-27

一句话生成，4K 真人电影实拍质感：男生在摩天轮最高点单膝跪地，说：「城市这么大，我只想和你有个家。」女生捂嘴落泪，夜景灯火为幕，竖屏浪漫写实，环境声细腻。

### 303. 一句话重逢

- 语言：zh｜画幅：9:16｜时长：11 秒｜日期：2026-11-27

一句话生成，4K 真人电影实拍质感：十年后同学会上，她端着酒杯走来，说：「你欠我的那顿散伙饭，今天补上。」两人相视而笑，暖黄灯光，竖屏剧情感，环境声细腻。

### 313. 一句话穿越

- 语言：zh｜画幅：9:16｜时长：10 秒｜日期：2026-11-27

一句话生成，4K 真人电影实拍质感：外卖小哥推开门愣住，唐装掌柜抬头说：「客官，您的餐，晚到了一千三百年。」古今同框，喜剧错位感，真实细节，竖屏。

### 323. 一句话恐怖氛围

- 语言：zh｜画幅：9:16｜时长：9 秒｜日期：2026-11-27

一句话生成，4K 真人电影实拍质感：小女孩对着衣柜小声说：「妈妈，里面的姐姐说她冷。」镜头缓缓推近衣柜门缝，环境声骤停，竖屏恐怖氛围，不出现鬼脸，保留真实细节。

### 333. 一句话励志

- 语言：zh｜画幅：9:16｜时长：8 秒｜日期：2026-11-27

一句话生成，4K 真人电影实拍质感：外卖骑手在暴雨里扶起摔倒的老人，说：「慢一点没关系，别放弃就行。」雨幕与车灯，竖屏正能量写实，环境声细腻。

### 342. 一句话方言喜剧

- 语言：zh｜画幅：9:16｜时长：9 秒｜日期：2026-11-27

一句话生成：东北大哥对导航说：「你可拉倒吧，前面那是苞米地！」车内众人笑翻，东北话原声，竖屏搞笑日常，画面写实自然，手机实拍质感。

### 351. 一句话职场反转

- 语言：zh｜画幅：9:16｜时长：10 秒｜日期：2026-11-27

一句话生成：面试官合上简历说：「明天来上班，职位是——我的老板。」原来公司是候选人父亲刚收购的，全场愣住，竖屏反转短剧风，画面写实，电影感克制自然。

## 长视频 / 多段脚本（11 条）

### 232. 微电影《回信》多段脚本

- 语言：zh｜画幅：16:9｜时长：120 秒｜日期：2026-11-27

多段脚本（共 6 段）：段一，1998 年小镇邮局，少女投出一封信；段二，2024 年同一地址拆迁，工人发现铁盒；段三，孙女按地址寻找收信人；段四，养老院里老人读信落泪；段五，两位老人隔着时空在旧邮局重逢；段六，空镜与字幕。每段标注景别与旁白，横屏电影质感，中文对白，4K，ARRI ALEXA 35 电影质感，低饱和柔和对比，自然光，适当胶片颗粒。

### 245. 品牌故事长片脚本

- 语言：mixed｜画幅：16:9｜时长：90 秒｜日期：2026-11-27

Multi-segment brand film script (5 segments): a third-generation tea master's hands in macro; the mountain tea garden at dawn; a young apprentice's first failed roast; the master's quiet correction in Mandarin; final pour shared with customers. Cinematic product storytelling, warm grade, bilingual subtitles space left at bottom, 4K, ARRI ALEXA 35 cinematic texture, low-saturation soft contrast, fine film grain, natural light.

### 258. 乡村振兴纪录短片

- 语言：zh｜画幅：16:9｜时长：150 秒｜日期：2026-11-27

多段纪录脚本（共 8 段）：返乡青年回村、老屋修缮、电商直播首秀、果园采摘、村民大会、第一笔订单、村口新路通车、年夜饭团圆。每段含采访提纲与空镜清单，中文旁白，纪实风格，4K，ARRI ALEXA 35 电影质感，自然光，低饱和柔和对比，保留真实细节。

### 270. 产品发布长片

- 语言：en｜画幅：16:9｜时长：75 秒｜日期：2026-11-27

Long-form product launch film in four segments: problem vignettes in a dark kitchen; the new appliance revealed under a single beam; three cooking demos in escalating scale; a family dinner finale. Sleek studio lighting, macro detail shots, minimal narration, 4K, ARRI ALEXA 35 cinematic texture, low-saturation soft contrast, fine film grain.

### 282. 婚礼微电影脚本

- 语言：zh｜画幅：16:9｜时长：180 秒｜日期：2026-11-27

婚礼微电影多段脚本（共 7 段），4K 真人电影实拍质感、ARRI ALEXA 35 电影质感：相遇的书店、异地恋的车站、求婚的天台、婚礼前夜的对话、仪式高光、父母敬酒、尾声空镜。每段给出对白要点与音乐提示，中文，纪实与唯美结合，低饱和柔和对比。

### 294. 毕业季长片

- 语言：mixed｜画幅：16:9｜时长：100 秒｜日期：2026-11-27

Graduation long video in six segments, 4K live-action cinematic quality with an ARRI ALEXA 35 look: dorm wake-up montage, last lecture, thesis defense nerves, photo day on the lawn, the farewell dinner, trains leaving in different directions. Mandarin dialogue with English chapter titles, nostalgic grade, soft natural light, restrained color.

### 304. 城市宣传片脚本

- 语言：zh｜画幅：16:9｜时长：110 秒｜日期：2026-11-27

城市宣传片多段脚本（共 6 段），4K 真人电影实拍质感：江河日出、老街苏醒、科创园区、非遗工坊、夜市烟火、市民笑脸。每段含航拍与地面镜头分配，中文解说词大气而克制，自然光与环境声，横屏。

### 314. 非遗纪录片脚本

- 语言：zh｜画幅：16:9｜时长：160 秒｜日期：2026-11-27

非遗纪录片多段脚本（共 9 段），4K 真人电影实拍质感：皮影艺人的一天，从选皮、雕刻、敷彩到幕后演出，穿插艺人自述与徒弟学艺片段，中文旁白沉稳，镜头尊重手艺细节，自然光与环境声。

### 324. 悬疑短剧第一集

- 语言：zh｜画幅：9:16｜时长：140 秒｜日期：2026-11-27

竖屏悬疑短剧第一集多段脚本（共 10 段），4K 真人电影实拍质感：雨夜报案、失踪的合影、监控里的背影、证人的谎言、旧案卷宗、深夜来电、嫌疑人反转、结尾钩子。每段结尾留悬念，中文对白，节奏紧凑，低饱和柔和对比。

### 334. 美食纪录长片

- 语言：zh｜画幅：16:9｜时长：130 秒｜日期：2026-11-27

美食纪录长片多段脚本（共 7 段），4K 真人电影实拍质感：一碗牛肉面的诞生——选面、吊汤、拉面、配菜、老客故事、新店传承、凌晨收摊。中文旁白，烟火气与匠人感并重，自然光与环境声，横屏。

### 343. 公益短片《灯》

- 语言：zh｜画幅：16:9｜时长：95 秒｜日期：2026-11-27

公益短片多段脚本（共 5 段）：山村孩子夜路求学、支教老师到来、太阳能路灯安装、第一次夜自习、全村亮灯。每段情绪递进，中文旁白克制，结尾字幕留白。4K 电影实拍质感，低饱和克制色彩，自然光，环境声真实。

## 纪实 / 风光（14 条）

### 233. 川西高原风光

- 语言：en｜画幅：16:9｜时长：30 秒｜日期：2026-11-27

Documentary landscape: aerial glide over the western Sichuan plateau, yak herds crossing golden grassland, prayer flags on a pass at 4,800 meters, clouds pouring over ridges, natural sound only, majestic and quiet, 4K, ARRI ALEXA 35 cinematic texture, low-saturation soft contrast, fine film grain, natural light.

### 246. 喀纳斯秋色

- 语言：zh｜画幅：16:9｜时长：28 秒｜日期：2026-11-27

纪实风光横屏：喀纳斯的秋天，金黄白桦林环绕碧绿湖水，图瓦人村落炊烟，晨雾在湖面流动，航拍缓推，中文解说留白，只有自然声，4K，ARRI 电影质感，低饱和柔和对比，自然光。

### 259. 大理洱海

- 语言：en｜画幅：16:9｜时长：26 秒｜日期：2026-11-27

Documentary: Erhai Lake at dawn, fishermen casting nets from wooden boats, Cangshan mountains reflected in still water, lakeside villages waking, gentle aerial and shore-level shots, 4K, ARRI ALEXA 35 cinematic texture, low-saturation soft contrast, natural dawn light.

### 271. 西藏阿里暗夜

- 语言：zh｜画幅：16:9｜时长：32 秒｜日期：2026-11-27

纪实风光：阿里高原的星空，银河横贯土林之上，远处冈仁波齐雪峰泛着微光，延时摄影，寂静辽远，横屏，4K 电影质感，自然光。

### 283. 呼伦贝尔夏牧场

- 语言：en｜画幅：16:9｜时长：27 秒｜日期：2026-11-27

Documentary grassland in 4K, ARRI ALEXA 35 cinematic quality: Hulunbuir in summer, a river bending through endless green, horse herds at gallop, white yurts and drifting cumulus shadows, sweeping drone work, soft natural light.

### 295. 桂林漓江渔火

- 语言：zh｜画幅：16:9｜时长：25 秒｜日期：2026-11-27

纪实风光，4K 真人电影实拍质感：漓江黄昏，渔翁披蓑衣立于竹筏，鱼鹰静候，渔火点点亮起，喀斯特峰林倒映江面，中国水墨般的真实画面，自然光，横屏。

### 305. 张家界云海

- 语言：en｜画幅：16:9｜时长：29 秒｜日期：2026-11-27

Documentary in 4K, ARRI ALEXA 35 cinematic quality: sea of clouds in Zhangjiajie, quartzite pillars piercing the mist at sunrise, a cable car crossing the void, time-lapse cloud flow, epic natural scale, soft natural light.

### 315. 青海湖日出

- 语言：zh｜画幅：16:9｜时长：24 秒｜日期：2026-11-27

纪实风光，4K 真人电影实拍质感：青海湖日出，第一缕光落在湖面与油菜花田之间，水鸟惊起，藏族牧民的帐篷在远处，航拍与地面延时结合，自然光，横屏。

### 325. 漠河极光

- 语言：en｜画幅：16:9｜时长：31 秒｜日期：2026-11-27

Documentary night sky in 4K, ARRI ALEXA 35 cinematic quality: aurora ribbons dance over the frozen Heilongjiang river at Mohe, breath fogging in minus-thirty air, a lone cabin window glowing warm, real-time and time-lapse mix, restrained color.

### 434. 野生动物纪录片（Wildlife Documentary）

- 语言：en｜画幅：16:9｜时长：无时长｜日期：2026-11-27

Create an exceptionally realistic wildlife documentary sequence filmed in the African savanna during early morning golden hour. A magnificent adult male lion walks slowly through tall dry grass, displaying completely natural animal behavior and anatomically accurate movement.

Every detail must be highly realistic, including individual strands of fur, subtle muscle movement beneath the skin, natural breathing, blinking eyes, whiskers, accurate paw placement, and the movement of grass as the animal passes through it.

Use professional wildlife documentary cinematography, a long telephoto lens, natural sunlight, realistic environmental depth, subtle handheld camera movement, and carefully controlled focus tracking. The camera observes the animal from a respectful distance without interrupting its behavior.

Authentic natural color reproduction, restrained natural color, realistic shadows, detailed environmental textures, premium wildlife documentary production, ultra-photorealistic 4K UHD, 24fps.

Negative prompt: CGI appearance, exaggerated animal behavior, anatomical distortions, unnatural fur, unrealistic movement, flickering, duplicated animals, artificial lighting, low resolution, watermark, unwanted text.

### 439. 自然风景纪录片（Nature Cinematic）

- 语言：en｜画幅：16:9｜时长：无时长｜日期：2026-11-27

Create an ultra-photorealistic cinematic nature documentary showcasing a breathtaking untouched mountain landscape. Massive snow-covered mountains rise above a deep green valley, while a powerful waterfall flows down a rocky cliff into a crystal-clear river.

Soft morning sunlight breaks through moving clouds, illuminating the landscape with natural volumetric light. Mist rises slowly from the waterfall, distant clouds drift naturally across the mountains, and the river surface displays physically accurate reflections and water movement.

The camera begins with an expansive aerial establishing shot and gradually performs a smooth forward cinematic movement, revealing additional landscape details.

Use professional aerial cinematography, realistic atmospheric perspective, natural HDR lighting, exceptional texture detail, physically accurate water simulation, subtle cinematic color grading, and authentic environmental photography.

Premium nature documentary production quality, photorealistic 4K UHD, ARRI ALEXA 35 cinematic texture, low-saturation soft contrast, 24fps.

Negative prompt: fantasy landscapes, artificial CGI appearance, oversaturated colors, unrealistic environmental physics, distorted mountains, flickering, unstable textures, low resolution, watermark, unwanted text.

### 443. 张家界云海日出详细版（Zhangjiajie Sea of Clouds at Sunrise）

- 语言：en｜画幅：16:9｜时长：无时长｜日期：2026-11-27

Ultra-realistic cinematic nature documentary of Zhangjiajie's breathtaking sea of clouds at sunrise, China. Towering quartzite sandstone pillars rise dramatically through an endless ocean of drifting mist, their rugged rock surfaces covered with subtle moss, weathered textures and scattered vegetation. The first warm rays of golden sunlight slowly break through the distant mountain ridges, creating delicate volumetric light beams, natural atmospheric haze and beautiful layers of light and shadow.

A tiny cable car glides slowly across the immense valley, suspended above the clouds, emphasizing the extraordinary scale and depth of the landscape. Wisps of fog wrap around the towering pillars, flowing naturally through narrow valleys and cascading between rock formations. Subtle wind movement in nearby pine trees and vegetation adds life and authenticity to the scene.

Shot with an IMAX large-format cinema camera, 24mm anamorphic lens, cinematic wide establishing shot, realistic optical characteristics, natural depth of field, subtle lens breathing, delicate film grain, authentic atmospheric perspective. Slow cinematic aerial camera movement, gradually pushing forward through the mist, revealing the immense mountain landscape. Occasional time-lapse sequences of clouds flowing around the stone pillars, contrasted with smooth real-time camera movement.

Professional Hollywood cinematography, natural Kodak 5219 film color science, sophisticated cinematic color grading, warm golden highlights, cool teal-blue shadows, restrained saturation, rich but realistic contrast, subtle highlight roll-off, deep atmospheric blacks, nuanced earth tones. Physically accurate sunrise lighting, realistic cloud density, true-to-life textures, extraordinary environmental detail, natural imperfections, documentary authenticity.

Visually stunning yet believable, immersive, majestic, poetic and awe-inspiring, with natural ambient sound of wind and distant birds. A frame from a high-budget BBC Earth documentary blended with the visual grandeur of an IMAX feature film. Photorealistic, 8K cinematic detail, no artificial CGI appearance.

Negative prompt: cartoon, anime, illustration, video game graphics, artificial CGI, 3D render, plastic textures, oversaturated colors, excessive HDR, unnatural lighting, fake volumetric fog, exaggerated god rays, unrealistic cloud formations, floating rocks, distorted mountains, duplicated pillars, blurry details, excessive sharpening, oversaturated teal and orange, artificial color banding, low resolution, compression artifacts, unrealistic reflections, overprocessed image, fantasy landscape.

### 444. 日本花火大会 穿越机版（FPV）

- 语言：en｜画幅：16:9｜时长：10 秒｜日期：2026-11-27

10 seconds, 16:9 widescreen video, one continuous shot. A young Japanese woman in her early 20s, seen from behind, watching fireworks at a summer fireworks festival. Character: black hair in a low bun with floral kanzashi hair ornaments, white yukata with red floral pattern, large red obi bow at the back, holding a round uchiwa fan painted with red flowers in her right hand. Setting: riverside at night during a Japanese hanabi taikai, deep blue twilight sky, distant city lights across the river, fireworks reflecting on the water. Beats: 0-3s, close-up from behind on the woman, floral hair ornaments, yukata collar and the fan in her hand, pink and gold firework light flickering across her hair and shoulder; 3-6s, the camera pulls back over her shoulder and swoops forward toward the fireworks in a fast FPV drone flight, rising above the river; 6-10s, FPV close-up of the fireworks, the drone dives and banks through golden bursting sparks, trails rushing past the lens, ending on a huge pink firework blooming across the sky. Camera: FPV drone perspective throughout, shot in 4K with photorealistic live-action cinematic texture, ARRI ALEXA 35 look, low-saturation soft contrast and subtle film grain; dynamic forward flight, swoop, rise and bank, slight natural shake, no cut, no pan to a static shot. Audio: distant fireworks booms and crackles, wind rushing past during the drone flight, soft crowd murmurs, gentle river ambience, no dialogue, no music. Restrictions: she never turns to face the camera, no deformed hands or fan, no flickering, no watermark, no text overlay, keep the yukata pattern, obi bow and hair ornaments exactly consistent throughout. Reference image: use only as reference for the character, yukata, fan and riverside fireworks scene; the face is not visible.

### 445. 列车车窗 阿尔卑斯艾格峰

- 语言：zh｜画幅：16:9｜时长：10 秒｜日期：2026-11-27

10秒，16:9，4K，真人电影实拍质感，一镜到底。采用列车车厢内乘客座位的第一人称视角，摄影机位于靠右侧车窗的乘客座位，保持自然坐姿的眼睛高度。镜头透过列车右侧车窗观察外部景色，画面能够看到部分真实车窗边框和细微玻璃反光，具有真实的乘车沉浸感。0—3秒：隧道内部 列车正在穿过一条深山隧道，窗外是快速掠过的深色隧道岩壁，车厢内光线偏暗，远处隧道出口逐渐出现明亮的自然光。列车保持稳定高速行驶，镜头伴随轻微自然震动。3—5秒：驶出隧道 列车驶出隧道，外部自然光逐渐进入车厢，曝光平滑过渡。右侧车窗外的景色突然变得开阔，一座极其壮观的阿尔卑斯式高山出现在视野中，形成强烈的视觉反差。5—10秒：阿尔卑斯山脉展现 右侧车窗外出现一座具有瑞士艾格峰特征的巨大山峰，山体是标志性尖锐三角形轮廓，深灰色裸露岩壁纹理清晰，局部覆有积雪沟壑，两侧是层层交错的阿尔卑斯山脊，白色云雾环绕山腰，列车前行时形成自然视差与空间纵深。摄影风格为ARRI ALEXA 35电影质感，低饱和柔和对比，色彩克制，保留真实细节。搭配列车运行环境声，情绪从幽暗压迫转为面对巨峰的震撼与宁静。

## 转场 / 变装（5 条）

### 234. 一秒换装转场

- 语言：en｜画幅：9:16｜时长：8 秒｜日期：2026-11-27

One-second outfit change transition: model spins in a plain hoodie, a passing stranger's coat wipes the frame, she completes the spin in a red evening gown, same pose and lighting matched, seamless whip transition, vertical, 4K, cinematic live-action texture, low-saturation soft contrast, fine film grain.

### 247. 镜面转场变装

- 语言：zh｜画幅：9:16｜时长：9 秒｜日期：2026-11-27

竖屏转场：女生对镜擦拭雾气，镜面清晰瞬间妆造全变——素颜家居服变全妆晚礼服，镜头穿过镜面接舞会现场，一镜到底感，写实流畅，4K 电影质感，低饱和柔和对比。

### 260. 甩镜古今穿越

- 语言：mixed｜画幅：9:16｜时长：10 秒｜日期：2026-11-27

Whip-pan time-travel transition: a girl in modern streetwear whips the camera in a museum, landing in the same pose wearing Tang dynasty hanfu in ancient Chang'an, matching composition across the cut, Mandarin exclamation on landing, 4K, cinematic live-action texture, low-saturation soft contrast, fine film grain.

### 272. 季节轮换转场

- 语言：en｜画幅：9:16｜时长：11 秒｜日期：2026-11-27

Season wheel transition: same park bench shot four times — cherry blossoms, green summer, red maples, snow — the subject's outfit changes with each seamless rotation wipe, one continuous circular camera move, 4K, low-saturation soft contrast, fine film grain, natural seasonal light.

### 284. 跳跃变装卡点

- 语言：en｜画幅：9:16｜时长：8 秒｜日期：2026-11-27

Jump-cut outfit change in 4K, live-action cinematic quality: subject jumps in pajamas, lands in a suit, jumps again lands in sportswear, final jump lands in a wedding dress, identical landing pose, locked-off camera, playful rhythm, clean natural light, restrained color.

## 电影感 / 剧情（9 条）

### 235. 雨夜重逢

- 语言：zh｜画幅：16:9｜时长：45 秒｜日期：2026-11-27

电影感剧情：雨夜的老车站，离婚三年的两人在末班车厢门口重逢，他撑伞的手停在半空，她怀里抱着睡着的孩子，无台词，只有雨声与广播，克制表演，横屏宽银幕质感，4K，ARRI ALEXA 35 电影质感，低饱和柔和对比，适当胶片颗粒。

### 248. 无声告别

- 语言：en｜画幅：16:9｜时长：40 秒｜日期：2026-11-27

Cinematic drama: at a dawn airport, a soldier father kneels to tie his daughter's shoe one last time before deployment, no dialogue, only announcements and her small hand on his cap, restrained tears, anamorphic look, 4K, low-saturation soft contrast, fine film grain, natural dawn light.

### 261. 追凶片段：天台对峙

- 语言：zh｜画幅：16:9｜时长：50 秒｜日期：2026-11-27

电影感剧情：刑警在天台堵住嫌疑人，两人隔着晾衣绳对峙，风吹得衬衫猎猎作响，一句「你跑了七年」后沉默，城市在脚下，横屏，压迫感构图，4K，ARRI 电影质感，低饱和柔和对比。

### 273. 战地救援

- 语言：en｜画幅：16:9｜时长：55 秒｜日期：2026-11-27

War drama scene: a field medic drags a wounded soldier through smoke as distant artillery thuds, handheld chaos settling into one quiet moment of eye contact, desaturated grade, no glorification, human focus, 4K, ARRI ALEXA 35 cinematic texture, fine film grain, natural light.

### 285. 时空信件

- 语言：zh｜画幅：16:9｜时长：48 秒｜日期：2026-11-27

电影感剧情，4K 真人电影实拍质感：女孩在旧居地板下发现一封写给「十年后房客」的信，她提笔回信，镜头在两个时空的同一张书桌间叠化，中文信件旁白，温柔奇幻，低饱和柔和对比，横屏。

### 428. 真人写实电影类（Photorealistic Live Action）

- 语言：en｜画幅：16:9｜时长：无时长｜日期：2026-11-27

Create an ultra-realistic live-action cinematic video in native 4K UHD resolution, featuring a highly detailed human character with natural facial proportions, realistic skin pores, subtle facial imperfections, individual hair strands, lifelike eyes, and authentic micro-expressions. The character slowly turns their head toward the camera, maintaining natural eye movement and subtle breathing. Use professional Hollywood cinematography, an 85mm portrait lens, extremely shallow depth of field, soft cinematic key lighting, realistic skin subsurface scattering, and delicate rim lighting. The background should remain naturally blurred with realistic atmospheric depth. Capture every movement with physically accurate motion, natural body mechanics, and smooth camera operation. Premium film color grading, low-saturation soft contrast, restrained natural color, realistic highlights and shadows, fine film grain, exceptional texture fidelity, photorealistic details, 4K UHD, 24fps. Absolutely no artificial-looking skin, no plastic faces, no facial distortion, no flickering, no unnatural movement, no CGI appearance.

### 429. 真人短剧（Live Action Short Drama）

- 语言：en｜画幅：16:9｜时长：无时长｜日期：2026-11-27

Create a professional live-action short drama with the visual quality of a high-budget Hollywood television series. Feature realistic human actors with consistent facial identities, natural skin textures, detailed hairstyles, realistic clothing materials, and emotionally believable performances.

The scene should contain compelling dramatic storytelling, realistic character interactions, natural dialogue gestures, subtle facial expressions, emotional eye contact, and authentic body language. Build the story through cinematic shot-reverse-shot composition, expressive close-ups, medium shots, and carefully timed wide shots.

Use realistic indoor and outdoor environments, natural practical lighting, cinematic shadows, atmospheric depth, professional camera movement, shallow depth of field, and premium film color grading. Maintain consistent character appearance, clothing, hairstyle, environment, and lighting throughout the entire sequence.

Every movement must be physically realistic, with accurate hand gestures, natural walking, believable emotional reactions, and consistent spatial continuity.

Premium streaming television production quality, photorealistic live action, ARRI ALEXA 35 cinematic texture, low-saturation soft contrast, 4K UHD, 24fps.

Negative prompt: exaggerated acting, artificial facial expressions, plastic skin, distorted faces, inconsistent characters, unnatural lip movement, deformed hands, extra fingers, broken anatomy, flickering, jittering, duplicated objects, inconsistent lighting, random scene changes, low resolution, cartoon appearance, watermark, subtitles, unwanted text.

### 433. 太空探索（Space Exploration）

- 语言：en｜画幅：16:9｜时长：无时长｜日期：2026-11-27

Create a photorealistic large-scale science fiction film sequence featuring a lone astronaut exploring the surface of an unknown alien planet. The astronaut walks slowly across an enormous rocky landscape covered with detailed geological formations, fine dust, and unusual crystalline structures.

A gigantic planet dominates the distant sky, creating an overwhelming sense of scale. The astronaut's movements must follow realistic spacesuit mechanics, including subtle joint movement, fabric tension, accurate body weight distribution, and physically realistic reflections on the helmet visor.

Use large-format cinematic photography, realistic planetary lighting, detailed atmospheric scattering, physically accurate shadows, realistic dust simulation, dramatic wide establishing shots, smooth tracking movements, and sophisticated science fiction color grading.

Immersive visual storytelling, extraordinary environmental realism, premium Hollywood science fiction production, ARRI ALEXA 35 cinematic texture, low-saturation soft contrast, 4K UHD, 24fps.

Negative prompt: cartoon elements, unrealistic astronaut anatomy, inconsistent spacesuit design, artificial-looking landscapes, floating objects, unrealistic physics, flickering, jittering, low resolution, watermark, unwanted text.

### 435. 赛博朋克未来城市（Cyberpunk Sci-Fi）

- 语言：en｜画幅：16:9｜时长：无时长｜日期：2026-11-27

Create an ultra-photorealistic science fiction cinematic sequence set in a massive futuristic cyberpunk megacity at night. Thousands of illuminated skyscrapers extend into the distance, covered with intricate architectural structures, glowing neon signs, holographic advertisements, futuristic transportation systems, and detailed glass facades.

Heavy rainfall creates realistic reflections on glass surfaces and wet roads. Flying vehicles move naturally between buildings, while atmospheric fog and distant city lights create extraordinary environmental depth.

The camera begins high above the city and slowly descends between enormous skyscrapers, revealing the scale and complexity of the futuristic urban environment. Use cinematic aerial movements, professional anamorphic lenses, realistic reflections, physically accurate lighting, volumetric fog, atmospheric scattering, and sophisticated science fiction color grading.

Extremely detailed architecture, realistic materials, immersive scale, premium science fiction film production, photorealistic 4K UHD, ARRI ALEXA 35 cinematic texture, low-saturation soft contrast, 24fps.

Negative prompt: cheap video game appearance, distorted architecture, random text artifacts, flickering lights, duplicated vehicles, unrealistic reflections, unstable buildings, low resolution, excessive visual noise, watermark, unwanted subtitles.

## ASMR（3 条）

### 236. 雨声木屋 ASMR

- 语言：en｜画幅：16:9｜时长：60 秒｜日期：2026-11-27

ASMR ambience video: rain drumming on a wooden cabin roof, a kettle coming to a gentle boil, pages of a book turning slowly, no speech, binaural-style natural sound, warm lamp light, one continuous calming hour-loop feel compressed into a serene minute, 4K, low-saturation soft contrast, fine detail, crisp natural sound.

### 249. 深夜厨房切菜 ASMR

- 语言：zh｜画幅：9:16｜时长：45 秒｜日期：2026-11-27

竖屏 ASMR：深夜厨房，刀刃切过黄瓜的脆响、萝卜的闷响、葱花的细碎声依次特写，水流冲洗收尾，无人声，只有食材与刀的声音，治愈解压，4K 画质，环境声清晰。

### 442. 雨声木屋 ASMR（运镜+画质增强版）

- 语言：en｜画幅：16:9｜时长：60 秒｜日期：2026-11-27

ASMR ambience video in 4K with ARRI ALEXA 35 cinematic texture, low-saturation soft contrast and restrained natural color: rain drumming on a wooden cabin roof, a kettle coming to a gentle boil, pages of a book turning slowly, no speech, binaural-style natural sound, warm lamp light, one continuous calming hour-loop feel compressed into a serene minute.

Professional cinematic camera operation, smooth dolly-in, controlled dolly-out, precise tracking shots, realistic handheld camera movement, cinematic crane shots, natural camera inertia, professional focus pulling, controlled rack focus, carefully composed close-ups, medium shots and wide establishing shots, smooth camera transitions, consistent spatial continuity, realistic motion blur, cinematic anamorphic lens characteristics, sophisticated depth of field, professional film composition.

Ultra-high fidelity 4K UHD image quality, professional large-format cinema camera, premium cinematic production, exceptional micro-detail preservation, natural HDR, physically accurate global illumination, realistic light scattering, sophisticated color science, subtle film grain, detailed material textures, natural dynamic range, cinematic depth of field, professional film-grade color grading, realistic reflections, physically accurate shadows, natural motion blur, smooth 24fps cinematic motion, exceptional visual consistency, premium production quality.

## 通用模块（4 条）

### 437. 真人细节增强模块（Human Realism Enhancement）

- 语言：en｜画幅：16:9｜时长：无时长｜日期：2026-11-27

Authentic human anatomy, realistic facial proportions, natural skin pores, subtle skin imperfections, realistic subsurface scattering, individual hair strands, lifelike eyes, natural eye movement, subtle breathing, believable facial expressions, physically accurate clothing movement, realistic hand anatomy, anatomically correct fingers and joints, natural body mechanics, realistic muscle movement, consistent character identity, natural posture, authentic human behavior. Natural light, subtle film grain, preserved real detail.

### 438. 通用画质增强模块（Universal Quality Enhancement）

- 语言：en｜画幅：16:9｜时长：无时长｜日期：2026-11-27

Ultra-high fidelity 4K UHD image quality, professional large-format cinema camera, premium cinematic production, exceptional micro-detail preservation, natural HDR, physically accurate global illumination, realistic light scattering, sophisticated color science, low-saturation soft contrast, restrained natural color, subtle film grain, detailed material textures, natural dynamic range, cinematic depth of field, professional film-grade color grading, realistic reflections, physically accurate shadows, natural motion blur, smooth 24fps cinematic motion, exceptional visual consistency, premium production quality.

### 440. 专业电影运镜模块（Professional Cinematography）

- 语言：en｜画幅：16:9｜时长：无时长｜日期：2026-11-27

Professional cinematic camera operation, smooth dolly-in, controlled dolly-out, precise tracking shots, realistic handheld camera movement, cinematic crane shots, natural camera inertia, professional focus pulling, controlled rack focus, carefully composed close-ups, medium shots and wide establishing shots, smooth camera transitions, consistent spatial continuity, realistic motion blur, cinematic anamorphic lens characteristics, sophisticated depth of field, professional film composition. ARRI ALEXA 35 cinematic texture, low-saturation soft contrast, restrained natural color.

### 441. 通用负面提示词（Universal Negative Prompt）

- 语言：en｜画幅：16:9｜时长：无时长｜日期：2026-11-27

Low resolution, blurry image, poor image quality, excessive sharpening, artificial CGI appearance, plastic skin, waxy faces, distorted facial features, inconsistent character identity, deformed hands, extra fingers, missing fingers, malformed limbs, broken anatomy, unrealistic body proportions, duplicated people, floating objects, unrealistic physics, inconsistent shadows, flickering textures, temporal instability, frame-to-frame inconsistency, ghosting, jittering, unnatural movement, robotic animation, random scene changes, unwanted camera shake, excessive motion blur, compression artifacts, oversaturated colors, visual glitches, watermark, subtitles, unwanted text, unwanted logo, unnatural color grading, overprocessed image
