# Panocan.com — v0 Doğrulama Sitesi & 2 Dakikalık Yayın Kılavuzu

Bu klasör, `panocan.com` için **7 günlük sıfır-CAPEX doğrulama kapısı (Seçenek 3)** kapsamında hazırlanmış tek sayfalık statik doğrulama vitrinini ve saha/satış doğrulama kitini içerir.

## Dosyalar
- `index.html`: Tek dosya, sıfır harici JS bağımlılığı, CSP-güvenli `panocan.com` v0 doğrulama sitesi (canlı 70/30 TV simülatörü, şeffaf pilot hesaplayıcı, Reklamveren/Mekân çift taraflı başvuru formu).
- `validation_playbook.md`: 20 spor salonu/kafe + 20 reklamveren için telefon/WhatsApp metinleri, itiraz cevapları ve 7. gün Kill-Gate skor tablosu.
- `vercel.json`: Statik yayın ve güvenlik başlıkları.
- `robots.txt`: Arama motoru izni.

## Yayına Almadan Önce Yapılacak 1 Dakikalık Ayar
`index.html` içinde `PANOCAN_CONFIG` bloğunu bulun (1480. satır):

```js
const PANOCAN_CONFIG = {
  whatsappNumber: '905XXXXXXXXX', // Kendi WhatsApp numaranız (başında + olmadan)
  contactEmail: 'iletisim@panocan.com',
  webhookUrl: '' // Opsiyonel: Formspree (https://formspree.io/f/XXXX) veya Web3Forms URL'si
};
```

- `webhookUrl` girerseniz form kayıtları doğrudan e-postanıza / Google Sheets'e düşer.
- `webhookUrl` boş kalsa bile form çalışır; kullanıcıya anında önceden doldurulmuş **WhatsApp**, **E-posta** ve **Özeti Kopyala** butonları açılır.

## 2 Dakikada Ücretsiz Yayınlama (`$0/ay`)

### Seçenek A — Vercel CLI ile
```powershell
cd e:\Gemini\panocan
npx vercel --prod
```
Ardından Vercel Dashboard -> Project Settings -> **Domains** bölümünden `panocan.com` ve `www.panocan.com` alan adlarını ekleyin (Vercel'in vereceği `A` kaydını `76.76.21.21` ve `www` `CNAME` kaydını `cname.vercel-dns.com` olarak registrar panelinize girin).

### Seçenek B — Cloudflare Pages (Sürükle-Bırak, CLI gerektirmez)
1. Cloudflare Dashboard -> **Workers & Pages** -> **Create** -> **Pages** -> **Direct Upload**.
2. `e:\Gemini\panocan` klasörünü sürükleyip bırakın.
3. **Custom Domains** sekmesinden `panocan.com`'u bağlayın.
