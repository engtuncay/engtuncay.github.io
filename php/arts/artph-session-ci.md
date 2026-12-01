
# CodeIgniter'da Session Kullanımı

## 1. Session Kütüphanesini Yükleme

CodeIgniter 4'te session otomatik yüklenir. CI3'te manuel yüklemek gerekir:

```php
// CI3 - Manuel yükleme
$this->load->library('session');

// CI4 - Otomatik, direkt kullanabilirsin
$session = \Config\Services::session();
// veya controller'da:
$session = session();
```

---

## 2. Session Değişkeni Set Etme

```php
// Tekil değer
$this->session->set_userdata('kullanici_adi', 'ahmet'); // CI3
session()->set('kullanici_adi', 'ahmet');               // CI4

// Birden fazla değer (array ile)
$session_data = [
    'kullanici_id'  => 5,
    'kullanici_adi' => 'ahmet',
    'email'         => 'ahmet@example.com',
    'giris_yapildi' => true,
];

$this->session->set_userdata($session_data); // CI3
session()->set($session_data);              // CI4
```

---

## 3. Session Varlığını Kontrol Etme

```php
// CI3
if ($this->session->userdata('kullanici_adi')) {
    // session var
}

// CI4
if (session()->has('kullanici_adi')) {
    // session var
}

// Null kontrolü ile
if (session()->get('kullanici_adi') !== null) {
    // session var
}
```

---

## 4. Session Değerini Okuma (Tekrar Kullanma)

```php
// CI3
$kullanici_adi = $this->session->userdata('kullanici_adi');
$kullanici_id  = $this->session->userdata('kullanici_id');

// CI4
$kullanici_adi = session()->get('kullanici_adi');
$kullanici_id  = session('kullanici_id'); // kısayol

// Tüm session verilerini almak
$tum_veriler = session()->get(); // CI4
$tum_veriler = $this->session->all_userdata(); // CI3
```

---

## 5. Session Silme

```php
// Tekil silme
$this->session->unset_userdata('kullanici_adi'); // CI3
session()->remove('kullanici_adi');              // CI4

// Tüm session'ı yok etme (çıkış yaparken)
$this->session->sess_destroy(); // CI3
session()->destroy();           // CI4
```

---

## 6. Flashdata (Tek Kullanımlık Session)

Genellikle form mesajları için kullanılır — bir sonraki request'te otomatik silinir:

```php
// Set et
session()->setFlashdata('mesaj', 'Giriş başarılı!'); // CI4
$this->session->set_flashdata('mesaj', 'Giriş başarılı!'); // CI3

// Oku (bir kez okunabilir, sonra silinir)
$mesaj = session()->getFlashdata('mesaj'); // CI4
$mesaj = $this->session->flashdata('mesaj'); // CI3
```

---

## 7. Pratik Örnek — Giriş Kontrolü

```php
// Controller
public function giris_yap()
{
    $session_data = [
        'kullanici_id'  => $kullanici->id,
        'kullanici_adi' => $kullanici->adi,
        'giris_yapildi' => true,
    ];
    session()->set($session_data);
    return redirect()->to('/dashboard');
}

public function dashboard()
{
    // Giriş kontrolü
    if (!session()->get('giris_yapildi')) {
        return redirect()->to('/giris');
    }

    $data['kullanici'] = session()->get('kullanici_adi');
    return view('dashboard', $data);
}

public function cikis()
{
    session()->destroy();
    return redirect()->to('/giris');
}
```

---

## Özet Tablosu

| İşlem | CI3 | CI4 |
|---|---|---|
| Set | `set_userdata('key', 'val')` | `session()->set('key', 'val')` |
| Oku | `userdata('key')` | `session()->get('key')` |
| Varlık kontrolü | `userdata('key') != null` | `session()->has('key')` |
| Sil | `unset_userdata('key')` | `session()->remove('key')` |
| Yok et | `sess_destroy()` | `session()->destroy()` |

> **Not:** CI4 kullanıyorsan `session()` global helper fonksiyonu her yerde (controller, view, model) direkt kullanılabilir, kütüphane yüklemeye gerek yok.