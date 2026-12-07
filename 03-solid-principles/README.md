# SOLID Principles

SOLID is 5 rules for writing classes that are easy to change and test.

| Letter | Principle |
|---|---|
| **S** | Single Responsibility |
| **O** | Open/Closed |
| **L** | Liskov Substitution |
| **I** | Interface Segregation |
| **D** | Dependency Inversion |

Examples are in TypeScript.

## S: Single Responsibility Principle

> A class should have only one reason to change.

One class does one job.

**Real life:** In a restaurant, the chef cooks, the waiter serves and the cashier takes the money. If the chef did all three and the payment system changed, you'd have to retrain the chef.

### ❌ Bad

```ts
class OrderService {
  createOrder(items: string[], email: string) {
    // 1. calculate the total
    const total = items.length * 50;

    // 2. save to the database
    db.query("INSERT INTO orders ...", [items, total]);

    // 3. send an email
    smtp.send(email, `Your order total is ${total}`);
  }
}
```

This class has 3 reasons to change:

1. The pricing rules change.
2. We move from MySQL to MongoDB.
3. We move from SMTP to SendGrid.

### ✅ Good

```ts
class PriceCalculator {
  calculate(items: string[]): number {
    return items.length * 50;
  }
}

class OrderRepository {
  save(items: string[], total: number) {
    db.query("INSERT INTO orders ...", [items, total]);
  }
}

class EmailService {
  send(to: string, message: string) {
    smtp.send(to, message);
  }
}

class OrderService {
  constructor(
    private calculator: PriceCalculator,
    private repo: OrderRepository,
    private email: EmailService,
  ) {}

  createOrder(items: string[], email: string) {
    const total = this.calculator.calculate(items);
    this.repo.save(items, total);
    this.email.send(email, `Your order total is ${total}`);
  }
}
```

Each class has one job. Changing the email provider touches `EmailService` only. `OrderService` just runs the steps in order.

## O: Open/Closed Principle

> Classes should be open for extension, closed for modification.

Add new behavior by adding new code, not by editing code that already works.

**Real life:** A power strip. To use a new device you plug it in. You don't open the wall and rewire it.

### ❌ Bad

```ts
class PaymentService {
  pay(method: string, amount: number) {
    if (method === "stripe") {
      console.log(`Stripe: ${amount}`);
    } else if (method === "paymob") {
      console.log(`Paymob: ${amount}`);
    } else if (method === "fawry") {
      console.log(`Fawry: ${amount}`);
    }
  }
}
```

Every new payment method means editing `PaymentService` and adding another `else if`. Each edit can break the methods that already work, and the class keeps growing.

### ✅ Good

```ts
interface PaymentGateway {
  pay(amount: number): void;
}

class StripeGateway implements PaymentGateway {
  pay(amount: number) { console.log(`Stripe: ${amount}`); }
}

class PaymobGateway implements PaymentGateway {
  pay(amount: number) { console.log(`Paymob: ${amount}`); }
}

class PaymentService {
  pay(gateway: PaymentGateway, amount: number) {
    gateway.pay(amount);
  }
}
```

Adding Fawry:

```ts
class FawryGateway implements PaymentGateway {
  pay(amount: number) { console.log(`Fawry: ${amount}`); }
}

new PaymentService().pay(new FawryGateway(), 100);
```

One new class. `PaymentService` didn't change.

This works because of [abstraction and polymorphism](../02-oop): the interface is the contract, and each gateway fulfills it in its own way.

## L: Liskov Substitution Principle

> If B is a subclass of A, you should be able to use B anywhere A is used without breaking anything.

A child class must keep the promises of its parent.

**Real life:** Your phone uses a USB-C charger. Any USB-C charger should charge it. If one charger burns the phone, it isn't a real replacement, even though it fits the port.

### ❌ Bad

```ts
class Bird {
  fly() {
    console.log("Flying");
  }
}

class Sparrow extends Bird {}

class Penguin extends Bird {
  fly() {
    throw new Error("Penguins can't fly");
  }
}

function migrate(birds: Bird[]) {
  for (const b of birds) b.fly();
}

migrate([new Sparrow(), new Penguin()]); // 💥 crashes on Penguin
```

`Penguin` is a `Bird` in code, but it breaks what `Bird` promised: "I can fly". Code that works with `Bird` now crashes.

### ✅ Good

```ts
class Bird {
  eat() {
    console.log("Eating");
  }
}

class FlyingBird extends Bird {
  fly() {
    console.log("Flying");
  }
}

class Sparrow extends FlyingBird {}
class Penguin extends Bird {}

function migrate(birds: FlyingBird[]) {
  for (const b of birds) b.fly();
}

migrate([new Sparrow()]);
migrate([new Penguin()]); // ❌ compile error, caught before running
```

