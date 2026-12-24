# Kullanıcı Girişi Test Senaryoları

## GIRIS-01: Username boş, password sisteme kayıtlı değilken giriş yapılamaması

 **Ön Koşul :** Kullanıcı https://www.saucedemo.com/ sitesine ulaşmış.<br>
 <br>
 **Testin Adımları:** <br>1. Username alanını boş bırakın.<br>2. Password alanına "random1981" yazın.<br>3. Login butonuna tıklayın.<br>
 <br>
 **Test Verisi:** Password: random1981<br>
 <br>
 **Beklenen Sonuç:** Sisteme giriş yapmaz, username alanını doldurmanın gerekli olduğunu söyleyen bir uyarıyla birlikte şifrenin yanlış olduğunu söyleyen bir uyarı verir.<br>
 <br>
 **Gerçekleşen Sonuç:** <br>Brave:<br>
 <img width="467,5" height="496" alt="image" src="https://github.com/user-attachments/assets/97576e8c-8804-48cb-8a80-d9811e53211f" /><br>
 Firefox:<br>
 <img width="485" height="503" alt="image" src="https://github.com/user-attachments/assets/1342a3e3-94f3-4012-8b09-d7b71e91621b" /><br>
 Microsoft Edge:<br>
 <img width="471" height="506" alt="image" src="https://github.com/user-attachments/assets/8e88759a-ecda-48c4-86a7-22ef53337616" /><br>
 <br>
 
 **Durum :**  Başarılı


 ## GIRIS-02: Username sistemde kayıtlı değil, password boşken giriş yapılamaması

**Ön Koşul :** Kullanıcı https://www.saucedemo.com/ sitesine ulaşmış.<br>
<br>
**Testin Adımları:** <br> 1. Username alanına "random1_user1" yazın.<br>2. Password alanını boş bırakın.<br>3. Login butonuna tıklayın.<br>
<br>
**Testin Verisi:** Username: random1_user1<br>
<br>
**Beklenen Sonuç:** Sisteme giriş yapmaz, "password is required" veya kullanıcı adının geçersiz olduğunu söyleyen bir uyarı verir.<br>
<br>
**Gerçekleşen Sonuç:** <br>Brave:<br>
<img width="465" height="495" alt="image" src="https://github.com/user-attachments/assets/9ea53bef-8f55-455d-a856-0123c90e2750" /><br>
 Firefox:<br>
 <img width="486" height="505" alt="image" src="https://github.com/user-attachments/assets/2025ab8a-e3d3-43f5-b746-1360724d2ac7" /><br>
 Microsoft Edge:<br>
 <img width="476" height="508,5" alt="image" src="https://github.com/user-attachments/assets/b41a4624-5e1f-44af-bbbf-9099424a632b" /><br>


**Durum :** Başarılı


## GIRIS-03: Username ve password boşken giriş yapılamaması

**1. Ön Koşul :** Kullanıcı https://www.saucedemo.com/ sitesine ulaşmış.<br>
<br>
**2. Testin Adımları :** <br>1. Username alanını ve password alanını boş bırakın.<br>2. Login butonuna tıklayın.<br>
<br>
**3. Testin Verisi :** - <br>
<br>
**4. Beklenen Sonuç :** Sisteme giriş yapmaz, "username is required" ve "password is required" uyarılarını verir.<br>
<br>
**5. Gerçekleşen Sonuç :**  <br>Brave:<br>
<img width="465,5" height="496" alt="image" src="https://github.com/user-attachments/assets/1c2e72b8-f19c-460d-8968-6f796b8b2a02" /><br>
 Firefox:<br>
 <img width="483,5" height="505" alt="image" src="https://github.com/user-attachments/assets/c8fa7d05-aa71-46df-9de9-bf86848fbf54" /><br>
 Microsoft Edge:<br>
 <img width="478" height="503,5" alt="image" src="https://github.com/user-attachments/assets/192ce5e4-ccc4-49f6-92da-9f108aead8f1" /><br>


