# OOP: The 4 Pillars

Object-Oriented Programming has 4 main ideas: Encapsulation, Abstraction, Inheritance and Polymorphism.

Examples are in TypeScript.

## 1. Encapsulation

Keep the data and the methods that change it together in one class, and don't let outside code touch the data directly.

**Real life:** An ATM. You can't open it and take cash. You use the screen and buttons, and the machine checks your PIN and balance first.

```ts
class BankAccount {
  private balance = 0;

  deposit(amount: number) {
    if (amount <= 0) throw new Error("Amount must be positive");
    this.balance += amount;
  }

  withdraw(amount: number) {
    if (amount > this.balance) throw new Error("Not enough balance");
    this.balance -= amount;
  }

  getBalance() {
    return this.balance;
  }
}

const account = new BankAccount();
account.deposit(100);
account.balance = 1_000_000; // ❌ error: balance is private
```

The only way to change `balance` is through `deposit` and `withdraw`, and they check the rules.

## 2. Abstraction

Hide how something works and show only what the user needs to use it.

**Real life:** A car. You drive with the steering wheel and pedals. You don't need to know how the engine burns fuel.

```ts
interface PaymentGateway {
  pay(amount: number): void;
}
```

The rest of the app only knows there is a `pay()` method. It doesn't know about API keys, HTTP calls or retries.

**Encapsulation vs Abstraction:**

| | Focus |
|---|---|
| Encapsulation | Protect the data inside the class |
| Abstraction | Hide the complexity, show a simple interface |

## 3. Inheritance

A class can take the properties and methods of another class, then add or change what it needs.

**Real life:** All phones can call. A smartphone is a phone, and it can also take photos and run apps.

```ts
class Phone {
  call(number: string) {
    console.log(`Calling ${number}`);
  }
}

class SmartPhone extends Phone {
  takePhoto() {
    console.log("📸");
  }
}

const p = new SmartPhone();
p.call("0100...");  // from Phone
p.takePhoto();      // its own
```

Use it only when it's a real "is a" relationship. A smartphone **is a** phone. A car is **not an** engine, it **has an** engine.

## 4. Polymorphism

The same method call does different things depending on the object.

**Real life:** The power button. On a TV it turns on the screen, on a washing machine it starts washing, on a laptop it boots.

```ts
class StripeGateway implements PaymentGateway {
  pay(amount: number) { console.log(`Stripe: ${amount}`); }
}

class PaymobGateway implements PaymentGateway {
  pay(amount: number) { console.log(`Paymob: ${amount}`); }
}

function checkout(gateway: PaymentGateway, amount: number) {
  gateway.pay(amount); // doesn't know which one it is
}

checkout(new StripeGateway(), 100); // Stripe: 100
checkout(new PaymobGateway(), 100); // Paymob: 100
```

## All 4 Together

A notification system. When an order is created, notify the customer by email, SMS and WhatsApp.

```ts
abstract class Notifier {                        // Abstraction
  private sentCount = 0;                         // Encapsulation

  send(to: string, message: string): void {
    this.deliver(to, `[MyShop] ${message}`);
    this.sentCount++;
  }

  getSentCount() {
    return this.sentCount;
  }

  protected abstract deliver(to: string, text: string): void;
}

class EmailNotifier extends Notifier {           // Inheritance
  protected deliver(to: string, text: string) {
    console.log(`📧 ${to}: ${text}`);
  }
}

class SmsNotifier extends Notifier {
  protected deliver(to: string, text: string) {
    console.log(`📱 ${to}: ${text.slice(0, 160)}`);
  }
}

class WhatsAppNotifier extends Notifier {
  protected deliver(to: string, text: string) {
    console.log(`💬 ${to}: ${text}`);
  }
}

function notifyOrderCreated(notifiers: Notifier[], to: string) {
  for (const n of notifiers) {
    n.send(to, "Your order #123 is confirmed"); // Polymorphism
  }
}

notifyOrderCreated(
  [new EmailNotifier(), new SmsNotifier(), new WhatsAppNotifier()],
  "ahmed"
);
```

Output:

```
📧 ahmed: [MyShop] Your order #123 is confirmed
📱 ahmed: [MyShop] Your order #123 is confirmed
💬 ahmed: [MyShop] Your order #123 is confirmed
```

| Pillar | Where |
|---|---|
| Encapsulation | `sentCount` is private, only `send()` changes it |
| Abstraction | `Notifier` shows one method, `send()`. The prefix and counting are hidden |
| Inheritance | Each notifier `extends Notifier` and reuses `send()` |
| Polymorphism | `n.send()` runs a different `deliver()` for each object |

To add Telegram, write a `TelegramNotifier` class. `notifyOrderCreated` doesn't change.

## Short Answers

- **Encapsulation:** Keep data private and change it only through the class's methods.
- **Abstraction:** Hide the details, show only what's needed.
- **Inheritance:** A class reuses another class's code ("is a").
- **Polymorphism:** Same call, different behavior depending on the object.
- **Abstraction + Polymorphism:** Abstraction defines the contract, polymorphism lets each class fulfill it in its own way.
