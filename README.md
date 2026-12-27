# Smart Hiring System

The candidate-facing front end of a hiring test platform, built with Vue 3 and Vuetify. A candidate reads the instructions, takes a timed test, reviews their answers and submits.

The Laravel 10 API and the full project live in [HTS](https://github.com/Sanaullahcs/HTS).

## Test flow

1. **Starter screen**: welcome and candidate details
2. **Follow steps**: instructions before the test begins
3. **Timer**: the countdown starts
4. **Questions**: answer each question
5. **Review**: check answers before submitting

## Stack

- Vue 3, Vue Router
- Vuetify, Material Design Icons
- Chart.js with vue-chartjs
- @vueuse/motion

## Getting started

```bash
npm install
npm run serve    # dev server with hot reload
npm run build    # production build
npm run lint     # lint and fix files
```

## Structure

| Path | Purpose |
|:--|:--|
| `src/components/StarterScreen.vue` | Entry screen |
| `src/components/FollowSteps.vue` | Pre-test instructions |
| `src/components/StartTimer.vue` | Test timer |
| `src/components/TestScreen.vue`, `QuestionsAnswer.vue` | Question and answer screens |
| `src/components/ReviewQuestions.vue` | Answer review |
| `src/plugins` | Vuetify and font setup |
