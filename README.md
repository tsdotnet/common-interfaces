<a name="banner"><img src="https://cdn.jsdelivr.net/gh/tsdotnet/common-interfaces@master/assets/banner.svg" alt="@tsdotnet/common-interfaces: Shared type contracts. Selector, Predicate, Action and more."></a>

[![npm version](https://img.shields.io/npm/v/@tsdotnet/common-interfaces.svg?style=flat-square)](https://www.npmjs.com/package/@tsdotnet/common-interfaces)
[![GitHub license](https://img.shields.io/badge/license-MIT-blue.svg?style=flat-square)](https://github.com/tsdotnet/common-interfaces/blob/master/LICENSE)

Small shared type contracts used across tsdotnet: `Selector`, `Predicate`, `Action` and others.

## Install

```sh
npm install @tsdotnet/common-interfaces
```

## Usage

```ts
import type { Predicate, Selector } from '@tsdotnet/common-interfaces';

const isPositive: Predicate<number> = n => n > 0;
const label: Selector<number, string> = n => `#${n}`;

[3, -1, 2].filter(isPositive).map(label); // ['#3', '#2']
```

Also `Action`, `Func`, `Closure`, indexed variants and `ArrayLikeWritable`. Types only; nothing is added to your bundle.

## Use it from

Types only, no runtime code: `import type { Predicate, Selector } from '@tsdotnet/common-interfaces';`

## Docs

[tsdotnet.github.io/common-interfaces](https://tsdotnet.github.io/common-interfaces/)
