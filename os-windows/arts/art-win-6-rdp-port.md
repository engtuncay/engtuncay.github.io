

# Sunucularınızda RDP ve SSH Port Güvenliği

Windows ve Linux sunucuları için güvenlik önerileri

Sunucularınızın güvenliğini artırmak ve internet üzerinden gerçekleştirilen otomatik tarama, parola deneme ve yetkisiz erişim girişimlerine karşı ek önlem almak amacıyla RDP ve SSH bağlantılarında kullanılan varsayılan portların değiştirilmesini tavsiye ediyoruz.

Windows sunucularda kullanılan 3389 numaralı RDP portu ve Linux sunucularda kullanılan 22 numaralı SSH portu, internet üzerindeki otomatik taramalarda sıklıkla hedef alınmaktadır.

Varsayılan portların değiştirilmesi, otomatik taramalardan kaynaklanan bazı istenmeyen bağlantı girişimlerini azaltabilir. Ancak bu işlem tek başına sunucu güvenliğini sağlamaz. Güçlü kimlik doğrulama ve erişim kısıtlamalarıyla birlikte uygulanmalıdır.

Önerilen Port Değişiklikleri

- Windows Uzak Masaüstü (RDP)	3389 → 45389
- Linux Secure Shell (SSH)	22 → 45222

Yukarıdaki port numaraları örnek olarak verilmiştir. Sunucunuzda kullanılmayan farklı bir port numarası da tercih edebilirsiniz.

01. Windows Sunucularında RDP Portu Değiştirme

Varsayılan port: 3389   |   Örnek yeni port: 45389

Adım 1 – Kayıt Defteri Düzenleyicisini Açın

- Windows + R tuşlarına basın.
- regedit yazıp Enter tuşuna basın.
- Aşağıdaki kayıt defteri dizinine gidin:
- HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\Terminal Server\WinStations\RDP-Tcp

Adım 2 – RDP Portunu Değiştirin

Sağ taraftaki PortNumber değerine çift tıklayın.
Decimal (Ondalık) seçeneğini işaretleyin.
3389 değerini 45389 olarak değiştirin.
Değişikliği kaydedin.
Adım 3 – Windows Güvenlik Duvarında Yeni Portu Açın

Windows Defender Güvenlik Duvarı → Gelişmiş Ayarlar bölümünü açın.
Gelen Kuralları → Yeni Kural → Bağlantı Noktası seçeneğini seçin.
TCP protokolünü seçerek 45389 portunu belirtin.
Bağlantıya izin ver seçeneğiyle kuralı kaydedin.
Ortamınızın ihtiyacına göre UDP 45389 için de kural oluşturun.
Adım 4 – Sunucuyu Yeniden Başlatın ve Bağlantıyı Test Edin

Değişikliklerin uygulanmasının ardından sunucuyu yeniden başlatın. Yeni port üzerinden bağlantı kurabildiğinizi doğruladıktan sonra eski 3389 portuna ait güvenlik duvarı kurallarını kaldırabilirsiniz.

Yeni RDP bağlantı adresi:

SUNUCU_IP_ADRESI:45389
1.  Linux Sunucularında SSH Portu Değiştirme
Varsayılan port: 22   |   Örnek yeni port: 45222
Adım 1 – SSH Yapılandırma Dosyasını Açın

SSH servisinin yapılandırma dosyası genellikle /etc/ssh/sshd_config konumundadır. Dosyayı root veya sudo yetkisiyle açın:

sudo nano /etc/ssh/sshd_config
Adım 2 – SSH Portunu Değiştirin

Dosya içerisindeki Port 22 satırını bulun. Satır yorum satırıysa başındaki # işaretini kaldırın ve aşağıdaki şekilde düzenleyin:

Port 45222
Birden fazla Port tanımı veya ek SSH yapılandırma dosyası bulunuyorsa etkin yapılandırmayı da kontrol edin.

Adım 3 – Güvenlik Duvarında Yeni Portu Açın

AlmaLinux / Rocky Linux / RHEL (firewalld):

