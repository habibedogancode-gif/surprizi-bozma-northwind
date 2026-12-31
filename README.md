# Northwind — Sürprizi Bozma

Supabase üzerindeki `products` tablosundan çekilen ürünlere kategori ve fiyat aralığı filtresi uygulayıp kalan alt kümeden rastgele sürpriz ürün seçen web uygulaması.

## Bağlantılar
- **Canlı Uygulama (Render):** https://surprizi-bozma-northwind.onrender.com
- **Kaynak Kod (GitHub):** https://github.com/habibedogancode-gif/surprizi-bozma-northwind

## Mimari ve Çalışma Mantığı
1. **Veritabanı (Supabase):** 6 ürün kaydı, özel `category` sütunu (`İçecekler`, `Baharatlar`, `Deniz Ürünleri`, `Süt Ürünleri`) ve `anon` okuma izni.
2. **Sunucu (Node.js / Express):** `server.js` üzerinden `/api/config` ve `public/index.html` sunumu.
3. **İstemci & Kura (`public/index.html`):** Önce seçilen kategori ve fiyat bandına göre istemci tarafında eleme yapılır, ardından **Sürprizi Boz** ile filtrelenmiş listeden rastgele seçim yapılır. Eşleşme yoksa *"Bu filtrede ürün bulunamadı"* uyarısı gösterilir; seçimler **Son Açılanlar** ve açılır **JSON** kutusunda takip edilir.
