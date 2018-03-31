Event data is passed to each event. For example:

```js
slider.on("swipeMove.glide", function(event, data) {
    // Access to event data
    console.log('event: swipeEnd', data);
});
```

Event data is passed to each callback. For example:

```js
swipeMove: function(event) {
    // Access to event data
    console.log(event);
}
```

```js
{
    // Active slide index
    index: [Number],
    // Slides count
    length: [Number],
    // Current slide jQuery object
    current: [Object],
    // Slider jQuery object
    slider: [Object],
    // Swipe data
    swipe: {
        // Swipe distance
        distance: [Number]
    }
}
```