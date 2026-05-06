# Karahan Ticaret

Modern, responsive ve RESTful API ile çalışan hırdavat e-ticaret platformu.

## Teknolojiler

- Frontend: HTML5, CSS3, Vanilla JavaScript modülleri
- Backend: Node.js, Express
- Veritabanı: MySQL
- Oturum: JWT
- Güvenlik: Helmet, rate limit, input validation, prepared SQL queries

## Kurulum

1. MySQL üzerinde veritabanı şemasını oluşturun:

```sql
SOURCE database/schema.sql;
```

Alternatif olarak dosyayı MySQL Workbench veya phpMyAdmin içinde çalıştırabilirsiniz.

2. Backend ortam dosyasını oluşturun:

```bash
cd backend
copy .env.example .env
```

`.env` içindeki MySQL kullanıcı adı, şifre ve JWT anahtarını kendi ortamınıza göre güncelleyin.

3. Bağımlılıkları kurun:

```bash
npm install
```

PowerShell yürütme politikası npm'i engellerse Windows'ta şunu kullanın:

```powershell
npm.cmd install
```

4. Demo ürünlerini ve admin kullanıcısını ekleyin:

```bash
npm run db:seed
```

Varsayılan admin:

- Email: `admin@karahan.local`
- Şifre: `Admin123!`

5. Sunucuyu başlatın:

```bash
npm run dev
```

Site: [http://localhost:3000](http://localhost:3000)

API sağlık kontrolü: [http://localhost:3000/api/health](http://localhost:3000/api/health)

## Proje Yapısı

```text
frontend/             SPA giriş dosyası ve SEO dosyaları
assets/               CSS, JS ve yerel PNG görseller
components/           Frontend bileşen modülleri
backend/              Express REST API
database/             MySQL şeması
tools/                Geliştirme yardımcı scriptleri
```

## Önemli API Uçları

- `POST /api/auth/register`
- `POST /api/auth/login`
- `GET /api/products`
- `GET /api/products/:slug`
- `POST /api/orders`
- `GET /api/admin/orders`
- `POST /api/admin/products`
- `PUT /api/admin/products/:id`
- `DELETE /api/admin/products/:id`

## Notlar

- Sepet verisi frontend tarafında `localStorage` ile saklanır.
- Sipariş oluşturulurken fiyat ve stok bilgisi sunucuda tekrar hesaplanır.
- Admin paneli için JWT rol kontrolü zorunludur.
- Ürün görselleri dış kaynağa bağlı değildir; `npm run assets` komutu ile yeniden üretilebilir.
