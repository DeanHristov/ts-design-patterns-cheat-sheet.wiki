A Factory Method is a creational design pattern that provides an interface for creating objects in a superclass but allows subclasses to alter the type of objects that will be created. A simple UML diagram can be seen [here](https://upload.wikimedia.org/wikipedia/commons/4/43/W3sDesign_Factory_Method_Design_Pattern_UML.jpg).

### A Great fit when:

- When we don’t know beforehand the exact types and dependencies of the objects with which the code should work.
- When we want to save resources by reusing existing objects instead of rebuilding them each time.

### Example:

**Public contract**

```ts
// Product type
interface IBurger {
  burgerName: string;
}
```

**The creator class**

```ts
abstract class ChefCreator {
  cookBurger() {
    return this.factoryMethod();
  }

  protected abstract factoryMethod(): Burger;
}
```

**A concrete creator 1**

```ts
class AmericanChef extends ChefCreator {
  protected factoryMethod(): IBurger {
    return new BeefBurger('BeefBurger');
  }
}
```

**A concrete creator 2**

```ts
class ItalyChef extends ChefCreator {
  protected factoryMethod(): IBurger {
    return new VeggieBurger('VeggieBurger');
  }
}
```

**A concrete product 1**

```ts
class BeefBurger implements IBurger {
  burgerName: string;

  constructor(burgerName: string) {
    this.burgerName = burgerName;
  }
}
```

**A concrete product 2**

```ts
class VeggieBurger implements IBurger {
  burgerName: string;

  constructor(burgerName: string) {
    this.burgerName = burgerName;
  }
}
```

##### Code in action

```ts
const italyChef: ItalyChef = new ItalyChef();
const americanChef: AmericanChef = new AmericanChef();

const veggieBurger: IBurger = italyChef.cookBurger();
const beefBurger: IBurger = americanChef.cookBurger();

console.log(beefBurger); // { burgerName: 'BeefBurger' }
console.log(veggieBurger); // { burgerName: 'VeggieBurger' }
```

More info can be found on the [wiki](https://en.wikipedia.org/wiki/Factory_method_pattern) page.