**6. Durum :** Başarılı


## GIRIS-04: Sistemde kayıtlı olmayan username ve password ile giriş yapılamaması

**1. Ön Koşul :** Kullanıcı https://www.saucedemo.com/ sitesine ulaşmış.<br>
<br>
**2. Testin Adımları :** <br>1. Usarname alanına "user11_33" yazın.<br>2. Password alanına "randomuser.55" yazın.<br>3. Login butonuna tıklayın.<br>
<br>
**3. Testin Verisi :** Username: user11_33 , Password: randomuser.55
<br>
**4. Beklenen Sonuç :** Sisteme giriş yapmaz, Kullanıcı adı ve şifrenin hatalı olduğuna dair bir uyarı mesajı gözükür.
<br>
**5. Gerçekleşen Sonuç :**   <br>Brave:<br>
<img width="466" height="496" alt="image" src="https://github.com/user-attachments/assets/cb37c195-05c9-4da4-ab79-2ea94bc3e98e" /><br>
 Firefox:<br>
 <img width="485,5" height="505" alt="image" src="https://github.com/user-attachments/assets/ff846385-d1b4-41d7-b35f-03a3220b6945" /><br>
 Microsoft Edge:<br>
 <img width="475,5" height="505" alt="image" src="https://github.com/user-attachments/assets/3f90c040-6116-4a89-97ce-0c03bbc2f700" /><br>


**6. Durum :** Başarılı

## GIRIS-05: Geçerli username ve geçersiz password ile giriş yapılamaması

**1. Ön Koşul :** Kullanıcı https://www.saucedemo.com/ sitesine ulaşmış.<br>
<br>
**2. Testin Adımları :** <br>1. Username alanına "standard_user" yazın.<br>2. Password alanına "matrix.05" yazın.<br>3. Login butonuna tıklayın.<br>
<br>
**3. Testin Verisi :** Username: standar_user , Password: matrix.05
<br>
**4. Beklenen Sonuç :** Sisteme giriş yapmaz, şifrenin hatalı olduğunu söyleyen bir uyarı mesajı görünür.<br> 
<br>
**5. Gerçekleşen Sonuç :**  <br>Brave:<br>
<img width="471" height="496" alt="image" src="https://github.com/user-attachments/assets/e551867d-1235-4c48-bc5f-be61557c58b8" /><br>
Firefox:<br>
<img width="485,5" height="503,5" alt="image" src="https://github.com/user-attachments/assets/09f417f4-99c0-4049-85d6-0759eba7e970" /><br>
Microsoft Edge:<br>
<img width="478,5" height="508,5" alt="image" src="https://github.com/user-attachments/assets/bad1aa56-737b-4cbe-8d38-ad8a28935077" /><br>


**6. Durum :** Başarılı


## GIRIS-06: Geçersiz username ve geçerli password ile  giriş yapılamaması

**1. Ön Koşul :**  Kullanıcı https://www.saucedemo.com/ sitesine ulaşmış.<br>
<br>
**2. Testin Adımları :** <br>1. Username alanına "mouse12" yazın.<br>2. Password alanına "secret_sauce" yazın.<br>3. Login butonuna tıklayın.
<br>
**3. Testin Verisi :** Username: mouse12 , Password: secret_sauce
<br>
**4. Beklenen Sonuç :** Sisteme giriş yapılmaz, kullanıcı adıyla şifrenin eşleşemediğini söyleyen bir uyarı mesajı verir.<br> 
<br>
**5. Gerçekleşen Sonuç :** <br>Brave:<br>
<img width="465" height="493" alt="image" src="https://github.com/user-attachments/assets/a679bcdc-d15b-4d64-8e04-18936ddc2886" /><br>
Firefox:<br>
<img width="486" height="503" alt="image" src="https://github.com/user-attachments/assets/92351670-72fb-4bf8-a1a4-7dce8a1680b0" /><br>
Microsoft Edge:<br>
<img width="473,5" height="506" alt="image" src="https://github.com/user-attachments/assets/e6a63c5f-c804-471f-825f-797f4fb490a5" /><br>

