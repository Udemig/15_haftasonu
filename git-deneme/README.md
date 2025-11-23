# Git Versiyon Kontrol Sistemi Kullanımı

## Git İlk Konfigürasyonu(bunları cihaz başına sadece bir kez yapacağız)

Kullanıcı bilgilerini girmek adına:
> git config --global user.name "Ad Soyad"
> git config --global user.email "email@example.com"


## Bir Projeye Git Sistemini Dahil Etmek

Projede git ekosistemini başlatır. Proje başına 1 kez yürütülür.

>git init

## Git Dosya Durumları

>U - Untracked (Değişiklik Takip Edilmiyor)

Takip edilmeyen dosya anlamına gelir, yapılan commitlerde(sürümlerde) bu dosya bulunmayacak anlamına gelir. Sürümlerde dosyalarımızın bulunması için bu dosyaları takip etmemiz gerekir.

>A - Index Added (Değişiklik Takip Ediliyor)

Bu dosyada yapılan değişiklikler şuan takibe alındı ve bir sonraki committe yüklenmiş olacaklar anlamına gelir.

>M - Modified (Önceden Takip Edildi ama Tekrar Güncellendi)

Bu dosya daha önceki bir committe mevcuttu, fakat şuan içinde önceki commitlerde olmayan bazı değişiklikler var.

## Git ile Dosyaları Takip Etmek

>git add dosya.html

Tek tek bütün dosyaları yazmak yerine

>git add .

dersek proje içindeki bütün dosyalar takibe alınır.


## Takip Edilen Dosyalardan bir Sürüm Oluşturmak

commit = sürüm manasına gelir, her bir commit, projenin bir versiyonu gibi düşünülebilir.

Commitler asla birbirinin üzerine yazılmaz, sadece kronolojik olarak önce ve sonra şeklinde ayrı ayrı proje örnekleri gibi düşünülebilir.

her bir commitin o anki sürümde yapılan değişiklikleri temsil eden bir mesaja ihtiyacı vardır.

> git commit -m "mesaj"


## Anlık Git Durumunu Görme

>git status


## Commit Tarihçesini Görme

>git log




<!-- * ORTA SEVİYE KOMUTLAR --------------------------->

## Önceki Bir Commite Geri Dönmek.

Öncelikle gidilecek commitin IDsine ihtiyacımız var.

> git log

ile önceki commitleri görüp istediğimiz ID'yi kopyalarız.

Ardından bu commite geri dönmek için

> git checkout commit-id


Geri döndüğümüz commiti beğenirsek bu commitin IDsini kullanarak:

> git reset --hard commit-id

girebiliriz. Fakat kullanırken dikkatli olmak gerekir, çünkü kendisinden sonra oluşturulan bütün sürümleri siler.

Eğer beğenmezsek

>git checkout master

veya hangi branchte çalışıyorsak o branchin ismini girerek en son commitimize geri dönebiliriz.