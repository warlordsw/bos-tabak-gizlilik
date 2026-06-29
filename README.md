# Boş Tabak — Gizlilik Politikası (ayrı site)

Bu klasör, **ana uygulamadan bağımsız** tek sayfalık gizlilik politikası sitesidir.
Ayrı bir Vercel projesi olarak yayınlanır ki test uygulaman (yememek.vercel.app) ile karışmasın.

## Nasıl yayınlanır (en kolay yol — Vercel web arayüzü)

1. https://vercel.com → giriş yap → **Add New → Project**
2. **"Deploy" / "Browse"** ile bu `bostabak-gizlilik` klasörünü seç
   (ya da bu klasörü ayrı bir GitHub reposuna koyup Vercel'e bağla).
3. Framework: **Other** (otomatik algılar), build ayarı gerekmez — düz HTML.
4. **Deploy** de.
5. Vercel sana bir adres verir, örn: `https://bostabak-gizlilik.vercel.app`
6. Gizlilik politikası adresin: **`https://bostabak-gizlilik.vercel.app/`**

## Alternatif (Vercel CLI ile)
```
cd bostabak-gizlilik
npx vercel --prod
```
İlk seferde proje adı sorar (örn. "bostabak-gizlilik"), sonra adresi verir.

## Play Console'a ekleme
Aldığın adresi (örn. `https://bostabak-gizlilik.vercel.app/`):
- Play Console → Uygulama → **App content → Privacy Policy** alanına yapıştır.
