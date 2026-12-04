# Lyfted

![CI](https://github.com/ouardaq/lyfted/actions/workflows/ci.yml/badge.svg)

A Hevy-style workout tracker: build routines, log workouts, and see every gym day on a heatmap.

🚧 Work in progress — see the [roadmap](https://github.com/users/ouardaq/projects/3).

## Project structure

```
src/
  features/        one folder per feature (auth, exercises, routines, workouts, history, body)
    <feature>/
      components/  UI used only by this feature
      hooks/       data hooks (queries, mutations)
      api.ts       Supabase calls
      types.ts
  components/ui/   shared building blocks (Button, Card, Input…)
  lib/             framework-free helpers, unit tested (units, dates…)
  routes/          page-level components wired to the router
```
