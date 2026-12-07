# SOLID Principles

SOLID is 5 rules for writing classes that are easy to change and test.

| Letter | Principle |
|---|---|
| **S** | Single Responsibility |
| **O** | Open/Closed |
| L | Liskov Substitution |
| I | Interface Segregation |
| D | Dependency Inversion |

This part covers **S** and **O**. Examples are in TypeScript.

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

## S vs O

| | Question it answers | Sign you're breaking it |
|---|---|---|
| **S** | Does this class do only one job? | One class touches the database, email and business logic |
| **O** | Can I add a feature without editing old code? | A long `if / else if` or `switch` on a type that grows with every feature |

## Short Answers

- **S:** A class should have only one reason to change. One class, one job.
- **O:** Open for extension, closed for modification. Add new classes instead of editing working ones, usually with an interface.