Only birds that can fly promise `fly()`. Every subclass keeps every promise of its parent.

**Signs you're breaking it:** a child method that throws `"not supported"`, does nothing, or needs an `if (x instanceof Penguin)` check somewhere.

## I: Interface Segregation Principle

> Don't force a class to implement methods it doesn't use.

Many small interfaces are better than one big one.

**Real life:** A job ad for a driver that also asks for cooking and accounting. A good driver can't apply, even though driving is all you need.

### ❌ Bad

```ts
interface Machine {
  print(doc: string): void;
  scan(doc: string): void;
  fax(doc: string): void;
}

class SimplePrinter implements Machine {
  print(doc: string) { console.log(`Printing ${doc}`); }
  scan(doc: string) { throw new Error("Not supported"); }
  fax(doc: string) { throw new Error("Not supported"); }
}
```

`SimplePrinter` can only print, but the interface forces it to write `scan` and `fax`. Code that calls `scan()` on it will crash. That also breaks **L**.

### ✅ Good

```ts
interface Printer {
  print(doc: string): void;
}

interface Scanner {
  scan(doc: string): void;
}

interface Fax {
  fax(doc: string): void;
}

class SimplePrinter implements Printer {
  print(doc: string) { console.log(`Printing ${doc}`); }
}

class OfficeMachine implements Printer, Scanner, Fax {
  print(doc: string) { console.log(`Printing ${doc}`); }
  scan(doc: string) { console.log(`Scanning ${doc}`); }
  fax(doc: string) { console.log(`Faxing ${doc}`); }
}
```

Each class implements only what it can do. A function that only prints asks for a `Printer` and works with both.

## D: Dependency Inversion Principle

> High-level code should not depend on low-level code. Both should depend on abstractions.

High-level code is the business logic (create an order). Low-level code is the details (MySQL, SMTP, Stripe). Business logic should depend on an interface, not on a specific tool.

**Real life:** A wall socket. Your laptop depends on the socket shape, not on which power plant makes the electricity. The power company can change the plant and your laptop still works.

### ❌ Bad

```ts
class MySqlDatabase {
  insert(table: string, data: object) { /* MySQL code */ }
}

class OrderService {
  private db = new MySqlDatabase(); // tied to MySQL

  createOrder(items: string[]) {
    this.db.insert("orders", { items });
  }
}
```

1. Moving to MongoDB means editing `OrderService`.
2. You can't test `OrderService` without a real MySQL database.

### ✅ Good

```ts
interface OrderRepository {
  save(items: string[]): void;
}

class MySqlOrderRepository implements OrderRepository {
  save(items: string[]) { /* MySQL code */ }
}

class MongoOrderRepository implements OrderRepository {
  save(items: string[]) { /* MongoDB code */ }
}

class OrderService {
  constructor(private repo: OrderRepository) {} // depends on the interface

  createOrder(items: string[]) {
    this.repo.save(items);
  }
}

new OrderService(new MySqlOrderRepository());
new OrderService(new MongoOrderRepository());
```

`OrderService` doesn't know which database it uses. The database is passed in from outside. That's called **dependency injection**, and it's the usual way to apply D.

Testing is easy too:

```ts
class FakeOrderRepository implements OrderRepository {
  saved: string[][] = [];
  save(items: string[]) { this.saved.push(items); }
}

const fake = new FakeOrderRepository();
new OrderService(fake).createOrder(["book"]);
// fake.saved = [["book"]], no real database needed
```

**Why "inversion":** Without D, the business logic points to MySQL. With D, MySQL points to an interface that the business logic owns, so the dependency arrow is flipped.

```
Before:  OrderService ──▶ MySqlDatabase

After:   OrderService ──▶ OrderRepository ◀── MySqlOrderRepository
```

## All 5 at a Glance

| | Question it answers | Sign you're breaking it |
|---|---|---|
| **S** | Does this class do only one job? | One class touches the database, email and business logic |
| **O** | Can I add a feature without editing old code? | A long `if / else if` or `switch` on a type that grows with every feature |
| **L** | Can I swap the parent with any child safely? | A child method throws `"not supported"` or does nothing |
| **I** | Does every class use every method of its interface? | Empty methods or `throw new Error("Not supported")` |
| **D** | Does my business logic depend on interfaces? | `new MySqlDatabase()` inside a service class |

## Short Answers

- **S:** A class should have only one reason to change. One class, one job.
- **O:** Open for extension, closed for modification. Add new classes instead of editing working ones, usually with an interface.
- **L:** A child class must work anywhere its parent works, without surprises.
- **I:** Many small interfaces are better than one big one. Don't force a class to implement what it doesn't use.
- **D:** Depend on interfaces, not on concrete classes. Pass dependencies in from outside.
