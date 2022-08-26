[7, 5, 1, 8, 3, 6, 0, 9, 4, 2] dizisinin Binary-Search-Tree aşamalarını yazınız.
İkili arama ağacı, her düğümün solundaki koldan ulaşılabilecek bütün verilerin düğümün değerinden 
küçük, sağ kolundan ulaşılabilecek verilerin değerinin o düğümün değerinden büyük olmasını şart koşar.

1=)İkili arama ağacı, her düğümün solundaki koldan ulaşılabilecek bütün verilerin düğümün değerinden küçük, 
sağ kolundan ulaşılabilecek verilerin değerinin o düğümün değerinden büyük olmasını şart koşar.

2=)root=7		7	

3=)5 sayısı 7'den küçük olduğunda 7'nin soluna ekledik

4=)1 sayısı 5'ten ve 7'den küçük olduğunda 7 ve 5'in soluna ekledik

5=)8 sayısı 7'den büyük olduğunda 7'nin sağına ekledik

6=)3 sayısı 7'den ve 5'ten küçük olduğunda 5'in soluna, 1'den büyük olduğunda 1'in sağına ekledik

7=)6 sayısı 7'den küçük olduğunda 7'nin soluna, 5'ten büyük olduğunda 5'in sağına ekledik

8=)0 sayısı 7'den, 5'ten ve 1'den küçük olduğunda 1'in soluna ekledik

9=)9 sayısı 7'den ve 8'den büyük olduğunda 8'in sağına ekledik

10=)4 sayısı 7'den ve 5'ten küçük olduğunda 5'in soluna, 1'den ve 3'ten büyük olduğunda 3'ün sağına ekledik

11=)2 sayısı 7'den ve 5'ten küçük olduğunda 5'in soluna, 1'den büyük olduğunda 1'in sağına ve 3'ten küçük olduğunda 3'ün soluna ekledik