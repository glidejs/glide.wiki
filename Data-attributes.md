### `data-glide-dir`

This attribute holds trigger direction. Direction param must be in a special pattern:
* `>` - move one forward
* `<` - move one backward
* `={i}` - go to {i} slide (eq. '=3', will go to third slide)
* `>>` - rewinds to end (last slide)
* `<<` - rewinds to start (first slide)

---

### `data-glide-trigger`

Custom change slide trigger. It must by paired with data-glide-dir attr. With it, you can create a custom external navigations.

The value of this attribute must point to slider id.

```html
<a href='#' data-glide-trigger='#Glide' data-glide-dir='=3'>Go to third slide</a>
```

Multiple trigger targets are supported too.

```html
data-glide-trigger='#Carousel #Slider'
```

---

### `data-glide-autoplay`

Set different autoplay time for each slide separately.

The value of this attribute must be number (time in ms).

```html
<li class='glide__slide' data-glide-autoplay='6000'></li>
```