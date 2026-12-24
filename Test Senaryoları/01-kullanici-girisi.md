# Kullanıcı Girişi Test Senaryoları

## GIRIS-01: Username boş, password sisteme kayıtlı değilken giriş yapılamaması

 **Ön Koşul :** Kullanıcı https://www.saucedemo.com/ sitesine ulaşmış.<br>
 <br>
 **Testin Adımları:** <br>1. Username alanını boş bırakın.<br>2. Password alanına "random1981" yazın.<br>3. Login butonuna tıklayın.<br>
 <br>
 **Test Verisi:** password: random1981<br>
 <br>
 **Beklenen Sonuç:** Sisteme giriş yapmaz, username alanını doldurmanın gerekli olduğunu söyleyen bir uyarıyla birlikte şifrenin yanlış olduğunu söyleyen bir uyarı verir<br>
 <br>
 **Gerçekleşen Sonuç:**
 <br>
 **Durum :**


 ## GIRIS-02: Username sistemde kayıtlı değil, password boşken giriş yapılamaması

**Ön Koşul :** Kullanıcı https://www.saucedemo.com/ sitesine ulaşmış.<br>
<br>
**Testin Adımları:** <br> 1. Username alanına "random1_user1" yazın.<br>2. Password alanını boş bırakın.<br>3. Login butonuna tıklayın.<br>
<br>
**Testin Verisi:** username: random1_user1<br>
<br>
**Beklenen Sonuç:** Sisteme giriş yapmaz, "password id required" veya kullanıcı adının geçersiz olduğunu söyleyen bir uyarı verir<br>
<br>
**Gerçekleşen Sonuç:** 
<br>
**Durum :**


## GIRIS-03: Username ve password boşken giriş yapılamaması

**1. Ön Koşul :** Kullanıcı https://www.saucedemo.com/ sitesine ulaşmış.<br>
<br>
**2. Testin Adımları :** <br>1. Username alanını ve password alanını boş bırakın.<br>2. Login butonuna tıklayın.<br>
<br>
**3. Testin Verisi :** - <br>
<br>
**4. Beklenen Sonuç :** Sisteme giriş yapmaz, "username is required" ve "password is required" uyarılarını verir.<br>
<br>
**5. Gerçekleşen Sonuç :**
<br>
**6. Durum :**


## GIRIS-04: Sistemde kayıtlı olmayan username ve password ile giriş yapılamaması

**1. Ön Koşul :** Kullanıcı https://www.saucedemo.com/ sitesine ulaşmış.<br>
<br>
**2. Testin Adımları :** <br>1. Usarname alanına "user11_33" yazın.<br>2. Password alanına "randomuser.55" yazın.<br>3. Login butonuna tıklayın.<br>
<br>
**3. Testin Verisi :** Username: user11_33 , Password: randomuser.55
<br>
**4. Beklenen Sonuç :** Sisteme giriş yapmaz, Kullanıcı adı ve şifrenin hatalı olduğuna dair bir uyarı mesajı gözükür.
<br>
**5. Gerçekleşen Sonuç :**
<br>
**6. Durum :**

## GIRIS-05: Geçerli username ve geçersiz password ile giriş yapılamaması

**1. Ön Koşul :** Kullanıcı https://www.saucedemo.com/ sitesine ulaşmış.<br>
<br>
**2. Testin Adımları :** <br>1. Username alanına "standard_user" yazın.<br>2. Password alanına "matrix.05" yazın.<br>3. Login butonuna tıklayın.<br>
<br>
**3. Testin Verisi :** Username: standar_user , Password: matrix.05
<br>
**4. Beklenen Sonuç :** Sisteme giriş yapmaz, şifrenin hatalı olduğunu söyleyen bir uyarı mesajı görünür.<br> 
<br>
**5. Gerçekleşen Sonuç :**  
<br>
**6. Durum :**


## GIRIS-06: Geçersiz username ve geçerli password ile  giriş yapılamaması

**1. Ön Koşul :**  Kullanıcı https://www.saucedemo.com/ sitesine ulaşmış.<br>
<br>
**2. Testin Adımları :** <br>1. Username alanına "mouse12" yazın.<br>2. Password alanına "secret_sauce" yazın.<br>3. Login butonuna tıklayın.
<br>
**3. Testin Verisi :** Username: mouse12 , Password: secret_sauce
<br>
**4. Beklenen Sonuç :** Sisteme giriş yapılmaz, kullanıcı adıyla şifrenin eşleşemediğini söyleyen bir uyarı mesajı verir.<br> 
<br>
**5. Gerçekleşen Sonuç :**
<br>
**6. Durum :**


