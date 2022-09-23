
## Simple Counter

```html
Count: <span>0</span>
<button>+1</button>
```

```html
<my-counter></my-counter>

<script type="module">
import {StacheElement} from "//unpkg.com/can@6/core.mjs";

class MyCounter extends StacheElement {
    static view = `
        Count: <span>{{ this.count }}</span>
        <button on:click="this.increment()">+1</button>
    `;

    constructor(){
      super();
      this.count = 0;
    }
    increment() {
      this.count++;
    }
}

customElements.define("my-counter", MyCounter);
</script>
```