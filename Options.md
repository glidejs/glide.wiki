### `type`

* @default: `carousel`
* @type: `String` 

Slider type. Available types:
* slider: rewinds slider to once reaches the last slide
* carousel: change slides without starting over once slider reaches the last slide
* slideshow: change slides with fadeIn

---

### `mode`

* @default: `horizontal` 
* @type: `String`

> It has no effect when the type is a `slideshow`

Slider moving mode. Available modes:
* horizontal: move on the X axis
* vertical: move on the Y axis

---

### `autoplay`

* @default: `4000`
* @type: `Number`

Auto change slides after a specified interval. False for turning off autoplay.

---

### `startAt`

* @default: `1`
* @type: `Number`

Start slider at specified slide number.

---

### `paddings`

* @default: `0`
* @type: `Number, String`

> It has no effect when the type is a `slideshow`

Left and right padding on the current view. Neighbors of the current slide are visible. Can be number, percentage or pixels.

---

### `centered`

* @default: `true`
* @type: `Boolean`

> It has no effect when the type is a `slideshow`

Current slide always in the center of a track.

---

### `hoverpause`

* @default: `true`
* @type: `Boolean`

Pause autoplay on mouseover the slider.

---

### `autoheight`

* @default: `false`
* @type: `Boolean`

Setup slider height based on current slide content.

---

### `keyboard`

* @default: `true`
* @type: `Boolean`

Change slide on left/right keyboard arrow press.

---

### `touchDistance`

* @default: `80`
* @type: `Number`

The minimal touch-swipe distance needed to change the slide. False for turning off a touch.

---

### `dragDistance`

* @default: `120`
* @type: `Number`

Minimal mouse drag distance needed to change the slide. False for turning off mouse drag.

---

### `animationDuration`

* @default: `400`
* @type: `Number`

Animation duration in ms.

---

### `animationTimingFunc`

* @default: `cubic-bezier(0.165, 0.840, 0.440, 1.000)`
* @type: `String`

Animation easing CSS function.

---

### `throttle`

* @default: `16`
* @type: `Number`

Call the resize events at most once per every wait in milliseconds.

---

### `classes`

* @default: `[object Object]`
* @type: `Object`

List of DOM classes.

```
base: glide
wrapper: glide__wrapper
track: glide__track
slide: glide__slide
arrows: glide__arrows
arrow: glide__arrow
arrowNext: next
arrowPrev: prev
bullets: glide__bullets
bullet: glide__bullet
clone: clone
active: active
dragging: dragging
disabled: disabled
```

---

### `beforeInit`

@default: `function(event) {}`
@type: `Function`

Callback that fires before slider init. Slider base element is passed to the function.

---

### `afterInit`

* @default: `function(event) {}`
* @type: `Function`

Callback that fires after slider init. Event data is passed as the parameter.

---

### `afterTransition`

* @default: `function(event) {}`
* @type: `Function`

Callback that fires after a transition. Event data is passed as the parameter.

---

### `beforeTransition`

* @default: `function(event) {}`
* @type: `Function`

Callback that fires before a transition. Event data is passed as the parameter.

---

### `swipeStart`

* @default: `function(event) {}`
* @type: `Function`

Callback that fires on the start of touch/drag. Event data is passed as the parameter.

---

### `swipeEnd`

* @default: `function(event) {}`
* @type: `Function`

Callback that fires on end of touch/drag. Event data is passed as the parameter.

---

### `swipeMove`

* @default: `function(event) {}`
* @type: `Function`

Callback that fires on end of touch/drag. Event data is passed as the parameter.