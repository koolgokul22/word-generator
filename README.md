# Word Generator

**A small Angular app with a slider: pick a number from 1 to 50 and it shows that many words from a built-in word list.**

![Angular](https://img.shields.io/badge/Angular_12-DD0031?logo=angular&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?logo=bootstrap&logoColor=white)

**[Live demo](https://randomwordsgenerator.netlify.app/)**

## Features

- Range slider from 1 to 50 that sets the word count
- Generate button that shows the words in a card
- Word list kept in its own module (`src/utils/words.ts`)

## Getting started

Angular 12 builds best on Node 14 or 16.

```bash
git clone https://github.com/koolgokul22/word-generator.git
cd word-generator
npm install
npm start                       # http://localhost:4200
```

## Project structure

```
src/app/app.component.ts    slider and generate logic
src/app/app.component.html  slider, button and output card
src/utils/words.ts          word list
```
