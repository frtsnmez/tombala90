# AralıkTombala – Online

AralıkTombala is a mobile-friendly Turkish Tombala game built with Node.js, Express and Socket.IO.

## Features
- Room creation and six-digit room codes
- Host approval for joining players
- Up to 100 players per room (application-level cap)
- One automatically generated 3x9 / 15-number ticket per player
- Manual or automatic number drawing
- Server-side validation of first çinko, second çinko and tombala claims
- Winner lists separated by prize category; multiple winners per category are displayed
- `/health` health-check endpoint

## Run locally

```bash
npm install
npm start
```

The server listens on `process.env.PORT` or port `3000`.

## Deploy on Render

- Build command: `npm install`
- Start command: `npm start`
- Health check path: `/health`

## Important production notes

The current MVP stores rooms and game state in process memory. A server restart or redeploy clears active rooms and winners. Before relying on the service for regular events, add persistent storage (e.g. PostgreSQL), and perform a prolonged 100-client load test. The 100-player room limit is an application setting, not a verified capacity guarantee.

## Yönetici ekranı (v0.2)
- Sabit yönetici kontrol paneli, son numara ve 1–90 sayı tablosu.
- Onay bekleyenler ve katılımcılar ayrı kaydırılabilir listelerde.
- Tekrarlanan oda güncellemeleri onay butonlarını yeniden oluşturmaz; bağlantı/yanıt hataları görünür.
- Geçici bağlantı kopmalarında mevcut oturum ve kart korunur. Sunucu yeniden başlarsa oyun verileri kaybolur.

## AralıkTombala v0.3
- Her çekilişte yönetici ve oyuncu ekranında plaka ili (1–81), Türkiye ve dünya tarihinden iki kısa bilgi. Her iki yıl da çekilen sayı ile biter; yıllar birbirinden bağımsızdır. Bilgilerin kaynakları yıl bağlantılarında, veri dosyası public/trivia.js içindedir.
- Ses aç düğmesiyle Türkçe numara, birinci çinko, ikinci çinko ve tombala anonsu. Kazananın adı da okunur. Tarih bilgileri okunmaz.
- Ses her cihazda varsayılan olarak kapalıdır. Tarayıcının ses sentezi ve Türkçe ses desteğine bağlıdır. Aynı ortamda yalnızca yönetici cihazında açılması önerilir.
- Son numara çekildikten sonra da kartı tamamlayan oyuncular geçerli çinko/tombala talebi gönderebilir.
- GitHub güncellemesi: server.js, public/index.html ve yeni public/trivia.js dosyalarını ilgili konumlarına yükleyin. Yeni dosya zorunludur. Render otomatik dağıtıma ayarlıysa commit sonrasında yeniden dağıtır.
- Yerel test: 100 oyuncu, 90 farklı numara, 9000/9000 numara olayı; gerçek tarayıcıda yönetici ve oyuncu ekranları, üç ekran boyutu, tüm ödül anonslarının çağrılması ve son sayıdaki talepler. Ses motoru testte taklit edilmiştir; gerçek iOS/Android ses çıkışı cihazda denenmelidir.

## AralıkTombala v0.4
- Ses düğmesi yalnızca aktif yönetici panelinde görünür. Yedek yönetici yetkiyi devralınca kendi cihazında sesi açabilir; yetki kaybedildiğinde veya bağlantı kesildiğinde ses kapanır.
- Çekilen sayı kutuları yüksek kontrastlı renkle doldurulur: yönetici ve çekilen sayılar listesinde yeşil, en son sayı altın; oyuncu kartında çekilenler altın, elle işaretlenenler yeşil.
- v0.3'e göre yalnızca public/index.html ve README.md değişmiştir. Tam paket önceki yöntemle tek seferde de yüklenebilir.

## AralıkTombala v0.5
- Sesli anons ve ses düğmesi tamamen kaldırılmıştır.
- Kazananın adı ve ödülü tüm bağlı yönetici/oyuncu ekranlarında 3,5 saniyelik, oyunun kontrollerini engellemeyen konfeti kutlaması olarak görünür. Aynı türde peş peşe kazananlar birleştirilir; kalıcı kazanan listesi tüm isimleri gösterir. Hareket azaltma ayarı açık cihazlarda konfeti hareketi gösterilmez.
- Oyuncunun kendi kartında birinci çinko, ikinci çinko ve tombalaya kalan sayı hesaplanır. Hesap, elle işaretlemeye değil çekilen gerçek sayılara dayanır; ikinci çinko iki en yakın satırın toplam eksiğidir. Ödül talepleri ve sunucu doğrulaması değişmemiştir.
- Aynı çekiliş ve oda verileri tekrar geldiğinde sayı tablosu, kart, kazanan listesi ve değişmeyen oyuncu listesi gereksiz yere yeniden oluşturulmaz. Canlı Render gecikmesinin çözülüp çözülmediği gerçek cihazlarda ayrıca kontrol edilmelidir.
- Yerel tarayıcı testi: 90 çekilişin tümünde kalan sayılar, üç ödül animasyonu, sıfırlama, yedek yönetici, üç ekran boyutu ve sesin kaldırılması başarılı. Yerel 100 oyuncu testi: 9000/9000 sayı bildirimi.
- Güncellemek için paketin içindeki dosyaları mevcut GitHub repository ana klasörüne yükleyin; public klasörünü koruyun.
