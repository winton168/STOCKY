<template>
  <main class="landing">
    <h1>HealthTracker App</h1>
    <p>
      HealthTracker App helps you record your daily health information and follow your progress over
      time.
    </p>
  </main>
</template>

<style scoped>
.landing {
  /* span both columns of the #app grid defined in main.css */
  grid-column: 1 / -1;
  max-width: 40rem;
  margin: 0 auto;
  text-align: center;
}

h1 {
  margin-bottom: 1rem;
  font-size: 2.6rem;
  font-weight: 500;
  line-height: 1.2;
  color: var(--color-heading);
}

p {
  font-size: 1.2rem;
}
</style>
