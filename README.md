# Çok Yakında — responsive açılış sayfası

## Dosyalar
- `index.html`: sayfanın içeriği
- `styles.css`: masaüstü ve mobil tasarım
- `script.js`: küçük arayüz yardımcıları
- `assets/hero-desktop.webp`: masaüstü görseli
- `assets/hero-mobile.webp`: telefonlar için dikey kırpım

## GitHub'a yükleme
1. Bu klasördeki dosyaları GitHub deponuzun kök dizinine yükleyin.
2. GitHub deposunda **Settings → Pages** bölümünü açın.
3. **Deploy from a branch** seçin; branch olarak `main`, klasör olarak `/ (root)` seçip kaydedin.
4. Birkaç dakika sonra GitHub Pages'in verdiği adres açılış sayfanız olur.

## Sunucu / backend bağlantısı
Bu sürüm statik bir tanıtım sayfasıdır; veritabanı, ödeme veya yönetim paneli içermez. İleride API bağlantısı eklemek için `script.js` dosyası kullanılabilir. Gizli API anahtarlarını asla bu ön yüz dosyalarına koymayın; sunucu tarafında saklayın.

## Marka metni
`index.html` içindeki başlık ve açıklamaları kendi marka adınızla güncelleyebilirsiniz. Görseller `assets/` klasöründedir.
