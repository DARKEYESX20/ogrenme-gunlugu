# Diziler (Arrays)
## Nerede karşılaştım? 
Programlamaya Giriş Ödev 1'i yaparken Dizilere ihtiyacımın olduğunu gördüm.
## Ne öğrendim? 
Dizilerin belleğin bir bölümünde aynı veri tipinden birden fazla elemanı sakladığını öğrendim.
## Örnek 
``` 
#include <iostream>
#include <string>

using namespace std;

int main(){
    string ArabaMarkalari[] {"Bugatti", "Ferrari", "Ford", "Fiat", "Opel"};
    int FavoriSayilar[] {3, 7, 11, 37, 360, 216};

    cout << ArabaMarkalari[0] << endl; // Bunu yazdığımda Dizi sırasındaki 0. Araba Markası Olan Bugatti'yi ekrana yazar.
    cout << FavoriSayilar[2] << endl; // 3.Sıradaki (İndeksi 2) olan 11'i ekrana yazar.

    return 0;
}
/*
Bu sayede bir veri tipinden birden fazla ifadeyi çok rahat bir şekilde içinde saklayan eleman oluşturmuş oluyoruz.
Bu kod yazarken işimize yarıyor.
*/
``` 
## Kaynak 
[Learn C++ With Me #9 - Arrays](https://www.youtube.com/watch?v=1FVBeLD_FdE)
