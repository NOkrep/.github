# Katkıda bulunmak · Contributing

**Türkçe** · [English](#english)

NOkrep projelerine ilginiz için teşekkürler. Bir deponun kendi `CONTRIBUTING.md` dosyası varsa o geçerlidir; yoksa aşağıdakiler.

## Hata bildirmek

- İlgili deponun **Issues** bölümünde yeni bir kayıt açın. Tarayıcı ve sürümünü, ürün sürümünü, ne yaptığınızı, ne beklediğinizi ve ne olduğunu yazın.
- Ürünün kendi teşhis raporu varsa (FilmDeck'te **Teşhis Raporu**) ekleyin. Raporu göndermeden önce önizleyin.
- Kişisel bilgi, parola, tam adres veya özel bağlantı paylaşmayın.
- Güvenlik açıklarını Issues'a yazmayın; [SECURITY.md](SECURITY.md) dosyasına bakın.

## Değişiklik önermek

1. Büyük bir değişiklikten önce bir Issue açıp fikri konuşalım; aynı işi iki kişi yapmasın.
2. Depoyu fork edin, değişikliğinizi bir dalda yapın.
3. Deponun README'sindeki denetimleri çalıştırın (FilmDeck: `npm run check`).
4. Pull request açın; neyi neden değiştirdiğinizi ve nasıl denediğinizi yazın.

Pull request'ler, korunan `main` dalına CI geçtikten sonra birleştirilir.

## Lisans

Katkınız, katkı yaptığınız deponun lisansıyla dağıtılır (örneğin FilmDeck için GPL-3.0-or-later). Pull request açarak bunu kabul etmiş olursunuz. Başkasından aldığınız kodu eklerseniz kaynağını ve lisansını belirtin; lisansı depoyla uyumlu olmalı.

## Yapay zekâ yardımı

Biz de yapay zekâ desteğiyle geliştiriyoruz; bu araçlarla hazırlanmış katkılar da kabul edilir. Gönderdiğiniz değişikliği anladığınızdan ve denediğinizden emin olun; sorumluluk gönderen kişidedir.

---

## English

Thank you for your interest in NOkrep projects. If a repository has its own `CONTRIBUTING.md`, that file applies; otherwise the rules below do.

### Reporting a bug

- Open a new entry in the repository's **Issues** section. Include your browser and its version, the product version, what you did, what you expected and what happened.
- If the product has its own diagnostic report (in FilmDeck: **Diagnostic report**), attach it. Preview the report before you send it.
- Do not share personal information, passwords, full addresses or private links.
- Do not post security vulnerabilities in Issues; see [SECURITY.md](SECURITY.md#english).

### Proposing a change

1. Before a large change, open an Issue so we can discuss the idea first and avoid two people doing the same work.
2. Fork the repository and make your change on a branch.
3. Run the checks described in the repository's README (FilmDeck: `npm run check`).
4. Open a pull request explaining what you changed, why, and how you tested it.

Pull requests are merged into the protected `main` branch after CI passes.

### License

Your contribution is distributed under the license of the repository you contribute to (for example GPL-3.0-or-later for FilmDeck). By opening a pull request you agree to this. If you add code written by someone else, state its source and license; the license must be compatible with the repository's.

### AI assistance

We build with AI assistance ourselves, and contributions prepared with these tools are welcome. Make sure you understand and have tested the change you send; responsibility lies with the person who submits it.
