Nam-ı diğer CSP problemleri daha hayattan probmlemler. Şu ana kadar search problemlerinde hep state'ler vardı ve biz o state'leri gezerek hedef state'e ulaşmayı istiyorduk. Hatta bazı heuristic gonksiyonlar keşfetmiştik ki bunlar anlık state'i hedef ile kıyaslayarak hedef state'e ulaşmamızı kolaylaştırıyordu. Şimdi problemimiz biraz değişiyor. Elimizde yine state'ler var ama bu state'ler bir değişken seti olarak karşımızda. Biz öyle bir değişken seti arıyoruz ki yerine getirmemiz gereken bütün constraint'leri sağlıyor olsun. Şu ana kadar iki şeyden bahsettik: değişkenler ve bu değişkenlerin sağlamak zorunda olduğu constraint'ler. Bir de bu değişkenlere atadığımız değerler var ki bu değerler domain'den gelmekte. Variables, domains, constraints..

![](https://github.com/EmreOzkose/AI-notes/blob/master/images/ch6/1.png)

Şimdi bir örnek üzerinden gidelim. Problemimiz map coloring problemi olarak biliniyor. Kısaca haritadaki her bir şehri komşular aynı renkte olmamak üzere boyamak lazım.

![](https://github.com/EmreOzkose/AI-notes/blob/master/images/ch6/2.png)

Yukarıda 3 önemli şeyden bahsetmiştik: Değişkenler, domain'ler ve constraint'ler. 
- Değişkenler her bir  şehir.
- Domains: {yeşil, mavi, kırmızı}.
- Constraints : komşular farklı renkte olacak.



