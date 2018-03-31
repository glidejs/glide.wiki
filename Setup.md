## Installation

### NPM

This is the best way. Easy to fetch, easy to update.

```bash
npm install glidejs
```

### Bower

```bash
bower install glidejs
```

### Github

Clone the repo and pick up what you need.

```bash
git clone 2.0 git@github.com:jedrzejchalubek/glidejs.git
```

## Setup

Include plugin stylesheets. There are two files. glide.core.css contains essential styling for the proper functioning. In most cases, you don't need to change anything in there. glide.theme.css contains visual look of a slider. Adjust it to for your projects.

```html
<link rel="stylesheet" href="css/glide.core.css">
<link rel="stylesheet" href="css/glide.theme.css">
```

Make necessary markup for the slider. If you don't want arrows or bullets, just remove proper markup. That's all, you don't need to do anything else.

> Make sure that classes name match given in classes option

```html
<div id="Glide" class="glide">
    <div class="glide__arrows">
        <button class="glide__arrow prev" data-glide-dir="<">prev</button>
        <button class="glide__arrow next" data-glide-dir=">">next</button>
    </div>

    <div class="glide__wrapper">
        <ul class="glide__track">
            <li class="glide__slide"></li>
            <li class="glide__slide"></li>
            <li class="glide__slide"></li>
        </ul>
    </div>

    <div class="glide__bullets"></div>
</div>
```

Include plugin and dependencies. jQuery is the only dependency, make sure to include it.

```html
<script src="http://code.jquery.com/jquery-latest.min.js"></script>
<script src="js/jquery.glide.js"></script>
```

Let it happen :) Init plugin with chosen options.

```html
<script>
    $("#Glide").glide({
        type: "carousel"
    });
</script>
```