sudo firewall-cmd --permanent --add-port=45222/tcp
sudo firewall-cmd --reload
Ubuntu / Debian (UFW):

sudo ufw allow 45222/tcp
UFW veya firewalld kullanmayan sistemlerde ilgili güvenlik duvarı yapılandırmasında TCP 45222 portuna izin verilmelidir. Bulut güvenlik duvarı veya sağlayıcı paneli üzerinden uygulanan ağ kurallarını da ayrıca kontrol edin.

Adım 4 – SELinux Kullanılan Sistemlerde Port İzni Verin

SELinux etkin olan AlmaLinux, Rocky Linux veya RHEL sistemlerinde yeni SSH portunun SSH servis etiketiyle tanımlanması gerekebilir:

sudo semanage port -a -t ssh_port_t -p tcp 45222
Port daha önce tanımlanmışsa -a yerine -m seçeneği kullanılabilir. semanage komutu sistemde yüklü değilse ilgili SELinux yönetim paketinin kurulması gerekir.

Adım 5 – Yapılandırmayı Kontrol Edin ve SSH Servisini Yeniden Yükleyin

Öncelikle SSH yapılandırmasını kontrol edin:

sudo sshd -t
Hata yoksa dağıtımınıza göre SSH servisini yeniden yükleyin:

# AlmaLinux / Rocky Linux / RHEL
sudo systemctl reload sshd

# Ubuntu / Debian
sudo systemctl reload ssh
Adım 6 – Yeni Port Üzerinden Bağlantıyı Test Edin

Mevcut SSH oturumunuzu kapatmadan yeni bir terminal açın ve bağlantıyı test edin:

ssh -p 45222 root@SUNUCU_IP_ADRESI
Yeni port üzerinden bağlantının başarılı olduğunu doğruladıktan sonra eski 22 numaralı portu güvenlik duvarından kaldırabilirsiniz.

Dikkat Edilmesi Gerekenler
01	Yeni portu güvenlik duvarında açmadan mevcut portu kapatmayın.
02	Yeni port üzerinden bağlantıyı ayrı bir oturumda mutlaka test edin.
03	İşlem öncesinde sağlayıcı panelinizden konsol erişiminizin bulunduğundan emin olun.
04	Mümkünse RDP ve SSH erişimini yalnızca güvendiğiniz IP adresleriyle sınırlandırın.
05	Güçlü ve benzersiz parolalar kullanın; hesap kilitleme politikalarını etkinleştirin.
06	Windows sistemlerde Network Level Authentication (NLA) özelliğini aktif tutun.
07	Linux sistemlerde mümkünse parola ile SSH girişini kapatıp SSH anahtarı kullanın.
08	Uygun sistemlerde VPN ve çok faktörlü kimlik doğrulama kullanın.
Önemli Hatırlatma: Port değiştirmek, güvenlik açısından tek başına yeterli değildir. Bu işlem yalnızca varsayılan portlara yönelik otomatik taramaları ve bazı istenmeyen bağlantı denemelerini azaltmaya yardımcı olur. Güvenliğin sağlanması için güncel yazılım kullanımı, erişim kısıtlamaları, güçlü kimlik doğrulama ve düzenli güvenlik kontrolleri de gereklidir.

Yanlış yapılandırma nedeniyle sunucunuza uzaktan erişiminizi kaybedebilirsiniz. Bu nedenle işlemleri dikkatli şekilde gerçekleştirmenizi ve mümkünse bakım penceresinde uygulamanızı öneriyoruz.

Sunucu güvenliğinin artırılması amacıyla gerekli önlemleri almanızı önemle rica ederiz. İşlem sırasında desteğe ihtiyaç duymanız halinde teknik destek ekibimizle iletişime geçebilirsiniz.

İletişim:
Hosting Dünyam Bilişim Teknolojileri
Telefon & WhatsApp: +90 (444) 25 24
Destek Merkezi: Destek Talebi Oluştur

Saygılarımızla,
Hosting Dünyam Bilişim Teknolojileri
Teknik Destek Ekibi