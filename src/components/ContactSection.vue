<script setup></script>

<template>
  <section id="kontakt" class="section contact" aria-labelledby="contact-heading">
    <div class="container">
      <header class="contact__header">
        <p class="eyebrow">Kontakta oss</p>
        <h2 id="contact-heading">
          Redo att diskutera ditt nästa projekt? Vi är bara ett samtal bort
        </h2>
        <p class="lead">
          Har du frågor, vill boka ett möte eller begära en offert? Tveka inte
          att höra av dig. Vi återkommer så snabbt vi kan.
        </p>
      </header>

      <div class="contact__quick">
        <article class="card card--pad contact__quickItem">
          <h3 class="contact__quickTitle">Telefon</h3>
          <p class="contact__quickValue">
            <a href="tel:+46763937270">+46 76-393 72 70</a>
          </p>
          <p>
            <a class="btn btn--secondary" href="tel:+46763937270">Ring oss</a>
          </p>
        </article>

        <article class="card card--pad contact__quickItem">
          <h3 class="contact__quickTitle">E-post</h3>
          <p class="contact__quickValue">
            <a href="mailto:jtbvvs@gmail.com">jtbvvs@gmail.com</a>
          </p>
          <p>
            <a class="btn btn--secondary" href="mailto:jtbvvs@gmail.com">
              Kontakta oss
            </a>
          </p>
        </article>

        <article class="card card--pad contact__quickItem">
          <h3 class="contact__quickTitle">Öppettider</h3>
          <p class="contact__quickValue">8:00 – 19:00</p>
          <p class="muted">Måndag–Fredag</p>
        </article>
      </div>

      <div class="contact__grid grid-2">
        <section
          class="card card--pad contact__form"
          aria-labelledby="contact-form-heading"
        >
          <header class="stack">
            <h3 id="contact-form-heading" class="contact__subheading">
              Skicka ett meddelande
            </h3>
            <p>
              Skriv några rader om projektet så återkommer vi med nästa steg.
            </p>
          </header>

          <form class="contact__formFields" aria-label="Kontaktformulär">
            <div class="field">
              <label for="contact-name">Namn</label>
              <input
                id="contact-name"
                name="name"
                type="text"
                autocomplete="name"
                placeholder="Namn"
              />
            </div>
            <div class="field">
              <label for="contact-email">E-post</label>
              <input
                id="contact-email"
                name="email"
                type="email"
                autocomplete="email"
                placeholder="E-post"
              />
            </div>
            <div class="field">
              <label for="contact-phone">Telefonnummer</label>
              <input
                id="contact-phone"
                name="phone"
                type="tel"
                autocomplete="tel"
                placeholder="Telefonnummer"
              />
            </div>
            <div class="field">
              <label for="contact-message">Meddelande</label>
              <textarea
                id="contact-message"
                name="message"
                rows="4"
                placeholder="Meddelande"
              ></textarea>
            </div>
            <button class="btn btn--primary contact__submit" type="submit">
              Skicka
            </button>
          </form>
        </section>

        <section class="card contact__map" aria-labelledby="map-heading">
          <header class="card--pad contact__mapHeader">
            <h3 id="map-heading" class="contact__subheading">Hitta oss här</h3>
            <p>Vårt huvudkontor och lager finns i Sverige.</p>
          </header>
          <div class="contact__mapFrame">
            <iframe
              title="Borås"
              loading="lazy"
              referrerpolicy="no-referrer-when-downgrade"
              src="https://maps.google.com/maps?q=Bor%C3%A5s&t=m&z=10&output=embed&iwloc=near"
            ></iframe>
          </div>
        </section>
      </div>
    </div>
  </section>
</template>

<style scoped>
.contact__header {
  max-width: 62rem;
}

.contact__header :deep(p) {
  margin-top: 14px;
}

.contact__quick {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 18px;
  margin-top: 28px;
}

.contact__quickItem {
  display: grid;
  gap: 10px;
  align-content: start;
}

.contact__quickTitle {
  font-size: 1.15rem;
}

.contact__quickValue {
  font-weight: 800;
  font-size: 1.05rem;
  color: rgba(0, 0, 0, 0.76);
}

.contact__grid {
  margin-top: 22px;
}

.contact__subheading {
  font-size: 1.35rem;
}

.contact__form {
  display: grid;
  gap: 18px;
}

.contact__formFields {
  display: grid;
  gap: 14px;
}

.contact__submit {
  width: 100%;
}

.contact__map {
  overflow: hidden;
  border-radius: var(--radius-lg);
}

.contact__mapHeader {
  border-bottom: 1px solid rgba(0, 0, 0, 0.06);
}

.contact__mapFrame {
  width: 100%;
  height: 100%;
  min-height: 420px;
}

.contact__mapFrame iframe {
  width: 100%;
  height: 100%;
  border: 0;
  display: block;
}

@media (max-width: 980px) {
  .contact__quick {
    grid-template-columns: 1fr;
  }
}
</style>
