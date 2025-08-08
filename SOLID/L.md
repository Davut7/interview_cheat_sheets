Liskov substitution - Объекты базового класса должны быть заменяемыми объектами его производных классов без нарушения логики работы программы

```
// Интерфейс для обработки платежей
interface PaymentProcessor {
  processPayment(amount: number): Promise<string>;
}

// Реализация для оплаты кредитной картой
@Injectable()
class CreditCardPaymentProcessor implements PaymentProcessor {
  async processPayment(amount: number): Promise<string> {
    return `Processed ${amount} via Credit Card`;
  }
}

// Реализация для оплаты через PayPal
@Injectable()
class PayPalPaymentProcessor implements PaymentProcessor {
  async processPayment(amount: number): Promise<string> {
    return `Processed ${amount} via PayPal`;
  }
}

// Сервис для оформления заказа
@Injectable()
class OrderService {
  constructor(private readonly paymentProcessor: PaymentProcessor) {}

  async createOrder(amount: number): Promise<string> {
    return await this.paymentProcessor.processPayment(amount);
  }
}

// Модуль NestJS
@Module({
  providers: [
    OrderService,
    { provide: 'PaymentProcessor', useClass: CreditCardPaymentProcessor }, // Можно заменить на PayPalPaymentProcessor
  ],
})
class OrderModule {}
```