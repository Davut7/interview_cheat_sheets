Single Responsibility. 
Класс или модуль должен иметь только одну ответственность, и все его методы и данные должны быть инкапсулированы для выполнения этой ответственности.

```
// Интерфейс для репозитория пользователей
interface UserRepository {
  save(user: User): Promise<void>;
}

// Модель пользователя
class User {
  constructor(public id: string, public email: string, public name: string) {}
}

// Класс для сохранения пользователя (отвечает только за сохранение)
@Injectable()
class UserRepositoryImpl implements UserRepository {
  async save(user: User): Promise<void> {
    console.log(`Saving user: ${user.name} with email: ${user.email}`);
    // Логика сохранения в базу данных
  }
}

// Класс для отправки письма (отвечает только за отправку email)
@Injectable()
class EmailSender {
  async sendWelcomeEmail(email: string, name: string): Promise<void> {
    console.log(`Sending welcome email to ${email}: Hello, ${name}!`);
    // Логика отправки письма
  }
}

// Модуль NestJS
@Module({
  providers: [UserRepositoryImpl, EmailSender],
})
class UserModule {}
```