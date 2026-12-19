# Burst Super-Resolution (V1)

Tek bir yüksek çözünürlüklü referans fotoğraftan sentetik seri çekim (**burst**) üreterek, çoklu düşük çözünürlüklü ve gürültülü kareleri hizalayıp birleştiren (**Multi-Frame Super-Resolution & Denoising**) ilk sürüm projesi.

## Yöntem (V1 Pipeline)

1. **Sentetik Burst Üretimi (`sentetik_burst_uret`):**
   - Referans fotoğrafın boyutları `scale` çarpanının tam katına kırpılır.
   - Rastgele piksel altı / el titremesi kaymaları (`cv2.warpAffine`), çözünürlük düşürme (`cv2.INTER_AREA`) ve Gaussian sensör gürültüsü (`rng.normal`) ile çoklu düşük çözünürlüklü kareler üretilir.
2. **Baz Çizgisi (Baseline):**
   - Sadece ilk düşük çözünürlüklü kare `cv2.INTER_CUBIC` ile orijinal boyuta büyütülür ve PSNR ölçülür.
3. **Kare Hizalama (`cv2.phaseCorrelate`):**
   - Her karenin ilk kareye göre `(dx, dy)` kayması piksel altı (sub-pixel) hassasiyetle hesaplanır.
4. **Birleştirme (Shift-and-Add):**
   - Her kare hedef boyuta çıkarılır, bulunan kaymanın tersine (`-dx * scale, -dy * scale`) geri hizalanır ve karelerin ortalaması alınarak hem gürültü azaltılır hem de çözünürlük iyileştirilir.

## Sonuçlar (`scale=4`, `gurultu_std=30.0`, 12 Kare)

| Yöntem | PSNR (dB) | SSIM | Not |
| --- | ---: | ---: | --- |
| Tek Kare (Bicubic Baseline) | 21.03 dB | 0.4144 | Tek kare büyütme |
| V1 — Shift-and-Add | 29.08 dB | 0.8127 | Hizalama + ortalama (+8.05 dB) |
| V2 — Sade IBP (10 Tur) | 27.31 dB | 0.6981 | Gürültü büyütme (*noise amplification*) nedeniyle düştü |
| **V2 — Bilateral-Regularized IBP** | **29.43+ dB** | **0.8223+** | **Kenar koruyucu düzenleme ile en yüksek kalite** |

### Deney Notu (V2)
Yüksek gürültü (`gurultu_std=30.0`) altında sade IBP, küçük karelerdeki rastgele gürültüyü gerçek detay sanıp her iterasyonda güçlendirdiği için PSNR ve SSIM skorunu düşürmüştür (`29.08 → 27.31 dB`). Döngüye kenar koruyucu **Bilateral Regularization** (`cv2.bilateralFilter`) eklendiğinde gürültü bastırılmış ve hem PSNR hem SSIM her turda düzenli olarak V1'in üzerine çıkmıştır.

![Karşılaştırma Tablosu](ciktilar/karsilastirma_tablosu.png)

## Kurulum ve Çalıştırma

Proje bağımlılıkları `uv` ile yönetilir:

```powershell
cd super-res-v1
uv sync
```

Ardından `V1.ipynb` dosyasını `super-res-v1/.venv` kernel'i ile çalıştırabilirsiniz.

## Sonraki Hedefler (V2)

- Iterative Back-Projection (IBP) / keskinleştirme ile detay geri kazanımı
- SSIM metriği eklenmesi
- Gerçek çoklu çekim / Blender render kareleri ile test
