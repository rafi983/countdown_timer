# Frontend Mentor - Launch countdown timer solution

This is a solution to the [Launch countdown timer challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/launch-countdown-timer-N0XkGfyz-). The goal of this challenge is to build a responsive countdown page that matches the provided design and includes live time updates.

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [Useful resources](#useful-resources)
  - [AI Collaboration](#ai-collaboration)
- [Author](#author)
- [Acknowledgments](#acknowledgments)

## Overview

### The challenge

Users should be able to:

- See hover states for all interactive elements on the page
- See a live countdown timer that ticks down every second (starting at 14 days)
- View an interface that adapts cleanly between mobile and desktop screen sizes

### Screenshot

![Launch countdown timer preview](./preview.jpg)

### Links

- Solution URL: [Add your Frontend Mentor solution URL here](https://www.frontendmentor.io)
- Live Site URL: [Add your live site URL here](https://example.com)

## My process

### Built with

- Semantic HTML5 markup
- Vue 3 (Options API)
- CSS custom properties
- Flexbox + CSS Grid
- Mobile-first responsive workflow
- Vue CLI tooling with ESLint

### What I learned

This project helped reinforce a few practical frontend skills:

- Structuring a timer UI as reusable visual units while keeping markup accessible.
- Handling countdown math safely by clamping values at `0` when the timer expires.
- Using computed values to keep display logic (zero-padded timer text) separate from state logic.
- Matching a static design while still making it responsive and fluid across viewport sizes.

A logic pattern I used and found useful is calculating each time unit from a single millisecond distance:

```js
const distance = Math.max(targetTime - Date.now(), 0)

const days = Math.floor(distance / (1000 * 60 * 60 * 24))
const hours = Math.floor((distance / (1000 * 60 * 60)) % 24)
const minutes = Math.floor((distance / (1000 * 60)) % 60)
const seconds = Math.floor((distance / 1000) % 60)
```

And for clean UI formatting, the values are padded before render:

```js
seconds: String(this.timeLeft.seconds).padStart(2, '0')
```

### Continued development

Areas I would like to improve in future iterations:

- Add a card flip animation when values change (the challenge bonus).
- Add end-state behavior after countdown reaches zero (for example, show a launch message).
- Improve accessibility with additional screen-reader announcements for significant countdown changes.
- Add component-level tests for the countdown calculation logic.

### Useful resources

- [Vue 3 Options API docs](https://vuejs.org/guide/introduction.html) - Useful for structuring reactive data, lifecycle hooks, and computed values.
- [MDN - setInterval](https://developer.mozilla.org/en-US/docs/Web/API/setInterval) - Helpful reference for timer lifecycle and cleanup patterns.
- [MDN - CSS clamp()](https://developer.mozilla.org/en-US/docs/Web/CSS/clamp) - Great for fluid spacing and typography between mobile and desktop.

### AI Collaboration

AI was not used as a coding assistant during implementation.

## Author

- Frontend Mentor - [@rafi983](https://www.frontendmentor.io/profile/rafi983)

## Acknowledgments

Thanks to Frontend Mentor for the challenge design and assets.
