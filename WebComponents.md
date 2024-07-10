The Seaside WebComponents allows Seaside components to be embedded in non-Seaside web pages or web applications using [Web Components](https://developer.mozilla.org/en-US/docs/Web/API/Web_components).


# WebComponents in Seaside Applications

If you want to use WebComponents in Seaside Applications. For this Seaside offers support for the `<template>` and `<slot>` elements as well as the `slot` attribute. You can then use the Canvas API to render the custom markup the specific component requires.

```st
(html tag: 'sl-alert')
  attributeAt: 'open' put: true;
  with [
    (html tag: 'sl-icon')
      slot: 'icon';
      attributeAt: 'name' put: 'info-circle'.
    html text: 'This is a standard alert. You can customize its content and even the icon.' ]
```