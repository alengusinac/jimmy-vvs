<script setup></script>

<template>
  <footer class="footer" aria-labelledby="footer-heading">
    <div class="container footer__inner">
      <div class="footer__top">
        <a class="footer__brand" href="#hem" id="footer-heading">JTB VVS</a>
        <p class="footer__tagline">
          Litet team, stort ansvar – vi levererar VVS-lösningar du kan lita på.
        </p>
      </div>

      <div class="footer__grid">
        <section class="footer__col" aria-label="Om JTB VVS">
          <h3 class="footer__title">Om oss</h3>
          <p class="footer__text">
            Pålitliga installationer och tydlig kommunikation i varje projekt.
          </p>
          <p class="footer__links">
            <a href="https://jtbvvs.se/gdpr/">GDPR</a>
            <span aria-hidden="true">·</span>
            <a href="https://jtbvvs.se/villkor/">Villkor</a>
          </p>
        </section>

        <nav class="footer__col" aria-label="Sidnavigering">
          <h3 class="footer__title">Navigering</h3>
          <ul class="footer__nav">
            <li><a href="#hem">Hem</a></li>
            <li><a href="#Om-oss">Om oss</a></li>
            <li><a href="#Tjänster">Tjänster</a></li>
            <li><a href="#kontakt">Kontakt</a></li>
          </ul>
        </nav>

        <section class="footer__col" aria-label="Kontaktinformation">
          <h3 class="footer__title">Kontakt</h3>
          <p class="footer__text">
            <strong>E-post:</strong>
            <a href="mailto:jtbvvs@gmail.com">jtbvvs@gmail.com</a>
          </p>
          <p class="footer__text">
            <strong>Telefon:</strong>
            <a href="tel:+46763937270">+46 76-393 72 70</a>
          </p>
        </section>
      </div>

      <div class="footer__bottom" aria-label="Upphovsrätt">
        <p class="footer__fine">
          ©2025 JTB VVS AB. All Rights Reserved. Designed by
          <a href="https://www.stortochsmatt.se/">Stort &amp; Smått</a>
        </p>
      </div>
    </div>
  </footer>
</template>

<style scoped>
.footer {
  background: #061a45;
  color: rgba(255, 255, 255, 0.92);
  padding: 56px 0 28px;
}

.footer__brand {
  display: inline-flex;
  font-family: var(--font-heading);
  font-size: 1.7rem;
  font-weight: 800;
  letter-spacing: -0.02em;
  color: #fff;
  text-decoration: none;
}

.footer__brand:hover {
  text-decoration: none;
}

.footer__tagline {
  margin-top: 10px;
  color: rgba(255, 255, 255, 0.72);
  max-width: 44rem;
}

.footer__grid {
  display: grid;
  grid-template-columns: 1.4fr 1fr 1fr;
  gap: 22px;
  margin-top: 26px;
  padding-top: 26px;
  border-top: 1px solid rgba(255, 255, 255, 0.12);
}

.footer__title {
  font-size: 1.05rem;
  font-weight: 800;
  color: #fff;
  margin-bottom: 10px;
}

.footer__text {
  margin: 0;
  color: rgba(255, 255, 255, 0.72);
}

.footer__text strong {
  color: rgba(255, 255, 255, 0.92);
}

.footer a {
  color: rgba(255, 255, 255, 0.9);
  text-decoration: none;
}

.footer a:hover {
  text-decoration: underline;
  text-underline-offset: 0.2em;
}

.footer__links {
  margin-top: 12px;
  display: flex;
  gap: 10px;
  align-items: center;
  color: rgba(255, 255, 255, 0.65);
}

.footer__nav {
  list-style: none;
  padding: 0;
  margin: 0;
  display: grid;
  gap: 10px;
}

.footer__bottom {
  margin-top: 26px;
  padding-top: 18px;
  border-top: 1px solid rgba(255, 255, 255, 0.12);
}

.footer__fine {
  margin: 0;
  font-size: 0.92rem;
  color: rgba(255, 255, 255, 0.68);
}

@media (max-width: 980px) {
  .footer__grid {
    grid-template-columns: 1fr;
  }
}
</style>