**6. Durum :** Başarılı


## GIRIS-07: standard_user ve geçerli password ile başarılı giriş

**1. Ön Koşul :** Kullanıcı https://www.saucedemo.com/ sitesine ulaşmış.<br>
<br>
**2. Testin Adımları :** <br>1. Username alanına "standard_user" yazın.<br>2. Password alanına "secret_sauce" yazın.<br>3. Login butonuna tıklayın.<br>
<br>
**3. Testin Verisi :** Username: standard_user  , password: secret_sauce
<br>
**4. Beklenen Sonuç :** Sisteme giriş yapılır ve ana sayfa(Products sayfası) açılır.
<br>
**5. Gerçekleşen Sonuç :** <br>Brave:<br> 
<img width="468" height="496" alt="image" src="https://github.com/user-attachments/assets/268ff72b-0869-44c9-b92e-2f4f8ea0c671" /><br>
Firefox:<br>
<img width="485,5" height="498,5" alt="image" src="https://github.com/user-attachments/assets/46bc9c1d-62d4-44f7-bffb-b25431265546" /><br>
Microsoft Edge:<br>
<img width="477,5" height="503,5" alt="image" src="https://github.com/user-attachments/assets/3452cbf8-d58a-4bd1-b66f-f677f2416061" /><br>


**6. Durum :** Başarılı



## GIRIS-08: locked_out_user ve geçerli password ile girişin engellenmesi

**1. Ön Koşul :** Kullanıcı https://www.saucedemo.com/ sitesine ulaşmış.<br>
<br>
**2. Testin Adımları:** <br>1. Username alanına "locked_out_user" yazın.<br>2. Password alanına "secret_sauce" yazın.<br>3. Login butonuna tıklayın.<br>
<br>
**3. Testin Verisi :**  Username: locked_out_user , Password: secret_sauce 
<br>
**4. Beklenen Sonuç:** Sisteme giriş yapmaz, bu kullanıcının erişiminin engellendiğini söyleyen bir uyarı mesajı verir.<br>
<br>
**5. Gerçekleşen Sonuç :**  <br>Brave:<br>
<img width="473,5" height="495,5" alt="image" src="https://github.com/user-attachments/assets/eeeafe0d-5059-47d8-a843-c96bcb146773" />
<br>
Firefox:<br>
<img width="486" height="501" alt="image" src="https://github.com/user-attachments/assets/85dbe108-c519-4b34-b1cf-0b4043c73b8b" /><br>
Microsoft Edge:<br>
<img width="477,5" height="506" alt="image" src="https://github.com/user-attachments/assets/7b598adb-e9a8-4fc5-8dbf-30760ffafb3d" /><br>

**6. Durum :** Başarılı 


## GIRIS-09: problem_user ve geçerli password ile başarılı giriş

**1. Ön Koşul :** Kullanıcı https://www.saucedemo.com/ sitesine ulaşmış.<br>
<br>
**2. Testin Adımları:**<br> 1. Username alanına "problem_user yazın.<br>2. Password alanına "secret_sauce" yazın.<br>3. Login butonuna tıklayın.<br>
<br>
**3. Testin Verisi:** Kullanıcı adı: problem_user   ,  Password: secret_sauce<br>
<br>
**4. Beklenen Sonuç:** Kullanıcı sisteme giriş yapar, "Product" ana sayfası açılır.
<br>
**5. Gerçekleşen Sonuç:** <br>Brave:<br>
<img width="473" height="503,5" alt="image" src="https://github.com/user-attachments/assets/97c0e2dc-3250-4127-8440-2fdaa1e31aa9" /><br>
Firefox:<br>
<img width="481" height="503,5" alt="image" src="https://github.com/user-attachments/assets/465f81e1-bd9c-4007-8a0c-4e7db4947cd3" /><br>
Microsoft Edge:<br>
<img width="473,5" height="507,5" alt="image" src="https://github.com/user-attachments/assets/e4554c90-0bf1-4c2d-a5ed-f0fec8bccd89" /><br>

