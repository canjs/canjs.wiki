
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
<my-counter></my-counter>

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


## Deriving Values

Simple getter

```html
<my-counter></my-counter>

<script type="module">
import {StacheElement, fromAttribute} from "//unpkg.com/can@6/core.mjs";

class MyCounter extends StacheElement {
	static view = `
		Count: <span>{{ this.count }}</span>
		<button on:click="this.increment()">+1</button>
		{{# if( this.isEven ) }}
			<p>The count is even. </p>
		{{/ }}
	`;

	static props = {
		count: {default: 0, type: Number, bind: fromAttribute}
	};

	increment() {
		this.count++;
	}

	get isEven(){
		return (this.count % 2) === 0;
	}
}

customElements.define("my-counter", MyCounter);
</script>
```

## Reducer-ish patterns

The listenTo gets torn down when the property is no longer listened to

```html
<my-counter></my-counter>

<script type="module">
import {StacheElement, fromAttribute} from "//unpkg.com/can@6/core.mjs";

class MyCounter extends StacheElement {
	static view = `
		Count: <span>{{ this.count }}</span>
	  <button on:click="this.decrement()">-1</button>
		<button on:click="this.increment()">+1</button>
		<p>The count has been changed {{this.countChangeCount}} times.<p>
		{{# if( this.isEven ) }}
			<p>The count is even. </p>
		{{ else }}
			<p>The count is odd. </p>
		{{/}}
	`;

	static props = {
		count: {default: 0, type: Number, bind: fromAttribute},

		countChangeCount: {
			value({listenTo, resolve}) {
				let countChangeCount = resolve(0);
				listenTo("count", ()=> resolve(++countChangeCount) );
			}
		}
	};

	increment() {
		this.count++;
	}
	decrement() {
		this.count--;
	}

	get isEven(){
		return (this.count % 2) === 0;
	}

}

customElements.define("my-counter", MyCounter);
</script>
```
