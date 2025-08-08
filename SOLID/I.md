Interface segregation - Клиенты не должны быть вынуждены реализовывать интерфейсы, которые они не используют. Предпочтительнее иметь несколько специализированных интерфейсов, чем один универсальный.


```
// Интерфейс только для чтения данных пользователя
interface UserReader {
  getUserById(id: string): Promise<User>;
}

// Интерфейс только для записи данных пользователя
interface UserWriter {
  saveUser(user: User): Promise<void>;
}

// Модель пользователя
class User {
  constructor(public id: string, public email: string, public name: string) {}
}

// Сервис только для чтения
@Injectable()
class UserReaderService implements UserReader {
  async getUserById(id: string): Promise<User> {
    return new User(id, "user@example.com", "John Doe");
  }
}

// Сервис только для записи
@Injectable()
class UserWriterService implements UserWriter {
  async saveUser(user: User): Promise<void> {
    console.log(`Saved user: ${user.name}`);
  }
}

// Модуль NestJS
@Module({
  providers: [UserReaderService, UserWriterService],
})
class UserModule {}
```