**6. Durum:** Başarılı


## GIRIS-10: performance_glitch_user ve geçerli password ile başarılı giriş

**1. Ön Koşul :** Kullanıcı https://www.saucedemo.com/ sitesine ulaşmış.<br>
<br>
**2. Testin Adımları:** <br> 1. Username alanına "performance_glitch_user" yazın.<br>2. Password alanına "secret_sauce" yazın.<br>3. Login butonuna tıklayın.<br>
<br>
**3. Testin Verisi:** Username: performance_glitch_user , Password: secret_sauce
<br>
**4. Beklenen Sonuç:** Kullanıcı sisteme giriş yapar, "Product" ana sayfası açılır.
<br>
**5. Gerçekleşen Sonuç:** <br>Brave:<br>
<img width="468,5" height="507,5" alt="image" src="https://github.com/user-attachments/assets/98356215-24a7-4dbd-87c1-40c0912f321d" /><br>
Firefox:<br>
<img width="481" height="506" alt="image" src="https://github.com/user-attachments/assets/ddef19dc-21fa-4ec6-a95d-d615b6ed0215" /><br>
Microsoft Edge:<br>
<img width="473" height="503,5" alt="image" src="https://github.com/user-attachments/assets/71b0d5ce-4095-4f2f-a4e0-943001cbc2d6" /><br>

**6. Durum:** Başarılı



## GIRIS-11: error_user ve geçerli password ile başarılı giriş

**1. Ön Koşul :** Kullanıcı https://www.saucedemo.com/ sitesine ulaşmış.<br>
<br>
**2. Testin Adımları:** <br> 1. Username alanına "error_user" yazın.<br>2. Password alanına "secret_sauce" yazın.<br>3. Login butonuna tıklayın.<br>
<br>
**3. Testin Verisi:** Username: error_user , Password: secret_sauce
<br>
**4. Beklenen Sonuç:** Kullanıcı sisteme giriş yapar, "Product" ana sayfası açılır.
<br>
**5. Gerçekleşen Sonuç:** <br>Brave:<br>
<img width="470,5" height="506" alt="image" src="https://github.com/user-attachments/assets/bc35e7be-fdb8-496a-b34c-702360e6eeb5" /><br>
Firefox:<br>
<img width="483,5" height="506" alt="image" src="https://github.com/user-attachments/assets/6864b09b-7c30-4b95-93e0-a8100917faa1" /><br>
 Microsoft Edge:<br>
 <img width="476" height="505" alt="image" src="https://github.com/user-attachments/assets/b505384e-c54e-42b2-9b80-71d8eff4fae9" /><br>

**6. Durum:** Başarılı


## GIRIS-12: visual_user ve geçerli password ile başarılı giriş

**1. Ön Koşul :** Kullanıcı https://www.saucedemo.com/ sitesine ulaşmış.<br>
<br>
**2. Testin Adımmları:** 1. Username alanına "visual_user" yazın.<br>2. Password alanına "secret_sauce" yazın.<br>3. Login butonuna tıklayın.<br>
<br>
**3. Testin Verisi:** Username: visual_user , Password: secret_sauce
<br>
**4. Beklenen Sonuç:** Kullanıcı sisteme giriş yapar, "Product" ana sayfası açılır.
<br>
**5. Gerçekleşen Sonuç:** <br> Brave:<br>
<img width="470" height="506" alt="image" src="https://github.com/user-attachments/assets/0e464762-d451-4c64-a03a-fe78d372f057" /><br>
Firefox:<br>
<img width="482,5" height="508,5" alt="image" src="https://github.com/user-attachments/assets/ebaea670-d670-480b-b8f8-014c998b8b85" /><br>
 Microsoft Edge:<br>
 <img width="478,5" height="510" alt="image" src="https://github.com/user-attachments/assets/5631ca9d-dd3f-44a8-b61c-f1dcee6f3d24" /><br>


**6. Durum :** Başarılı
