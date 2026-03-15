<script setup></script>

<template>
  <section
    class="section section--soft2 testimonials"
    aria-labelledby="testimonials-heading"
  >
    <div class="container">
      <header class="testimonials__header">
        <p class="eyebrow">Vad våra kunder säger</p>
        <h2 id="testimonials-heading">
          Pålitliga samarbeten som gör skillnad i varje projekt
        </h2>
        <p class="lead">Vi bygger förtroende genom tydlighet, kvalitet och tempo.</p>
      </header>

      <div class="testimonials__grid">
        <article class="card card--pad testimonials__card">
          <blockquote class="testimonials__quote">
            <p>
              JTB VVS levererade precis vad vi behövde – professionellt utfört
              arbete, tydlig kommunikation och punktlighet.
            </p>
            <footer class="testimonials__by">Erik, kund</footer>
          </blockquote>
        </article>

        <article class="card card--pad testimonials__card">
          <blockquote class="testimonials__quote">
            <p>
              Vi har anlitat JTB VVS för flera mindre entreprenader och är alltid
              nöjda med resultatet. Ett tryggt val för alla byggprojekt.
            </p>
            <footer class="testimonials__by">Lars, kund</footer>
          </blockquote>
        </article>

        <article class="card card--pad testimonials__card">
          <blockquote class="testimonials__quote">
            <p>
              Det märks att de bryr sig om detaljerna. Samarbetet var smidigt och
              slutresultatet höll hög standard.
            </p>
            <footer class="testimonials__by">Henrik, kund</footer>
          </blockquote>
        </article>
      </div>
    </div>
  </section>
</template>

<style scoped>
.testimonials__header {
  max-width: 58rem;
}

.testimonials__header :deep(p) {
  margin-top: 14px;
}

.testimonials__grid {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 18px;
  margin-top: 28px;
}

.testimonials__card {
  position: relative;
}

.testimonials__card::before {
  content: "“";
  position: absolute;
  top: 14px;
  left: 16px;
  font-family: var(--font-heading);
  font-size: 3rem;
  color: rgba(0, 35, 102, 0.25);
  line-height: 1;
}

.testimonials__quote {
  margin: 0;
  padding-top: 14px;
}

.testimonials__quote p {
  margin: 0;
  color: rgba(0, 0, 0, 0.72);
}

.testimonials__by {
  margin-top: 14px;
  font-weight: 800;
  color: rgba(0, 0, 0, 0.7);
}

@media (max-width: 980px) {
  .testimonials__grid {
    grid-template-columns: 1fr;
  }
}
</style>
