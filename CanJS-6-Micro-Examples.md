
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

### Simple getter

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

### Reducer-ish patterns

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

## Debugging

### The stack

```
listenTo("count", ()=> {
  debugger;
  resolve(++countChangeCount)
});
```

We even named our functions for you:

![image](https://user-images.githubusercontent.com/78602/191983802-8b7bf416-ca7c-4c60-853c-4da59d02df2a.png)

Also available in the view:

```html
{{# if( this.isEven ) }}
   {{debugger}}
   <p>The count is even. </p>
{{ else }}
```


## Data Stuff

### Loading Data

```html
<todo-list></todo-list>

<script type="module">
import {fixture,
ObservableArray,
ObservableObject,
realtimeRestModel,
StacheElement,
type} from "//unpkg.com/can@6/core.mjs";

mockService();

class Todo extends ObservableObject {
		static props = {
				id: { identity: true },
				dueDate: {
					type: type.maybeConvert(Date),
				}
		}
}

class TodoListModel extends ObservableArray {
		static items = Todo;
}

const todoConnection = realtimeRestModel({
		Map: Todo,
		List: TodoListModel,
		url: "/api/todos/{id}"
});

class TodoList extends StacheElement {
		static view = `
				<ul>
						{{# if(this.todosPromise.isResolved) }}
								{{# for(todo of this.todosPromise.value) }}
										<li>
												<input type='checkbox'
														checked:bind='todo.complete'/>
												<label>{{ todo.name }}</label>
												<input type='date'
														valueAsDate:bind='todo.dueDate'/>
										</li>
								{{/ for }}
						{{/ if }}
						{{# if(this.todosPromise.isPending) }}
								<li>Loading ...</li>
						{{/ if }}
				</ul>
		`;

		static props = {
				todosPromise: {
						get default(){
							return Todo.getList();
						}
				}
		};
}

customElements.define("todo-list", TodoList);


function mockService(){
	var terms = ["can you","please","","","",""],
			verbs = ["clean","walk","do","vaccum","organize","fold","wash","dust","pay","cook","get","take out"],
			subjects = ["dog","laundry","diapers","clothes","car","windows","carpet","taxes","food","gas","trash"];

	var dayInMS = 24*60*60*1000;
	var lastWeek = new Date() - (7*dayInMS);
	var fourWeeks = new Date().getTime() + (4*7*dayInMS);

	var todoStore = fixture.store(20, function(){
			return {
					complete: fixture.rand([true, false],1)[0],
					dueDate: new Date( fixture.rand(lastWeek, fourWeeks) ).toString(),
					name: (fixture.rand(terms,1)[0]+" "+fixture.rand(verbs,1)[0]+" "+fixture.rand(subjects,1)[0]).trim()
			}
	}, Todo);

	fixture("/api/todos/{id}", todoStore);
	fixture.delay = 500;
}
</script>

```