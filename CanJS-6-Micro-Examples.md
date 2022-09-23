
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

## Typesafe (at runtime)

### Make it a number

```html
<my-counter></my-counter>

<script type="module">
import {StacheElement} from "//unpkg.com/can@6/core.mjs";

class MyCounter extends StacheElement {
    static view = `
        Count: <span>{{ this.count }}</span>
        <button on:click="this.increment()">+1</button>
    `;

    static props = {
      count: {default: 0, type: Number}
    };


    increment() {
      this.count = {value: 1};
    }
}

customElements.define("my-counter", MyCounter);
</script>
```

### Make property bound to the attribute

```html
<my-counter count="2"></my-counter>

<script type="module">
import {StacheElement, fromAttribute} from "//unpkg.com/can@6/core.mjs";

class MyCounter extends StacheElement {
	static view = `
		Count: <span>{{ this.count }}</span>
		<button on:click="this.increment()">+1</button>
	`;

	static props = {
		count: {type: Number, bind: fromAttribute}
	};

	increment() {
		this.count++;
	}
}

customElements.define("my-counter", MyCounter);
</script>
```

### Make property required

```html
<my-counter count="2"></my-counter>

<script type="module">
import {StacheElement, fromAttribute} from "//unpkg.com/can@6/core.mjs";

class MyCounter extends StacheElement {
	static view = `
		Count: <span>{{ this.count }}</span>
		<button on:click="this.increment()">+1</button>
	`;

	static props = {
		count: {type: Number, bind: fromAttribute, required: true}
	};

	increment() {
		this.count++;
	}
}

customElements.define("my-counter", MyCounter);
</script>
```

## Testing 

```html
<my-counter></my-counter>

<script type="module">
import {StacheElement} from "//unpkg.com/can@6/core.mjs";

class MyCounter extends StacheElement {
    static view = `
        Count: <span>{{ this.count }}</span>
        <button on:click="this.increment()">+1</button>
    `;

    static props = {
      count: {value: 0, type: Number}
    };


    increment() {
      this.count = {value: 1};
    }
}

customElements.define("my-counter", MyCounter);

let myCounter = new MyCounter();

console.log( myCounter.count ) //-> 0
myCounter.increment();
console.log( myCounter.count ) //-> 1

myCounter.render();
console.log( myCounter.firstElementChild.innerHTML ) //-> "1"

// myCounter.connect(); // Not needed here


</script>
```