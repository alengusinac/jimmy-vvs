<script setup></script>

<template>
  <div>
    <div class="flex header-banner">
      <a>jtbvvs@gmail.com</a>
      <p>Skogsstigen 9, 516 93, Rångedala</p>
    </div>

    <header class="flex header">
      <a>JTBVVS</a>
      <ul class="flex">
        <li><a>Hem</a></li>
        <li><a>Om oss</a></li>
        <li><a>Tjänster</a></li>
        <li><a>Kontakt</a></li>
      </ul>
      <button>+46 76-393 72 70</button>
    </header>
  </div>
</template>

<style scoped>
a,
p {
  color: #fff;
}

.flex {
  display: flex;
  align-items: center;
}

.header-banner {
  gap: 20px;
  background-color: blue;
}

.header {
  height: 96;
  justify-content: space-between;
  border: 1px solid black;
  border-bottom-left-radius: 20px;
  border-bottom-right-radius: 20px;
  border-top: 0;

  a {
    color: black;
  }
}
</style>
