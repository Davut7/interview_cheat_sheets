Dependency inversion - Модули высокого уровня не должны зависеть от модулей низкого уровня; оба должны зависеть от абстракций. Абстракции не должны зависеть от конкретных реализаций.

```
// Интерфейс для логирования
interface Logger {
  log(message: string): void;
}

// Реализация для логирования в консоль
@Injectable()
class ConsoleLogger implements Logger {
  log(message: string): void {
    console.log(`Console log: ${message}`);
  }
}

// Реализация для логирования в файл
@Injectable()
class FileLogger implements Logger {
  log(message: string): void {
    console.log(`File log: ${message}`);
  }
}

// Высокоуровневый сервис, зависящий от абстракции
@Injectable()
class UserService {
  constructor(private readonly logger: Logger) {}

  async createUser(email: string, name: string): Promise<void> {
    this.logger.log(`Creating user: ${name} with email: ${email}`);
    // Логика создания пользователя
  }
}

// Модуль NestJS
@Module({
  providers: [
    UserService,
    { provide: 'Logger', useClass: ConsoleLogger }, // Можно заменить на FileLogger
  ],
})
class UserModule {}
```