## GIRIS-07: standard_user ve geçerli password ile başarılı giriş

**1. Ön Koşul :** Kullanıcı https://www.saucedemo.com/ sitesine ulaşmış.<br>
<br>
**2. Testin Adımları :** <br>1. Username alanına "standard_user" yazın.<br>2. Password alanına "secret_sauce" yazın.<br>3. Login butonuna tıklayın.<br>
<br>
**3. Testin Verisi :** Username: standard_user  , password: secret_sauce
<br>
**4. Beklenen Sonuç :** Sisteme giriş yapılır ve ana sayfa(Products sayfası) açılır.
<br>
**5. Gerçekleşen Sonuç :**
<br>
**6. Durum :**



## GIRIS-08: locked_out_user ve geçerli password ile girişin engellenmesi

**1. Ön Koşul :** Kullanıcı https://www.saucedemo.com/ sitesine ulaşmış.<br>
<br>
**2. Testin Adımları:** <br>1. Username alanına "locked_out_user" yazın.<br>2. Password alanına "secret_sauce" yazın.<br>3. Login butonuna tıklayın.<br>
<br>
**3. Testin Verisi :**  Username: locked_out_user , Password: secret_sauce 
<br>
**4. Beklenen Sonuç:** Sisteme giriş yapmaz, bu kullanıcının artık geçersiz olduğunu söyleyen bir uyarı mesajı verir.<br>
<br>
**5. Gerçekleşen Sonuç :** 
<br>
**6. Durum :**




## GIRIS-09: problem_user ve geçerli password ile başarılı giriş

**1. Ön Koşul :** Kullanıcı https://www.saucedemo.com/ sitesine ulaşmış.<br>
<br>
**2. Testin Adımları:**<br> 1. Username alanına "problem_user yazın.<br>2. Password alanına "secret_sauce" yazın.<br>3. Login butonuna tıklayın.<br>
<br>
**3. Testin Verisi:** Kullanıcı adı: problem_user   ,  Password: secret_sauce<br>
<br>
**4. Beklenen Sonuç:** Kullanıcı sisteme giriş yapar, "Product" ana sayfası açılır.
<br>
**5. Gerçkeleşen Sonuç:**
<br>
**6. Durum:**


## GIRIS-10: performance_glitch_user ve geçerli password ile başarılı giriş

**1. Ön Koşul :** Kullanıcı https://www.saucedemo.com/ sitesine ulaşmış.<br>
<br>
**2. Testin Adımları:** <br> 1. Username alanına "performance_glitch_user" yazın.<br>2. Password alanına "secret_sauce" yazın.<br>3. Login butonuna tıklayın.<br>
<br>
**3. Testin Verisi:** Username: performance_glitch_user , Password: secret_sauce
<br>
**4. Beklenen Sonuç:** Kullanıcı sisteme giriş yapar, "Product" ana sayfası açılır.
<br>
**5. Gerçekleşen Sonuç:**
<br>
**6. Durum:**



## GIRIS-11: error_user ve geçerli password ile başarılı giriş

**1. Ön Koşul :** Kullanıcı https://www.saucedemo.com/ sitesine ulaşmış.<br>
<br>
**2. Testin Adımları:** <br> 1. Username alanına "error_user" yazın.<br>2. Password alanına "secret_sauce" yazın.<br>3. Login butonuna tıklayın.<br>
<br>
**3. Testin Verisi:** Username: error_user , Password: secret_sauce
<br>
**4. Beklenen Sonuç:** Kullanıcı sisteme giriş yapar, "Product" ana sayfası açılır.
<br>
**5. Gerçekleşen Sonuç:**
<br>
**6. Durum:**


## GIRIS-12: visual_user ve geçerli password ile başarılı giriş

**1. Ön Koşul :** Kullanıcı https://www.saucedemo.com/ sitesine ulaşmış.<br>
<br>
**2. Testin Adımmları:** 1. Username alanına "visual_user" yazın.<br>2. Password alanına "secret_sauce" yazın.<br>3. Login butonuna tıklayın.<br>
<br>
**3. Testin Verisi:** Username: visual_user , Password: secret_sauce
<br>
**4. Beklenen Sonuç:** Kullanıcı sisteme giriş yapar, "Product" ana sayfası açılır.
<br>
**5. Gerçekleşen Sonuç:**
<br>
**6. Durum :**
