<template>
  <main class="countdown-page">
    <div class="stars-layer"></div>

    <section class="content" aria-labelledby="launch-title">
      <h1 id="launch-title">WE'RE LAUNCHING SOON</h1>

      <div class="timer" role="timer" aria-live="polite">
        <article class="time-unit">
          <div class="card" :aria-label="`${timeLeft.days} days left`">
            <span>{{ paddedTime.days }}</span>
          </div>
          <p>DAYS</p>
        </article>

        <article class="time-unit">
          <div class="card" :aria-label="`${timeLeft.hours} hours left`">
            <span>{{ paddedTime.hours }}</span>
          </div>
          <p>HOURS</p>
        </article>

        <article class="time-unit">
          <div class="card" :aria-label="`${timeLeft.minutes} minutes left`">
            <span>{{ paddedTime.minutes }}</span>
          </div>
          <p>MINUTES</p>
        </article>

        <article class="time-unit">
          <div class="card" :aria-label="`${timeLeft.seconds} seconds left`">
            <span>{{ paddedTime.seconds }}</span>
          </div>
          <p>SECONDS</p>
        </article>
      </div>
    </section>

    <footer class="social-footer" aria-label="Social links">
      <div class="hills-layer"></div>
      <nav class="social-links" aria-label="Social media">
        <a href="#" aria-label="Facebook">
          <img src="../images/icon-facebook.svg" alt="" aria-hidden="true" />
        </a>
        <a href="#" aria-label="Pinterest">
          <img src="../images/icon-pinterest.svg" alt="" aria-hidden="true" />
        </a>
        <a href="#" aria-label="Instagram">
          <img src="../images/icon-instagram.svg" alt="" aria-hidden="true" />
        </a>
      </nav>
    </footer>
  </main>
</template>

<script>
export default {
  name: 'App',
  data() {
    return {
      targetTime: Date.now() + 14 * 24 * 60 * 60 * 1000,
      timeLeft: {
        days: 0,
        hours: 0,
        minutes: 0,
        seconds: 0
      },
      intervalId: null
    }
  },
  computed: {
    paddedTime() {
      return {
        days: String(this.timeLeft.days).padStart(2, '0'),
        hours: String(this.timeLeft.hours).padStart(2, '0'),
        minutes: String(this.timeLeft.minutes).padStart(2, '0'),
        seconds: String(this.timeLeft.seconds).padStart(2, '0')
      }
    }
  },
  mounted() {
    this.updateCountdown()
    this.intervalId = setInterval(this.updateCountdown, 1000)
  },
  beforeUnmount() {
    clearInterval(this.intervalId)
  },
  methods: {
    updateCountdown() {
      const now = Date.now()
      const distance = Math.max(this.targetTime - now, 0)

      const days = Math.floor(distance / (1000 * 60 * 60 * 24))
      const hours = Math.floor((distance / (1000 * 60 * 60)) % 24)
      const minutes = Math.floor((distance / (1000 * 60)) % 60)
      const seconds = Math.floor((distance / 1000) % 60)

      this.timeLeft = {
        days,
        hours,
        minutes,
        seconds
      }

      if (distance === 0 && this.intervalId) {
        clearInterval(this.intervalId)
        this.intervalId = null
      }
    }
  }
}
</script>

<style>
@import url('https://fonts.googleapis.com/css2?family=Red+Hat+Text:wght@700&display=swap');

:root {
  --lavender: hsl(237, 18%, 59%);
  --pink: hsl(345, 95%, 68%);
  --white: hsl(0, 0%, 100%);
  --slate-700: hsl(236, 21%, 26%);
  --slate-800: hsl(235, 16%, 14%);
  --slate-900: hsl(234, 17%, 12%);
}

* {
  box-sizing: border-box;
}

html,
body,
#app {
  min-height: 100%;
}

body {
  margin: 0;
  font-family: 'Red Hat Text', sans-serif;
  background: var(--slate-900);
}

.countdown-page {
  position: relative;
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  overflow: hidden;
  background-color: var(--slate-900);
}

.stars-layer {
  position: absolute;
  inset: 0;
  background-image: url('../images/bg-stars.svg');
  background-size: cover;
  background-position: center;
  z-index: 0;
}

.content {
  position: relative;
  z-index: 2;
  width: min(90%, 760px);
  margin: 0 auto;
  padding-top: clamp(8rem, 12vw, 9.5rem);
  text-align: center;
}

h1 {
  margin: 0;
  color: var(--white);
  letter-spacing: 0.42rem;
  font-size: clamp(1.05rem, 1.4vw, 1.45rem);
}

.timer {
  margin-top: clamp(4.2rem, 9vw, 6.6rem);
  display: grid;
  grid-template-columns: repeat(4, minmax(64px, 1fr));
  gap: clamp(0.9rem, 2.5vw, 2rem);
}

.time-unit {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 1rem;
}

.card {
  position: relative;
  width: 100%;
  max-width: 150px;
  aspect-ratio: 1.4;
  display: grid;
  place-items: center;
  border-radius: 0.55rem;
  background: linear-gradient(
    to bottom,
    hsl(236, 21%, 24%) 0%,
    hsl(236, 21%, 24%) 50%,
    var(--slate-700) 50%,
    var(--slate-700) 100%
  );
  box-shadow: 0 10px 0 hsl(233, 19%, 10%);
  overflow: hidden;
}

.card::before,
.card::after {
  content: '';
  position: absolute;
  top: 50%;
  width: 0.45rem;
  height: 0.45rem;
  border-radius: 50%;
  background: var(--slate-900);
  transform: translateY(-50%);
}

.card::before {
  left: -0.2rem;
}

.card::after {
  right: -0.2rem;
}

.card span {
  color: var(--pink);
  font-size: clamp(2.1rem, 6.2vw, 5rem);
  letter-spacing: clamp(-0.08rem, -0.25vw, -0.18rem);
  transform: translateY(-4%);
}

.time-unit p {
  margin: 0;
  color: var(--lavender);
  letter-spacing: clamp(0.18rem, 0.45vw, 0.38rem);
  font-size: clamp(0.5rem, 1.4vw, 0.86rem);
}

.social-footer {
  position: relative;
  height: 26vh;
  min-height: 170px;
  display: flex;
  justify-content: center;
  align-items: flex-end;
}

.hills-layer {
  position: absolute;
  inset: 0;
  background-image: url('../images/pattern-hills.svg');
  background-repeat: no-repeat;
  background-size: cover;
  background-position: center top;
  z-index: 1;
}

.social-links {
  position: relative;
  z-index: 2;
  display: flex;
  gap: 2rem;
  padding-bottom: clamp(2rem, 3.5vw, 2.8rem);
}

.social-links a {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  transition: transform 0.2s ease, filter 0.2s ease;
}

.social-links a:hover,
.social-links a:focus-visible {
  transform: translateY(-2px);
  filter: brightness(0) saturate(100%) invert(73%) sepia(53%) saturate(3098%) hue-rotate(304deg)
    brightness(100%) contrast(96%);
}

@media (max-width: 700px) {
  h1 {
    letter-spacing: 0.3rem;
    line-height: 1.35;
  }

  .timer {
    grid-template-columns: repeat(4, minmax(64px, 1fr));
    gap: 0.8rem;
    margin-top: 3.4rem;
  }

  .social-footer {
    min-height: 155px;
  }
}
</style>
