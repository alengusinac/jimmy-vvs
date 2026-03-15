<script setup></script>

<template>
  <section class="section cta" aria-labelledby="cta-heading">
    <div class="container cta__inner">
      <div class="stack">
        <p class="eyebrow cta__eyebrow">Få en offert</p>
        <h2 id="cta-heading">Få en kostnadsfri offert idag</h2>
        <p class="cta__lead">Kom igång med ditt projekt idag – varför vänta?</p>
      </div>

      <div class="cta__actions">
        <a class="btn btn--ghost cta__btn" href="#kontakt">Begär offert</a>
        <a class="btn btn--secondary cta__btn cta__btnSecondary" href="tel:+46763937270">
          Ring oss
        </a>
      </div>
    </div>
  </section>
</template>

<style scoped>
.cta {
  background: var(--color-accent);
  color: #fff;
}

.cta__inner {
  display: grid;
  grid-template-columns: 1.2fr 0.8fr;
  align-items: center;
  gap: 24px;
}

.cta__eyebrow {
  color: rgba(255, 255, 255, 0.86);
}

.cta__lead {
  color: rgba(255, 255, 255, 0.86);
}

.cta__actions {
  display: flex;
  flex-wrap: wrap;
  justify-content: flex-end;
  gap: 12px;
}

.cta__btnSecondary {
  color: #fff;
  border-color: rgba(255, 255, 255, 0.28);
}

.cta__btnSecondary:hover {
  background: rgba(255, 255, 255, 0.1);
}

@media (max-width: 980px) {
  .cta__inner {
    grid-template-columns: 1fr;
  }

  .cta__actions {
    justify-content: flex-start;
  }
}
</style>
