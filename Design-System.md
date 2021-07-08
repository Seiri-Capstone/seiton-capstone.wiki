# Design System

## Board

- Cards should have padding, visually pleasing, easily distinguishable
- We incorporated visual elements

## Adding font

search from [font source](https://fontsource.org/docs/getting-started) and simply import. Might need extra configuration for Twind.

## Dark Mode

[Configuring Darkmode](https://twind.dev/handbook/configuration.html#dark-mode) is as easy as defining an alternative color in Twind. Case in point:

```js
tw`
  bg-white text-black
  dark:(bg-gray-800 text-white)`
```
