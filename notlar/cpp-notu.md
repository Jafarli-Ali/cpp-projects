# C++  İşaretçiler ve Bellek yönetimi

## Nerede karşılaştım ?
cpp dersine dinamik dizi ve sınıf yapılarıyla çalışırken karşılaştım

## Ne Öğrendim?
'new' ile ayrılan alanların 'delete[]' ile serbest bırakılması gerektiğini öğrendim

## Örnek
'''cpp
int*dizi = new int[5]; 
delete[] dizi;
dizi = nullptr;
