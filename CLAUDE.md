# Evodak Prompt Asistanı — Claude notları

Bu depo Evodak Prompt Asistanı panelinin hem uygulaması hem tek veri kaynağıdır. Kullanıcı Türkçe konuşur.

## Veri değişikliği istendiğinde
- Kayıtlar `data/*.json` içinde; biçim: `[` + her satırda bir JSON kayıt + `]`. Bu biçimi koru (satır bazlı diff için).
- **Kod & Command parçalıdır:** `data/kod.json` yok; kayıtlar alt kategori koduna göre `data/kod/K05.01.json` gibi dosyalardadır (`altKat` "K05.01 · …" → `K05.01.json`; kodu yoksa `K00.json`). Her parça `id` sırasındadır. Bütün kayıtları okumak için `data/kod/*.json` dosyalarının hepsini birleştir. Bir kaydın `altKat`'ı değişirse kaydı eski parçadan çıkarıp yeni parçaya taşı; boşalan parçayı sil. Parça listesi `index.json → parcalar.kod`'dadır, parça eklenince/silinince güncelle.
- **Boş alanlar yazılmaz:** değeri `""` veya `null` olan alanları dosyaya koyma (panel eksik alanı boş kabul eder). Okurken eksik alanı `""` say.
- ID kuralları: kod `PR-0001`, referans `RF-0001`, uzun `u0001` (+ `no`), platform `p001` (+ `no`), kayıtlı prompt `g…`.
- Kod & Command: `altKat` değeri `kodmeta.json → kategoriler[].etiket` listesinden olmalı; `anaKat`, `anaKatEn`, `turEn` alanları bundan türetilir. Silmek yerine `durum: "Arşiv"`.
- Platform adları `plat.json → ad` ile aynı yazılmalı; genel sohbet modelleri için `Genel (Tüm AI'lar)`.
- Her değişiklikte `data/log.json` sonuna bir giriş ekle: `{"id":"L…","at":ISO,"by":"Claude","col":"kod","docId":"PR-0777","action":"ekle|düzenle|sil","title":"…","changes":{alan:[eski,yeni]},"note":"Claude sohbetinden"}`.
- Günlük: `log.json` 3500 kaydı aşınca en eskiler `data/log-arsiv.json` sonuna taşınır ve son 3000 kalır (panel de aynısını yapar). Eski kayıtları silme; panel arşiv dosyasını yüklemez, kalıcı geçmiş orada tutulur.
- `index.json` içindeki sayıları güncelle (`kayitlar.kod` = tüm parçalardaki kayıt sayısı).

## Kod değişikliği
- Kaynak `src/`; `python3 tools/build.py` ile `index.html` ve `sw.js` üretilir. `node --check tools/app.js` ile sözdizimini kontrol et.
- Anahtar/token asla depoya yazılmaz (yalnızca tarayıcı localStorage).
