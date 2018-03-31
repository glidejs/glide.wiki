### `.current()`

* @return: `Number`

Returning current slide number.

---

### `.go(direction)`

* @param: `String direction`

Makinkg run with animation in specifed direction. Direction param must be in special pattern:
* `>` - move one forward
* `<` - move one backward
* `={i}` - go to {i} slide (eq. '=3', will go to third slide)
* `>>` - rewinds to end (last slide)
* `<<` - rewinds to start (first slide)

---

### `.jump(direction)`

* @param: `String direction`

Makinkg run without animation in specifed direction. Direction param must be in special pattern:
* `>` - move one forward
* `<` - move one backward
* `={i}` - go to {i} slide (eq. '=3', will go to third slide)
* `>>` - rewinds to end (last slide)
* `<<` - rewinds to start (first slide)

---

### `.start(interval)`

* @param: `Number interval`
* @return: `Number`

Start autoplay with the specified interval. Returning current autoplay interval.

---

### `.pause()`

* @return: `Number`

Pause autoplay. Returning current autoplay interval.

---

### `.play()`

* @return: `Number`

Play autoplay. Returning current autoplay interval.

---

### `.refresh()`

Refresh slider. Recalculate and rebuild slider.

---

### `.destroy()`

Destroy slider. Clear objects and bindings.