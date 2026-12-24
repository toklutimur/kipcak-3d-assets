<p align="center">
  <img src="gorseller/kapak.jpg" alt="Kipchak Survivors: dörtnala giderken geriye ok atan Kıpçak atlısı, arkasında yurtlar, balbal, dikili taş ve Bizans süvarileri" width="100%">
</p>

<p align="center">
  <b>Bozkır, 88 GLB dosyasına sığdı. At kokusu dahil değil.</b><br>
  <a href="#ne-var">Ne var?</a> · <a href="#kullanım">Kullanım</a> · <a href="#english">English</a>
</p>

Kipchak Survivors, üzerinde çalıştığım bir atlı okçu oyunu. Bu repoda oyunun 3D modelleri var: Kıpçak okçusu, atı, yurdu, dikili taşları ve peşindeki Bizanslılar. Hepsi low-poly, çoğu oyuna hazır.

<p align="center">
  <img src="gorseller/dortnal.gif" alt="Dörtnala giderken geriye nişan alan atlı okçu" width="560"><br>
  <i>Geriye dönüp ok atmak: Bozkırda buna taktik denir, trafikte denemeyin.</i>
</p>

## Ne var?

| | |
|---|---|
| <img src="gorseller/oyuncu.jpg" alt="Atlı okçu, yoldaşı, kam ve kurt" width="420"> | **[Oyuncu ve yoldaşları](oyuncu/glb)**<br>Atlı okçu (5.824 üçgen, 18 klip), atı (1.004 üçgen, 6 klip), yoldaş okçu, davullu kam, kurt, ok ve ufak tefek. |
| <img src="gorseller/bizans.jpg" alt="Bizans mızraklıları ve süvarileri" width="420"> | **[Bizans piyadesi](bizans)** ve **[süvarisi](bizans-atli)**<br>Üçer varyant. Piyadede 13, süvaride 24 klip; LOD'lar, dört at rengi, ayrı silah ve kalkanlar. |
| <img src="gorseller/yurt.jpg" alt="Türk yurtları ve kamp eşyaları" width="420"> | **[Yurtlar](yurt)**<br>Beş yurt, girilebilir bir iç mekân, açılıp kapanan kapı ve 11 kamp eşyası. Kazan var, yemek sizden. |
| <img src="gorseller/tas.jpg" alt="Balballar ve Orhun anıtları" width="420"> | **[Balballar](balbal)** ve **[Orhun anıtları](orhun)**<br>Altı taş heykel, sağlam ve aşınmış hâlleriyle. Kül Tigin, Bilge Kağan ve iki Tonyukuk taşı. |
| <img src="gorseller/yay.jpg" alt="Dört Türk kompozit yayı" width="420"> | **[Yaylar](yaylar)**<br>Dört kompozit yay, 720-792 üçgen. Kirişi gerçekten geriliyor: 6 klip. |
| <img src="gorseller/cevre.jpg" alt="Kağnı, saman yığını, çit ve ağaçlar" width="420"> | **[Çevre](cevre/glb)**<br>Kağnı, çit, ağaç, saman, küp, sedir. Bozkırda boş yer çok, doldurmak lazım. |

## Kullanım

- **GLB:** Blender, Godot, Three.js ve benzerleri için. Setlerin çoğunda **FBX** de var.
- **Blender:** Çoğu modelin kaynak dosyası [`blender/`](blender) klasöründe.
- **Dokular ayrı durabilir:** `glb/` ile yanındaki `dokular/` klasörünü birlikte taşıyın, yoksa atlı da at da bembeyaz kalır.
- **Aynı dosyada birkaç hâl olabilir:** Balbalların aşınmış hâli ve Bizanslıların LOD'ları ana modelle aynı GLB'de durur. Kullanmadığınızı gizleyin.
- **Yoldaş okçunun klibi yok:** `rider.glb` ile aynı iskeleti kullanır, kliplerini ondan ödünç alır.
- **Geriye atış:** Nişan klipleri yana bakar. Görsellerdeki geriye dönüş, gövde kemiklerini ayrıca çevirerek yapıldı; oyun da bunu kodla yapıyor.

## Nasıl yapıldı?

Modelleri Claude ile, Blender'da ürettim. Tarihî kaynaklara baktım ama bunlar oyun modeli, müze kopyası değil: renklerin ve ayrıntıların bir kısmı yorum.

## Telif hakkı

© 2026 Fırat Tekmanlı. Tüm hakları saklıdır. İnceleyebilirsiniz; kullanmak, değiştirmek veya paylaşmak için [önce izin isteyin](https://github.com/toklutimur/kipchak-3d-assets/issues). Ayrıntı: [COPYRIGHT.md](COPYRIGHT.md).

---

## English

**The steppe, packed into 88 GLB files. Horse smell not included.**

Kipchak Survivors is a horse-archer game I'm working on. This repo holds its 3D models: the Kipchak archer, the horse, the yurts, the standing stones and the Byzantines in pursuit. All low-poly, most of them game-ready.

| Set | What's inside |
|---|---|
| **[Player and companions](oyuncu/glb)** | Mounted archer (5,824 triangles, 18 clips), horse (1,004 triangles, 6 clips), companion archer, drumming shaman, wolf, arrows and small props |
| **[Byzantine infantry](bizans)** and **[cavalry](bizans-atli)** | Three variants each, 13 and 24 clips, LODs, four horse colours, separate weapons and shields |
| **[Yurts](yurt)** | Five yurts, a walk-in interior, an animated door and 11 camp props |
| **[Balbals](balbal)** and **[Orkhon monuments](orhun)** | Six stone statues, intact and weathered; the Kül Tigin, Bilge Kağan and two Tonyukuk stelae |
| **[Bows](yaylar)** | Four Turkic composite bows, 720-792 triangles, 6 clips each; the string really draws |
| **[Environment](cevre/glb)** | Ox cart, fences, trees, haystack, jar and more |

- **GLB** everywhere, **FBX** for most sets, Blender sources for most models in [`blender/`](blender).
- Keep each `glb/` folder next to its `dokular/` (textures) folder, or everything turns white.
- Weathered statues and Byzantine LODs share a GLB with the main model; hide what you don't need.
- The companion archer has no clips of its own; it shares the skeleton of `rider.glb` and borrows its clips.
- The aiming clips point sideways. For the backward shot in the pictures, the torso bones are turned separately; the game does the same in code.

Made with Claude in Blender. I checked historical sources, but these are game models, not museum replicas: some colours and details are interpretation.

© 2026 Fırat Tekmanlı. All rights reserved. Feel free to look around; to use, modify or share anything, [ask first](https://github.com/toklutimur/kipchak-3d-assets/issues). Details: [COPYRIGHT.md](COPYRIGHT.md).
