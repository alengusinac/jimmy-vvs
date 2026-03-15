<script setup>
import { onBeforeUnmount, onMounted, ref } from "vue";

const menuOpen = ref(false);

function closeMenu() {
  menuOpen.value = false;
}

function toggleMenu() {
  menuOpen.value = !menuOpen.value;
}

function onKeydown(e) {
  if (e.key === "Escape") closeMenu();
}

onMounted(() => window.addEventListener("keydown", onKeydown));
onBeforeUnmount(() => window.removeEventListener("keydown", onKeydown));
</script>

<template>
  <header class="site-header">
    <a class="skip-link" href="#content">Hoppa till innehåll</a>

    <div class="topbar">
      <div class="container topbar__inner">
        <a class="topbar__link" href="mailto:jtbvvs@gmail.com">jtbvvs@gmail.com</a>
        <span class="topbar__sep" aria-hidden="true">•</span>
        <p class="topbar__text">Skogsstigen 9 516 93 Rångedala</p>
      </div>
    </div>

    <div class="mainbar">
      <div class="container mainbar__inner">
        <a class="logo" href="#hem" aria-label="JTB VVS, start">
          <span class="logo__mark" aria-hidden="true">JTB</span>
          <span class="logo__text">VVS</span>
        </a>

        <nav
          id="mobile-nav"
          class="nav"
          :class="{ 'nav--open': menuOpen }"
          aria-label="Huvudmeny"
        >
          <ul class="nav__list">
            <li><a class="nav__link" href="#hem" @click="closeMenu">Hem</a></li>
            <li>
              <a class="nav__link" href="#Om-oss" @click="closeMenu">Om oss</a>
            </li>
            <li>
              <a class="nav__link" href="#Tjänster" @click="closeMenu">
                Tjänster
              </a>
            </li>
            <li>
              <a class="nav__link" href="#kontakt" @click="closeMenu">
                Kontakt
              </a>
            </li>
          </ul>
        </nav>

        <div class="actions">
          <a class="btn btn--primary actions__phone" href="tel:+46763937270">
            +46 76-393 72 70
          </a>

          <button
            class="hamburger"
            type="button"
            :aria-expanded="menuOpen ? 'true' : 'false'"
            aria-controls="mobile-nav"
            @click="toggleMenu"
          >
            <span class="hamburger__lines" aria-hidden="true"></span>
            <span class="hamburger__label">Meny</span>
          </button>
        </div>
      </div>
    </div>

    <div
      v-if="menuOpen"
      class="backdrop"
      aria-hidden="true"
      @click="closeMenu"
    ></div>
  </header>
</template>

<style scoped>
.site-header {
  position: sticky;
  top: 0;
  z-index: 50;
  background: rgba(255, 255, 255, 0.86);
  backdrop-filter: blur(10px);
  border-bottom: 1px solid rgba(0, 0, 0, 0.06);
}

.topbar {
  background: var(--color-accent);
  color: #fff;
  font-size: 0.9rem;
}

.topbar__inner {
  display: flex;
  align-items: center;
  gap: 12px;
  padding-block: 10px;
}

.topbar__link {
  color: #fff;
  font-weight: 700;
}

.topbar__link:hover {
  text-decoration: underline;
}

.topbar__text {
  margin: 0;
  color: rgba(255, 255, 255, 0.86);
}

.topbar__sep {
  opacity: 0.8;
}

.mainbar {
  background: transparent;
}

.mainbar__inner {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 18px;
  padding-block: 16px;
}

.logo {
  display: inline-flex;
  align-items: baseline;
  gap: 8px;
  font-family: var(--font-heading);
  font-weight: 800;
  letter-spacing: -0.02em;
  color: var(--color-text);
  text-decoration: none;
}

.logo:hover {
  text-decoration: none;
}

.logo__mark {
  color: var(--color-accent);
}

.nav {
  flex: 1;
  display: flex;
  justify-content: center;
}

.nav__list {
  display: flex;
  align-items: center;
  gap: 10px;
  list-style: none;
  padding: 0;
  margin: 0;
}

.nav__link {
  display: inline-flex;
  padding: 10px 12px;
  border-radius: 999px;
  font-weight: 700;
  color: rgba(0, 0, 0, 0.82);
  text-decoration: none;
}

.nav__link:hover {
  text-decoration: none;
  background: rgba(0, 35, 102, 0.06);
  color: var(--color-accent);
}

.actions {
  display: flex;
  align-items: center;
  gap: 10px;
}

.actions__phone {
  white-space: nowrap;
}

.hamburger {
  display: none;
  align-items: center;
  gap: 10px;
  border-radius: 999px;
  padding: 10px 12px;
  border: 1px solid rgba(0, 0, 0, 0.12);
  background: rgba(255, 255, 255, 0.75);
  font: inherit;
  cursor: pointer;
}

.hamburger__label {
  font-weight: 800;
  color: rgba(0, 0, 0, 0.76);
}

.hamburger__lines {
  width: 18px;
  height: 12px;
  position: relative;
  display: inline-block;
}

.hamburger__lines::before,
.hamburger__lines::after {
  content: "";
  position: absolute;
  left: 0;
  right: 0;
  height: 2px;
  background: rgba(0, 0, 0, 0.78);
  border-radius: 2px;
}

.hamburger__lines::before {
  top: 1px;
}

.hamburger__lines::after {
  bottom: 1px;
}

.backdrop {
  position: fixed;
  inset: 0;
  background: rgba(0, 0, 0, 0.38);
}

@media (max-width: 920px) {
  .nav {
    position: fixed;
    top: 0;
    right: 0;
    height: 100%;
    width: min(360px, 92vw);
    background: #fff;
    justify-content: flex-start;
    padding: 88px 18px 18px;
    transform: translateX(110%);
    transition: transform 200ms ease;
    box-shadow: var(--shadow-lg);
    z-index: 60;
  }

  .nav--open {
    transform: translateX(0);
  }

  .nav__list {
    flex-direction: column;
    align-items: stretch;
    width: 100%;
  }

  .nav__link {
    padding: 14px 12px;
  }

  .actions__phone {
    display: none;
  }

  .hamburger {
    display: inline-flex;
  }

  .topbar__sep,
  .topbar__text {
    display: none;
  }
}
</style>

