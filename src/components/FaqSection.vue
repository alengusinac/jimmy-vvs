<script setup></script>

<template>
  <section class="section faq" aria-labelledby="faq-heading">
    <div class="container grid-2 faq__inner">
      <div class="stack">
        <p class="eyebrow">Vanliga frågor</p>
        <h2 id="faq-heading">Allt du behöver veta</h2>

        <div class="faq__items">
          <details class="faq__item" open>
            <summary class="faq__summary">
              Arbetar ni endast med nyproduktion?
            </summary>
            <div class="faq__content">
              <p>
                Nej, vi erbjuder även tjänster för mindre entreprenader,
                renoveringar och anpassade lösningar för både privatpersoner och
                företag.
              </p>
            </div>
          </details>

          <details class="faq__item">
            <summary class="faq__summary">Har ni behörighet för VVS-installationer?</summary>
            <div class="faq__content">
              <p>
                Ja, vi har rätt kompetens och följer alltid branschregler och
                svenska standarder för VVS-arbeten.
              </p>
            </div>
          </details>

          <details class="faq__item">
            <summary class="faq__summary">Hur snabbt kan ni påbörja ett projekt?</summary>
            <div class="faq__content">
              <p>
                Det beror på projektets omfattning och vår nuvarande beläggning.
                Kontakta oss så hittar vi en tid som passar båda parter.
              </p>
            </div>
          </details>

          <details class="faq__item">
            <summary class="faq__summary">Vad kostar era tjänster?</summary>
            <div class="faq__content">
              <p>
                Vi lämnar alltid en kostnadsfri och tydlig offert baserad på
                projektets specifika behov. Inga dolda avgifter.
              </p>
            </div>
          </details>

          <details class="faq__item">
            <summary class="faq__summary">
              Kan ni samarbeta med andra entreprenörer i ett byggprojekt?
            </summary>
            <div class="faq__content">
              <p>
                Absolut. Vi har vana av att arbeta tillsammans med byggfirmor,
                elektriker och andra aktörer i större och mindre projekt.
              </p>
            </div>
          </details>
        </div>
      </div>

      <div class="faq__imageWrap">
        <img
          class="faq__image"
          src="/vvs-3-compressed.webp"
          alt="Nyinstallerade VVS-rör på en byggarbetsplats"
          loading="lazy"
        />
      </div>
    </div>
  </section>
</template>

<style scoped>
.faq__inner {
  align-items: start;
}

.faq__items {
  display: grid;
  gap: 12px;
  margin-top: 8px;
}

.faq__item {
  border-radius: var(--radius-md);
  border: 1px solid rgba(0, 0, 0, 0.08);
  background: rgba(255, 255, 255, 0.7);
  overflow: hidden;
}

.faq__summary {
  list-style: none;
  cursor: pointer;
  padding: 14px 16px;
  font-weight: 800;
  color: rgba(0, 0, 0, 0.78);
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 14px;
}

.faq__summary::-webkit-details-marker {
  display: none;
}

.faq__summary::after {
  content: "+";
  font-weight: 900;
  color: rgba(0, 35, 102, 0.7);
}

details[open] > .faq__summary::after {
  content: "–";
}

.faq__content {
  padding: 0 16px 16px;
}

.faq__content p {
  margin: 0;
}

.faq__imageWrap {
  border-radius: var(--radius-lg);
  overflow: hidden;
  box-shadow: var(--shadow-md);
  border: 1px solid rgba(0, 0, 0, 0.06);
  min-height: 340px;
}

.faq__image {
  width: 100%;
  height: 100%;
  object-fit: cover;
}
</style>
