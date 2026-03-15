<script setup></script>

<template>
  <section class="section process" aria-labelledby="process-heading">
    <div class="container">
      <header class="process__header">
        <p class="eyebrow">Så går det till</p>
        <h2 id="process-heading">
          Steg-för-steg: Så samarbetar du med JTB VVS i ditt byggprojekt
        </h2>
        <p class="lead">
          Vi gör det enkelt att komma igång med ditt VVS-projekt. Vår process är
          tydlig, effektiv och anpassad för att möta dina specifika behov från
          första kontakt till slutfört arbete.
        </p>
      </header>

      <ol class="process__grid">
        <li class="card card--pad process__step">
          <span class="process__num" aria-hidden="true">01</span>
          <h3 class="process__title">Första kontakt</h3>
          <p>
            Du hör av dig till oss via telefon eller e-post. Vi går igenom dina
            behov och bokar ett första möte.
          </p>
        </li>

        <li class="card card--pad process__step">
          <span class="process__num" aria-hidden="true">02</span>
          <h3 class="process__title">Projektgenomgång och offert</h3>
          <p>
            Vi besöker arbetsplatsen vid behov, analyserar omfattningen och tar
            fram en tydlig offert utan dolda kostnader.
          </p>
        </li>

        <li class="card card--pad process__step">
          <span class="process__num" aria-hidden="true">03</span>
          <h3 class="process__title">Utförande av arbetet</h3>
          <p>
            När allt är godkänt sätter vi igång. Vi arbetar strukturerat och
            håller dig uppdaterad genom hela processen.
          </p>
        </li>

        <li class="card card--pad process__step">
          <span class="process__num" aria-hidden="true">04</span>
          <h3 class="process__title">Slutkontroll och uppföljning</h3>
          <p>
            När arbetet är klart går vi igenom resultatet tillsammans. Vi ser
            till att allt fungerar som det ska och finns tillgängliga om du har
            frågor efteråt.
          </p>
        </li>
      </ol>
    </div>
  </section>
</template>

<style scoped>
.process__header {
  max-width: 60rem;
}

.process__header :deep(p) {
  margin-top: 14px;
}

.process__grid {
  list-style: none;
  padding: 0;
  margin: 28px 0 0;
  display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  gap: 18px;
}

.process__step {
  display: grid;
  gap: 10px;
  align-content: start;
}

.process__num {
  font-family: var(--font-heading);
  font-weight: 800;
  font-size: 2rem;
  letter-spacing: -0.03em;
  color: rgba(0, 35, 102, 0.35);
}

.process__title {
  font-size: 1.2rem;
}

@media (max-width: 980px) {
  .process__grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }
}

@media (max-width: 720px) {
  .process__grid {
    grid-template-columns: 1fr;
  }
}
</style>
