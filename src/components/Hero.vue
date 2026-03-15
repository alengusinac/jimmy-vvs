<script setup></script>

<template>
  <main id="content">
    <section
      id="hem"
      class="section section--soft hero"
      aria-labelledby="hero-heading"
    >
      <div class="container grid-2 hero__inner">
        <div class="stack hero__copy">
          <h1 id="hero-heading">Din partner för VVS i byggprojekt</h1>
          <p class="lead">
            JTB VVS levererar pålitliga och effektiva VVS-installationer för
            nyproduktion och mindre entreprenader, med fokus på kvalitet, tydlig
            kommunikation och långsiktiga samarbeten.
          </p>

          <div class="btn-group">
            <a class="btn btn--primary" href="#Tjänster">Tjänster</a>
            <a class="btn btn--secondary" href="#Om-oss">Om oss</a>
          </div>

          <div class="hero__trust">
            <div class="hero__trustItem">
              <strong>20+ år</strong>
              <span>erfarenhet</span>
            </div>
            <div class="hero__trustItem">
              <strong>50+</strong>
              <span>projekt</span>
            </div>
            <div class="hero__trustItem">
              <strong>2</strong>
              <span>experter</span>
            </div>
          </div>
        </div>

        <form class="card card--pad hero__form" aria-label="Snabb kontakt">
          <h2 class="hero__formTitle">Kontakta oss</h2>
          <p class="hero__formLead">
            Berätta kort om projektet så återkommer vi så snabbt vi kan.
          </p>

          <div class="hero__fields">
            <div class="field">
              <label for="hero-name">Namn</label>
              <input
                id="hero-name"
                name="name"
                type="text"
                autocomplete="name"
                placeholder="Namn"
              />
            </div>

            <div class="field">
              <label for="hero-email">E-post</label>
              <input
                id="hero-email"
                name="email"
                type="email"
                autocomplete="email"
                placeholder="E-post"
              />
            </div>

            <div class="field">
              <label for="hero-phone">Telefon</label>
              <input
                id="hero-phone"
                name="phone"
                type="tel"
                autocomplete="tel"
                placeholder="Telefonnummer"
              />
            </div>

            <div class="field">
              <label for="hero-message">Meddelande</label>
              <input
                id="hero-message"
                name="message"
                type="text"
                placeholder="Meddelande"
              />
            </div>
          </div>

          <button class="btn btn--primary hero__submit" type="submit">
            Skicka
          </button>

          <p class="hero__formFine muted">
            Eller ring direkt:
            <a href="tel:+46763937270">+46 76-393 72 70</a>
          </p>
        </form>
      </div>
    </section>
  </main>
</template>

<style scoped>
.hero__inner {
  align-items: center;
}

.hero__copy {
  max-width: 42rem;
}

.hero__trust {
  display: flex;
  flex-wrap: wrap;
  gap: 14px;
  margin-top: 10px;
}

.hero__trustItem {
  display: grid;
  gap: 2px;
  padding: 12px 14px;
  border-radius: 16px;
  border: 1px solid rgba(0, 0, 0, 0.08);
  background: rgba(255, 255, 255, 0.6);
}

.hero__trustItem strong {
  font-family: var(--font-heading);
  font-size: 1.05rem;
  color: rgba(0, 0, 0, 0.84);
}

.hero__trustItem span {
  font-size: 0.9rem;
  color: var(--color-muted);
}

.hero__form {
  box-shadow: var(--shadow-lg);
}

.hero__formTitle {
  font-size: 1.6rem;
}

.hero__formLead {
  margin-top: 10px;
}

.hero__fields {
  display: grid;
  gap: 14px;
  margin-top: 18px;
}

.hero__submit {
  width: 100%;
  margin-top: 18px;
}

.hero__formFine {
  margin-top: 14px;
  font-size: 0.92rem;
}
</style>
