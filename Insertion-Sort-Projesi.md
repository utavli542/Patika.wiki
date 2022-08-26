1.[22,27,16,2,18,6]->[2,27,16,22,18,6]->[2,6,16,22,18,27]->[2,6,16,18,22,27]
2.1+2+3+4…..+n-1 = [n*(n-1)]/2   :  n^2 => O(n^2)
3.
Worst case : TAM TERS VERİLMİŞ DİZİ, bu durumda dizinin her bir elemanı bir gerisindekinden küçük olacaktır. 
Dolayısıyla 1'inci eleman için iç döngü 0 2 eleman için geriye doğru 1, 3. eleman için iki daha sonra 3 4 5 6… n kadar geriye hareket yapacaktır. 
Yani 1+2+3+4…..+n-1 = [n*(n-1)]/2   :  n^2

Best case : TAM SIRALI DİZİ,   n tane sayinin üzerinden birer defa geçer ve hiç birini geriye doğru ilerletme gereği olmadığı için bu tek geçişle kalır. Yani n

Avarage case : Worst case ile best case'in ortalamasını aldığımızda   n^2 olarak buluruz.

4.18 sayısı ortalarda olduğu için Avarage case'in kapsamına girer