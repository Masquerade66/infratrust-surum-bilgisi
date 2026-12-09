# infratrust-surum-bilgisi

InfraTrust'ın sürüm takibi için herkese açık sürüm listesi. Uygulama her açılışta ve günde bir
`surumler.yaml` dosyasını indirir; destek bitişi ve son sürüm bilgisini endoflife.date'ten, güvenlik açıklarını
NVD ve CISA'dan kendisi alır. Bu dosya yalnız internetten makinece okunamayan bilgiyi taşır:

- **Yama gerektiren kritik hatalar** (`kritik_hatalar`): üreticinin duyurduğu ve "şu sürüme geçin" dediği hatalar.
- **Storage ve yönetim kartı sürümleri** (`urunler`: `storwize`, `msa`, `ilo*`, `idrac*`) ile elle derlenmiş açık
  kayıtları (Veeam KB düzeltme sürümleri, VMware build numaraları).

**Bu depoya müşteri verisi asla girmez** (depo herkese açıktır): yalnız ürün, sürüm, açıklama ve kaynak bağlantısı.

## İmza

`surumler.yaml` yanındaki `surumler.yaml.sig` dosyası listenin Ed25519 imzasıdır. Uygulama imzası olmayan, imzası
tutmayan ya da elindekinden eski tarihli (`guncelleme`) bir listeyi **kullanmaz**. Listeyi her değiştirdiğinizde
yayımlamadan önce yeniden imzalayın (InfraTrust reposunda, yalnız satıcının bilgisayarında):

```
uv run python araclar/lisans.py liste-imzala surumler.yaml
```

Değişiklikte `guncelleme` tarihini de ilerletin. Satır sonu farkları (CRLF/LF) imzayı etkilemez.

## Şema

Uygulamadaki yerleşik `surumler.yaml` ile aynıdır; uygulamanın tanımadığı alanlar yok sayılır. Geçersiz kayıt
(yanlış tür, `https://` dışı bağlantı, 300 karakterden uzun açıklama) atlanır. Dosya 1 MB'ı geçmemeli ve YAML
alias/anchor içermemeli: metinlerde `*kelime` ya da `&kelime` biçimi bütün listenin reddedilmesine yol açar.

```yaml
guncelleme: 2026-12-09
kritik_hatalar:
  - id: VEEAM-HATA-1                 # tekil kimlik
    urun: veeam                      # veeam, esxi, vcenter, ilo5, idrac9, msa, storwize ...
    etkilenen_baslangic: "12.3.0"    # bu sürümden itibaren etkilenir
    duzeltilen_surum: "12.3.1"       # ya da duzeltilen_build: 24585383 (ESXi/vCenter)
    aciklama: "Yedek zinciri bozulabiliyor"   # kısa, Türkçe; raporda ve ekranda görünür
    kaynak: "https://www.veeam.com/kbXXXX"
    eklenme: 2026-12-09
urunler:
  msa:
    - {dal: "IN", eol: null, son_surum: "IN110R004", aciklar: []}
```
