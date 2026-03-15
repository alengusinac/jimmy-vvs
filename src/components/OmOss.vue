<script setup></script>

<template>
  <section id="Om-oss" class="about" aria-labelledby="about-heading">
    <div class="section">
      <div class="container grid-2 about__intro">
        <div class="about__imageWrap">
          <img
            class="about__image"
            src="/vvs-1-compressed.webp"
            alt="Plumbing och ritningar i ett byggprojekt"
            loading="lazy"
            width="556"
            height="371"
          />
        </div>

        <div class="stack">
          <p class="eyebrow">Om oss</p>
          <h2 id="about-heading">Ett litet VVS-företag med stort engagemang</h2>
          <p class="lead">
            JTB VVS är ett dedikerat tvåmannateam med över 20 års erfarenhet inom
            VVS för nyproduktion och mindre entreprenader. Vi fokuserar på
            kvalitet, pålitlighet och god kommunikation i varje projekt, oavsett
            storlek.
          </p>
          <p>
            Vi arbetar nära våra kunder för att leverera skräddarsydda lösningar
            som håller över tid. Med bas i vårt hemmakontor och ett nytt lager,
            är vi redo att ta oss an nästa projekt tillsammans med dig.
          </p>
        </div>
      </div>
    </div>

    <div class="section section--soft2 about__why">
      <div class="container grid-2 about__whyInner" aria-labelledby="why-heading">
        <div class="stack">
          <p class="eyebrow">Varför välja oss</p>
          <h2 id="why-heading">En pålitlig VVS-partner för långsiktiga projekt</h2>
          <p class="lead">
            Att välja rätt VVS-leverantör är avgörande för ett lyckat byggprojekt.
            På JTB VVS kombinerar vi erfarenhet, flexibilitet och kvalitet i
            varje uppdrag.
          </p>

          <div class="about__reasons">
            <section class="card card--pad about__reason">
              <h3 class="about__reasonTitle">Personlig service</h3>
              <p>
                Som ett litet team ger vi varje kund vår fulla uppmärksamhet. Du
                har alltid direktkontakt med oss som utför arbetet.
              </p>
            </section>

            <section class="card card--pad about__reason">
              <h3 class="about__reasonTitle">Flexibla lösningar</h3>
              <p>
                Vi anpassar oss efter ditt projekt och hittar praktiska lösningar
                som fungerar i verkligheten.
              </p>
            </section>

            <section class="card card--pad about__reason">
              <h3 class="about__reasonTitle">Beprövad erfarenhet</h3>
              <p>
                Vi levererar lösningar som följer branschregler och håller över
                tid.
              </p>
            </section>
          </div>
        </div>

        <div class="about__imageWrap about__imageWrap--tall">
          <img
            class="about__image"
            src="/vvs-2-compressed.webp"
            alt="VVS-arbete vid ett handfat"
            loading="lazy"
            width="556"
            height="368"
          />
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.about__intro {
  align-items: center;
}

.about__imageWrap {
  border-radius: var(--radius-lg);
  overflow: hidden;
  box-shadow: var(--shadow-md);
  border: 1px solid rgba(0, 0, 0, 0.06);
}

.about__imageWrap--tall {
  height: 100%;
}

.about__image {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.about__reasons {
  display: grid;
  gap: 14px;
  margin-top: 12px;
}

.about__reasonTitle {
  font-size: 1.12rem;
}

.about__reason :deep(p) {
  margin-top: 10px;
}
</style>
