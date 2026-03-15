<script setup></script>

<template>
  <section id="Tjänster" class="section services" aria-labelledby="services-heading">
    <div class="container">
      <header class="services__header">
        <p class="eyebrow">Våra tjänster</p>
        <h2 id="services-heading">
          Effektiva VVS-lösningar för nyproduktion och mindre entreprenader
        </h2>
        <p class="lead">
          Varje projekt är unikt. Vi hjälper dig att hitta rätt lösning för just
          dina behov, med fokus på hållbarhet, funktionalitet och långsiktig
          prestanda.
        </p>
      </header>

      <div class="services__grid">
        <article class="card card--pad services__card">
          <h3 class="services__title">VVS-installationer för nyproduktion</h3>
          <p>
            Vi erbjuder kompletta VVS-lösningar för nya byggprojekt – från
            planering till installation. Med noggrannhet och erfarenhet ser vi
            till att allt fungerar som det ska från början.
          </p>
          <p class="services__badge">⭐ 20 års erfarenhet</p>
        </article>

        <article class="card card--pad services__card">
          <h3 class="services__title">Mindre entreprenader</h3>
          <p>
            Vi samarbetar med företag och fastighetsägare för att utföra mindre
            VVS-arbeten med hög precision och minimal störning. Perfekt för
            renoveringar och tillbyggnader.
          </p>
        </article>

        <article class="card card--pad services__card">
          <h3 class="services__title">Rådgivning och anpassade lösningar</h3>
          <p>
            Vi hjälper dig att hitta rätt lösning för just dina behov, med fokus
            på hållbarhet, funktionalitet och långsiktig prestanda.
          </p>
        </article>

        <article class="card card--pad services__card">
          <h3 class="services__title">Installation av värmesystem</h3>
          <p>
            Vi installerar effektiva och energisnåla värmesystem anpassade för
            både bostäder och kommersiella fastigheter – alltid enligt gällande
            branschstandarder.
          </p>
        </article>

        <article class="card card--pad services__card">
          <h3 class="services__title">Renoveringar</h3>
          <p>
            Pålitliga VVS-lösningar för renoveringsprojekt. Vi erbjuder
            professionella VVS-tjänster för renoveringar av bostäder, badrum och
            kommersiella lokaler.
          </p>
        </article>
      </div>
    </div>
  </section>
</template>

<style scoped>
.services__header {
  max-width: 58rem;
}

.services__header :deep(p) {
  margin-top: 14px;
}

.services__grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 18px;
  margin-top: 28px;
}

.services__card {
  display: grid;
  gap: 12px;
}

.services__title {
  font-size: 1.2rem;
}

.services__badge {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  width: fit-content;
  padding: 8px 12px;
  border-radius: 999px;
  background: rgba(0, 35, 102, 0.06);
  border: 1px solid rgba(0, 35, 102, 0.12);
  color: rgba(0, 0, 0, 0.72);
  font-weight: 700;
  font-size: 0.9rem;
}
</style>
