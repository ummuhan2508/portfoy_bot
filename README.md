# portfoy_bot
# 📁 Proje Portföyü Veritabanı Yöneticisi (DB_Manager)

Bu proje, kullanıcıların yazılım projelerini, kullandıkları teknolojileri (becerileri) ve projelerin geliştirme aşamalarını **SQLite** veritabanı üzerinde kolayca saklamalarını ve yönetmelerini sağlayan Python tabanlı bir veritabanı yönetim modülüdür. Özellikle Discord botları veya kişisel portföy uygulamaları için arka plan (backend) veri katmanı olarak tasarlanmıştır.

## 🚀 Özellikler

* **Otomatik Tablo Oluşturma:** Projeler, beceriler ve durumlar için ilişkisel veritabanı tablolarını (`projects`, `skills`, `project_skills`, `status`) tek komutla kurar.
* **Varsayılan Veri Desteği:** Başlangıçta temel becerileri (`Python`, `SQL`, `API`, `Discord`) ve proje durumlarını (`Prototip Oluşturma`, `Geliştirme Aşamasında`, `Tamamlandı`, `Güncellendi`, `Bırakılmış/Desteklenmiyor`) otomatik olarak ekler.
* **Çoklu Kullanıcı Desteği:** `user_id` bazlı sorgular sayesinde her kullanıcının yalnızca kendi projelerini görüntülemesini, güncellemesini ve silmesini sağlar.
* **Tam CRUD İşlemleri:** Proje ekleme, beceri atama, proje bilgilerini getirme, güncelleme ve silme işlemlerini destekler.

## 🗄️ Veritabanı Şeması

Modül içerisinde 4 temel ilişkisel tablo bulunur:
1. **`projects`:** Proje adı, açıklaması, bağlantısı (URL), kullanıcı ID'si ve durum bilgisini tutar.
2. **`skills`:** Sistemde tanımlı programlama dilleri ve araçları listeler.
3. **`status`:** Projelerin hangi aşamada olduğunu belirten durum etiketlerini barındırır.
4. **`project_skills`:** Projeler ile kullanılan beceriler arasındaki çoka-çok (many-to-many) ilişkiyi kurar.

## 🛠️ Kurulum ve Kullanım

1. Proje dizininde `config.py` adında bir dosya oluşturun ve veritabanı dosya yolunu tanımlayın:
   ```python
   DATABASE = "portfolio.db"
   ```

2. Veritabanı tablolarını oluşturmak ve varsayılan verileri yüklemek için ana dosyayı çalıştırın:
   ```bash
   python database.py
   ```
   *(Not: Dosya adınız farklıysa `database.py` yerine kendi dosya adınızı yazın.)*

3. Modülü kendi projenize (örneğin Discord botunuza) dahil edip kullanın:
   ```python
   from database import DB_Manager
   from config import DATABASE

   manager = DB_Manager(DATABASE)

   # Yeni proje ekleme (user_id, proje_adı, url, status_id)
   manager.insert_project([(123456789, "Portföy Botu", "https://github.com...", 2)])

   # Projeye beceri ekleme
   manager.insert_skill(123456789, "Portföy Botu", "Python")

   # Kullanıcının projelerini listeleme
   projeler = manager.get_projects(123456789)
   print(projeler)
   ```

## 📋 Gereksinimler

* Python 3.x
* `sqlite3` (Python standart kütüphanesi ile birlikte gelir, harici kurulum gerektirmez.)
