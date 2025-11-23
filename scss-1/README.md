# SCSS ve Düz CSS

SCSS kendiliğinden tarayıcılarda çalışamadığı için düz CSS koduna derlenmesi(compile) gerekir. Bunun için de VSCode'daki "Live Sass Compiler" eklentisini kullanıp aşağıdaki Watch Sass butonuna basıp "Watching..." yazısını gördüğümüzden emin olmak gerekir.

HTML'de `<link>` yaparken .scss uzantılı dosyayı değil, düz .css uzantılı dosyayı bağlamak zorundayız.


## SCSS Kullanışlı Özellikleri

1) SCSS Nesting

CSS'te bir seçici ile sadece 1 elementi seçebilirken ve o seçicinin içerisinde alt elementleri seçemezken,

SCSS'te bir seçiyi kullanarak hem o elemente stil verip hem de içerisinde tekrar bir seçici açarak alt elementlere de erişebiliriz.

2) SCSS Operatörleri

Self Operator => & (and, ampersand)

Nested (içe içe geçmiş) yapılarda elementin kendisini seçmek için kullanılır, mesela &:hover dediğimizde elementin kendisinin hoverlı halini belirle demiş oluruz bu sayede en dışarı çıkıp sıfırdan seçici belirlemek yerine kısayoldan hover animasyonu ekleriz.

Aynısı :active gibi sözdesınıflar için de geçerlidir

3) Değişken Belirleme

$isim: değer;

şeklinde SCSS değişkenleri belirlenebilir.
Ardından yine $isim ile çağırabiliriz.

ÖRN:

>$primary-color: rgb(247, 0, 0);

body {
    background-color: $primary-color;
}


4) Modüllendirme

SCSS'te projenin farklı bölümleriyle alakalı kodları farklı dosyalarda tutabiliriz, bu ufak css parçacıkları içeren dosyalara "modül" deriz.

Modül dosyası oluştururken mutlaka başına _ (alt çizgi) koymak gerekir.

Modül dosyasını style.scss'te import ederken ise başındaki alt çizgiyi ve sonundaki .scss uzantısını koymamak gerekir. (yani sadece ismi olacak)


5) Döngüler (For-loop)

Normalde tek tek seçmemiz gereken birden fazla elementi for döngüsü kullanarak birkaç satır kodla yazabiliriz. Bu bize inanılmaz miktarda kod tasarrufu sağlar.