# mini-material3

`MiuGeek/mini-material3/` is the app's local web component library. It includes display cards, grouped surfaces, connected buttons and lists, sliders, switches, menus, file pickers, dialogs, snackbars, loading and wavy progress indicators, and motion helpers. It does not include an Android runtime or own the app's data, translations, or persistence.

Import from `mini-material3/index.js`; load the matching styles through the app's existing stylesheet cascade. For example, in a new module at the `MiuGeek/` root:

```js
import { createCard, createMetric, subscribeTheme } from './mini-material3/index.js'

const { node, body } = createCard({ title: 'Build status', tone: 'secondary' })
body.append(createMetric('Tests passed', 12))
document.querySelector('main').append(node)

const unsubscribe = subscribeTheme(({ scheme, colors }) => {
  node.dataset.scheme = scheme
  node.style.setProperty('--demo-accent', colors.primary)
})
// When removing the card: unsubscribe()
```

`getTheme()` returns `null` before theme initialization, then a frozen snapshot with `mode`, `scheme`, `systemScheme`, `source`, `seed`, `harmony`, and semantic `colors`. The source is `accent` or `photo`. `subscribeTheme(callback)` can emit the current snapshot immediately; pass `{ immediate: false }` to skip that first notification. Always unsubscribe when removing a subscriber.

DOM display factories assign their labels as text. Markup slots such as an icon or dialog body accept **trusted local markup only**. Never send widget input, API responses, or other untrusted HTML into those slots.

For trusted, bundled JavaScript modules, `MiuGeek/widget-api/index.js` exports `parseWidget`, `validateWidget`, `resolveWidgetValue`, `endpointFor`, and `createWidget`. `createWidget(recipe, { data })` renders a DOM node with supplied data, without performing a request. The app's separate `app/custom-widgets/` layer owns permissions and networking. JSON recipes cannot import either module.

[Implementation and license notices](https://github.com/kerneldroid/MiuGeek/blob/main/MiuGeek/NOTICE.md) · [Back to Wiki](Home)
