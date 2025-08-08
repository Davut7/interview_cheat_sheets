**Singleton** - паттерн проектирования, гарантирующий существование только одного экземпляра класс
```
class DatabaseConnection {
    private static instance: DatabaseConnection;
    private connectionString: string;
    private isConnected: boolean = false;
    
    // Приватный конструктор предотвращает создание экземпляров извне
    private constructor() {
        this.connectionString = "postgresql://localhost:5432/mydb";
    }
    
    // Статический метод для получения единственного экземпляра
    public static getInstance(): DatabaseConnection {
        if (!DatabaseConnection.instance) {
            DatabaseConnection.instance = new DatabaseConnection();
        }
        return DatabaseConnection.instance;
    }
    
    public connect(): void {
        if (!this.isConnected) {
            console.log(`Подключение к БД: ${this.connectionString}`);
            this.isConnected = true;
        } else {
            console.log("Уже подключено к БД");
        }
    }
    
    public disconnect(): void {
        if (this.isConnected) {
            console.log("Отключение от БД");
            this.isConnected = false;
        }
    }
    
    public query(sql: string): void {
        if (this.isConnected) {
            console.log(`Выполняем запрос: ${sql}`);
        } else {
            console.log("Сначала подключитесь к БД");
        }
    }
}

// Улучшенная версия Singleton с lazy initialization и thread safety
class Logger {
    private static instance: Logger | null = null;
    private logs: string[] = [];
    
    private constructor() {}
    
    public static getInstance(): Logger {
        if (Logger.instance === null) {
            Logger.instance = new Logger();
        }
        return Logger.instance;
    }
    
    public log(message: string, level: 'INFO' | 'WARNING' | 'ERROR' = 'INFO'): void {
        const timestamp = new Date().toISOString();
        const logEntry = `[${timestamp}] ${level}: ${message}`;
        this.logs.push(logEntry);
        console.log(logEntry);
    }
    
    public getLogs(): string[] {
        return [...this.logs];
    }
    
    public clearLogs(): void {
        this.logs = [];
    }
}

// Использование Singleton
const db1 = DatabaseConnection.getInstance();
const db2 = DatabaseConnection.getInstance();

console.log(db1 === db2); // true - один и тот же экземпляр

db1.connect();
db2.query("SELECT * FROM users"); // Работает, т.к. это тот же экземпляр

const logger1 = Logger.getInstance();
const logger2 = Logger.getInstance();

console.log(logger1 === logger2); // true

logger1.log("Приложение запущено");
logger2.log("Пользователь вошел в систему", "INFO");
logger1.log("Ошибка подключения к API", "ERROR");

// Все логи будут в одном месте
console.log(logger2.getLogs());

// Singleton с использованием модуля (альтернативный подход)
class ConfigManager {
    private static instance: ConfigManager;
    private config: Map<string, any> = new Map();
    
    private constructor() {
        // Загружаем конфигурацию
        this.loadConfig();
    }
    
    public static getInstance(): ConfigManager {
        if (!ConfigManager.instance) {
            ConfigManager.instance = new ConfigManager();
        }
        return ConfigManager.instance;
    }
    
    private loadConfig(): void {
        // Имитация загрузки конфига
        this.config.set("apiUrl", "https://api.example.com");
        this.config.set("timeout", 5000);
        this.config.set("retries", 3);
    }
    
    public get(key: string): any {
        return this.config.get(key);
    }
    
    public set(key: string, value: any): void {
        this.config.set(key, value);
    }
}

// Использование
const config = ConfigManager.getInstance();
console.log(config.get("apiUrl")); // https://api.example.com
config.set("debug", true);

const anotherConfigRef = ConfigManager.getInstance();
console.log(anotherConfigRef.get("debug")); // true - тот же экземпляр
```