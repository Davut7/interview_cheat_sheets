Open-closed - Модули и классы должны быть открыты для расширения (добавления нового функционала), но закрыты для модификации (изменения существующего кода)

```
// Интерфейс для уведомлений
interface NotificationService {
  send(to: string, message: string): Promise<void>;
}

// Реализация для отправки email
@Injectable()
class EmailNotificationService implements NotificationService {
  async send(to: string, message: string): Promise<void> {
    console.log(`Sending email to ${to}: ${message}`);
  }
}

// Реализация для отправки SMS (расширение без изменения кода)
@Injectable()
class SmsNotificationService implements NotificationService {
  async send(to: string, message: string): Promise<void> {
    console.log(`Sending SMS to ${to}: ${message}`);
  }
}

// Сервис, использующий уведомления
@Injectable()
class NotificationManager {
  constructor(private readonly notificationService: NotificationService) {}

  async notifyUser(to: string, message: string): Promise<void> {
    await this.notificationService.send(to, message);
  }
}

// Модуль NestJS
@Module({
  providers: [
    NotificationManager,
    { provide: 'NotificationService', useClass: EmailNotificationService }, // Можно заменить на SmsNotificationService
  ],
})
class NotificationModule {}
```