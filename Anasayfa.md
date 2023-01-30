# Mangile Belgeler
Mangile; Front-End ve Back-End teknolojilerini aynı anda kullanan, Kullanıcı Arayüzü ve Arkaplan sistemlerine önem veren, dinamik, hızlı ve tamamıyla Türkçe bir manga okuma web sitesidir. Aşağıda kullanılan tüm teknolojiler ve bu teknolojilerin ne amaçlı kullanıldığı belirtilmiştir.

1. Vuejs ve alt teknolojileri
Vuejs ve Nuxtjs, Mangile'da 3. versiyonları kullanılan ve dinamik web siteleri oluşturmaya yarıyan JavaScript Framework'leridir. Mangile daha hızlı ve rahat olması için bu teknolojiler kullanılarak oluşturulmuştur.
2. Kullanıcı Arayüzü teknolojileri
Kullanıcı Arayüzü Mangile'da en önemli bölümlerden biridir. Bu bağlamda sistem; CSS kullanımını kolaylaştıran Tailwindcss ve bunun alt teknolojisi olan ve hazır bileşenler sağlayan Daisyui kullanır. Ayrıca site içinde kullanılan webfont'lar için FontAwesome kullanan sistem, kullanıcı arayüzünde kendi cdn'inden de faydalanır. CDN gizli bir token ile korunur ve herkese açık değildir.

Bu teknolojileri kullanmak için JavaScript ve TypeScript programlama (!) dillerini kullanan Mangile, JavaScript'in Nodejs runtime'ını Nuxtjs ile birlikte kullanır. Ayrıca kendi cdn'ine bağlı olmayan diğer tüm veriler için MangaDex Api'ı kullanılır.

Projeye katkı sağlamak için, bu teknolojiler ayrıntılı bilinmeli ve yanlış bir şey kodlanmamalıdır. Daha fazla bilgi için [Katkı Sağlama Rehberi](https://github.com/falsisdev/mangile/blob/master/CONTRIBUTING.md)ni ziyaret edebilirsiniz.