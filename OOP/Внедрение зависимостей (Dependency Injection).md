**Dependency Injection** - паттерн проектирования, при котором зависимости передаются в объект извне, а не создаются внутри него.


```
// Плохой пример - жесткие зависимости
class BadEmailService {
    private smtp: any;
    
    constructor() {
        // Создаем зависимость внутри класса - плохо
        this.smtp = new SMTPService("gmail.com", 587);
    }
    
    send(to: string, message: string): void {
        this.smtp.send(to, message);
    }
}

// Хороший пример - внедрение зависимостей
interface EmailProvider {
    send(to: string, message: string): Promise<boolean>;
}

class SMTPService implements EmailProvider {
    constructor(private host: string, private port: number) {}
    
    async send(to: string, message: string): Promise<boolean> {
        console.log(`Отправка через SMTP ${this.host}:${this.port} для ${to}: ${message}`);
        return true;
    }
}

class SendGridService implements EmailProvider {
    constructor(private apiKey: string) {}
    
    async send(to: string, message: string): Promise<boolean> {
        console.log(`Отправка через SendGrid API для ${to}: ${message}`);
        return true;
    }
}

// Сервис с внедрением зависимости
class EmailService {
    constructor(private emailProvider: EmailProvider) {}
    
    async sendWelcomeEmail(userEmail: string, userName: string): Promise<void> {
        const message = `Добро пожаловать, ${userName}!`;
        const success = await this.emailProvider.send(userEmail, message);
        
        if (success) {
            console.log("Email отправлен успешно");
        } else {
            console.log("Ошибка отправки email");
        }
    }
}

// Простой DI контейнер
class DIContainer {
    private services = new Map<string, any>();
    
    register<T>(name: string, instance: T): void {
        this.services.set(name, instance);
    }
    
    resolve<T>(name: string): T {
        const service = this.services.get(name);
        if (!service) {
            throw new Error(`Сервис ${name} не зарегистрирован`);
        }
        return service;
    }
}

// Использование
const container = new DIContainer();

// Регистрируем зависимости
const smtpProvider = new SMTPService("smtp.gmail.com", 587);
const sendGridProvider = new SendGridService("api-key-123");

container.register("smtpEmail", new EmailService(smtpProvider));
container.register("sendGridEmail", new EmailService(sendGridProvider));

// Используем
const emailService = container.resolve<EmailService>("smtpEmail");
emailService.sendWelcomeEmail("user@example.com", "Иван");

// Decorator-based DI (упрощенная версия)
const Injectable = (token: string) => {
    return function (constructor: any) {
        constructor.token = token;
        return constructor;
    };
};

@Injectable("UserService")
class UserService {
    constructor(private emailService: EmailService) {}
    
    async registerUser(email: string, name: string): Promise<void> {
        // Логика регистрации пользователя
        console.log(`Регистрируем пользователя: ${name}`);
        await this.emailService.sendWelcomeEmail(email, name);
    }
}
```