---

## 📦 Sakoo\Framework\Core\Handler

### 🟩 ErrorFormatter

#### How to use the Class: `$errorFormatter = new ErrorFormatter($errorNumber, $errorString, $errorFile, $errorLine);`

PHP Docs will appear here

<br>

#### 🟢 ```public __toString(): string```

PHP Docs will appear here

<br>

### 🟩 ExceptionHandler

#### 🟢 ```public __invoke($exception)```

PHP Docs will appear here

<br>

### 🟩 ErrorHandler

#### 🟢 ```public __invoke($errorNumber, $errorString, $errorFile, $errorLine)```

PHP Docs will appear here

<br>

---

## 📦 Sakoo\Framework\Core\Logger

### 🟩 FileLogger

#### 🟢 ```public log($level, Stringable|string $message, array $context): void```

PHP Docs will appear here

<br>

### 🟩 LogFormatter

#### How to use the Class: `$logFormatter = new LogFormatter(string $level, string $message, string $mode, string $env);`

PHP Docs will appear here

<br>

#### 🟢 ```public __toString(): string```

PHP Docs will appear here

<br>

---

## 📦 Sakoo\Framework\Core\VarDump

### 🟩 VarDump

#### How to use the Class: `$varDump = new VarDump(mixed $value);`

PHP Docs will appear here

<br>

#### 🟢 ```public dump(): void```

PHP Docs will appear here

<br>

#### 🟢 ```public dieDump(): never```

PHP Docs will appear here

<br>

#### 🟢 ```public __toString(): string```

PHP Docs will appear here

<br>

---

## 📦 Sakoo\Framework\Core\Watcher

### 🟩 Watcher

#### How to use the Class: `$watcher = new Watcher(WatcherDriver $driver);`

PHP Docs will appear here

<br>

#### 🟢 ```public watch(Finder $finder, FileSystemAction $callback): self```

PHP Docs will appear here

<br>

#### 🟢 ```public run(): void```

PHP Docs will appear here

<br>

#### 🟢 ```public check(): void```

PHP Docs will appear here

<br>

### 🟩 EventTypes

#### 🟢 ```public static cases(): array```

PHP Docs will appear here

<br>

---

## 📦 Sakoo\Framework\Core\Watcher\Inotify

### 🟩 Event

#### How to use the Class: `$event = new Event(File $file, array $event);`

PHP Docs will appear here

<br>

#### 🟢 ```public getFile(): File```

PHP Docs will appear here

<br>

#### 🟢 ```public getHandlerId(): int```

PHP Docs will appear here

<br>

#### 🟢 ```public getType(): EventTypes```

PHP Docs will appear here

<br>

#### 🟢 ```public getGroupId()```

PHP Docs will appear here

<br>

#### 🟢 ```public getName(): string```

PHP Docs will appear here

<br>

### 🟩 File

#### How to use the Class: `$file = new File(int $id, string $path, FileSystemAction $callback);`

PHP Docs will appear here

<br>

#### 🟢 ```public getId(): int```

PHP Docs will appear here

<br>

#### 🟢 ```public getCallback(): FileSystemAction```

PHP Docs will appear here

<br>

#### 🟢 ```public getPath(): string```

PHP Docs will appear here

<br>

#### 🟢 ```public getLocker(): Locker```

PHP Docs will appear here

<br>

### 🟩 Inotify

#### How to use the Class: `$inotify = new Inotify();`

PHP Docs will appear here

<br>

#### 🟢 ```public watch(string $file, FileSystemAction $callback): void```

PHP Docs will appear here

<br>

#### 🟢 ```public wait(): Iteratable```

PHP Docs will appear here

<br>

#### 🟢 ```public blind($id): bool```

PHP Docs will appear here

<br>

---

## 📦 Sakoo\Framework\Core\Markdown

### 🟩 Markdown

#### How to use the Class: `$markdown = new Markdown();`

PHP Docs will appear here

<br>

#### 🟢 ```public write(string $value): void```

PHP Docs will appear here

<br>

#### 🟢 ```public writeLine(string $value): void```

PHP Docs will appear here

<br>

#### 🟢 ```public br(): void```

PHP Docs will appear here

<br>

#### 🟢 ```public fbr(): void```

PHP Docs will appear here

<br>

#### 🟢 ```public callout(string $value): void```

PHP Docs will appear here

<br>

#### 🟢 ```public h1(string $value): void```

PHP Docs will appear here

<br>

#### 🟢 ```public h2(string $value): void```

PHP Docs will appear here

<br>

#### 🟢 ```public h3(string $value): void```

PHP Docs will appear here

<br>

#### 🟢 ```public h4(string $value): void```

PHP Docs will appear here

<br>

#### 🟢 ```public h5(string $value): void```

PHP Docs will appear here

<br>

#### 🟢 ```public h6(string $value): void```

PHP Docs will appear here

<br>

#### 🟢 ```public ul(string $value): void```

PHP Docs will appear here

<br>

#### 🟢 ```public link(string $url, string $text): void```

PHP Docs will appear here

<br>

#### 🟢 ```public image(string $path, string $alt): void```

PHP Docs will appear here

<br>

#### 🟢 ```public checklist(string $value, bool $checked): void```

PHP Docs will appear here

<br>

#### 🟢 ```public hr(): void```

PHP Docs will appear here

<br>

#### 🟢 ```public code(string $value): void```

PHP Docs will appear here

<br>

#### 🟢 ```public inlineCode(string $value): void```

PHP Docs will appear here

<br>

#### 🟢 ```public get(): string```

PHP Docs will appear here

<br>

#### 🟢 ```public __toString(): string```

PHP Docs will appear here

<br>

---

## 📦 Sakoo\Framework\Core\Path

### 🟩 Path

#### 🟢 ```public static getRootDir(): string```

PHP Docs will appear here

<br>

#### 🟢 ```public static getCoreDir(): string```

PHP Docs will appear here

<br>

#### 🟢 ```public static getVendorDir(): string```

PHP Docs will appear here

<br>

#### 🟢 ```public static getStorageDir(): string```

PHP Docs will appear here

<br>

#### 🟢 ```public static getLogsDir(): string```

PHP Docs will appear here

<br>

#### 🟢 ```public static getTempTestDir(): string```

PHP Docs will appear here

<br>

#### 🟢 ```public static getProjectPHPFiles(): Finder```

PHP Docs will appear here

<br>

#### 🟢 ```public static getCorePHPFiles(array|string $exclude): Finder```

PHP Docs will appear here

<br>

---

## 📦 Sakoo\Framework\Core\FileSystem\Storages\Local

### 🟩 Local

#### How to use the Class: `$local = new Local(string $path);`

PHP Docs will appear here

<br>

#### 🟢 ```public create(bool $asDirectory): bool```

PHP Docs will appear here

<br>

#### 🟢 ```public mkdir(bool $recursive): bool```

PHP Docs will appear here

<br>

#### 🟢 ```public exists(): bool```

PHP Docs will appear here

<br>

#### 🟢 ```public remove(): bool```

PHP Docs will appear here

<br>

#### 🟢 ```public isDir(): bool```

PHP Docs will appear here

<br>

#### 🟢 ```public move(string $to): bool```

PHP Docs will appear here

<br>

#### 🟢 ```public copy(string $to): bool```

PHP Docs will appear here

<br>

#### 🟢 ```public parentDir(): string```

PHP Docs will appear here

<br>

#### 🟢 ```public rename(string $to): bool```

PHP Docs will appear here

<br>

#### 🟢 ```public files(): array```

PHP Docs will appear here

<br>

#### 🟢 ```public write(string $data): bool```

PHP Docs will appear here

<br>

#### 🟢 ```public append(string $data): bool```

PHP Docs will appear here

<br>

#### 🟢 ```public readLines(): array|false```

PHP Docs will appear here

<br>

#### 🟢 ```public setPermission(string|int $permission): bool```

PHP Docs will appear here

<br>

#### 🟢 ```public getPermission(): mixed```

PHP Docs will appear here

<br>

#### 🟢 ```public getPath(): string```

PHP Docs will appear here

<br>

---

## 📦 Sakoo\Framework\Core\FileSystem

### 🟩 File

#### 🟢 ```public static open(Disk $storage, string $path): Storage```

PHP Docs will appear here

<br>

#### How to use the Class: `$file = new File(string $path, Disk $storage);`

PHP Docs will appear here

<br>

### 🟩 Disk

#### 🟢 ```public static cases(): array```

PHP Docs will appear here

<br>

#### 🟢 ```public static from(string|int $value): static```

PHP Docs will appear here

<br>

#### 🟢 ```public static tryFrom(string|int $value): static```

PHP Docs will appear here

<br>

### 🟩 Permission

#### 🟢 ```public static allNothing(): string```

PHP Docs will appear here

<br>

#### 🟢 ```public static allExecute(): string```

PHP Docs will appear here

<br>

#### 🟢 ```public static allWrite(): string```

PHP Docs will appear here

<br>

#### 🟢 ```public static allExecuteWrite(): string```

PHP Docs will appear here

<br>

#### 🟢 ```public static allRead(): string```

PHP Docs will appear here

<br>

#### 🟢 ```public static allExecuteRead(): string```

PHP Docs will appear here

<br>

#### 🟢 ```public static allWriteRead(): string```

PHP Docs will appear here

<br>

#### 🟢 ```public static allExecuteWriteRead(): string```

PHP Docs will appear here

<br>

#### 🟢 ```public static getExecutables(): array```

PHP Docs will appear here

<br>

#### 🟢 ```public static getNotExecutables(): array```

PHP Docs will appear here

<br>

#### 🟢 ```public static getWritables(): array```

PHP Docs will appear here

<br>

#### 🟢 ```public static getNotWritables(): array```

PHP Docs will appear here

<br>

#### 🟢 ```public static getReadables(): array```

PHP Docs will appear here

<br>

#### 🟢 ```public static getNotReadables(): array```

PHP Docs will appear here

<br>

#### 🟢 ```public static make(int $user, int $group, int $others): string```

PHP Docs will appear here

<br>

#### 🟢 ```public static getFileDefault(): string```

PHP Docs will appear here

<br>

#### 🟢 ```public static getDirectoryDefault(): string```

PHP Docs will appear here

<br>

---

## 📦 Sakoo\Framework\Core\Assert

### 🟩 LazyAssertion

#### How to use the Class: `$lazyAssertion = new LazyAssertion();`

PHP Docs will appear here

<br>

#### 🟢 ```public __call(string $name, array $arguments)```

PHP Docs will appear here

<br>

#### 🟢 ```public that(mixed $value, string $chainName): static```


	 * @return AssertionChain
	 

<br>

#### 🟢 ```public validate(): void```

PHP Docs will appear here

<br>

### 🟩 Assert

#### 🟢 ```public static that(mixed $value): AssertionChain```

PHP Docs will appear here

<br>

#### 🟢 ```public static lazy(): LazyAssertion```

PHP Docs will appear here

<br>

#### 🟢 ```public static true(mixed $value, string $message): void```

PHP Docs will appear here

<br>

#### 🟢 ```public static false(mixed $value, string $message): void```

PHP Docs will appear here

<br>

#### 🟢 ```public static bool(mixed $value, string $message): void```

PHP Docs will appear here

<br>

#### 🟢 ```public static notBool(mixed $value, string $message): void```

PHP Docs will appear here

<br>

#### 🟢 ```public static callable(mixed $value, string $message): void```

PHP Docs will appear here

<br>

#### 🟢 ```public static notCallable(mixed $value, string $message): void```

PHP Docs will appear here

<br>

#### 🟢 ```public static dir(string $value, string $message): void```

PHP Docs will appear here

<br>

#### 🟢 ```public static notDir(string $value, string $message): void```

PHP Docs will appear here

<br>

#### 🟢 ```public static file(string $value, string $message): void```

PHP Docs will appear here

<br>

#### 🟢 ```public static notFile(string $value, string $message): void```

PHP Docs will appear here

<br>

#### 🟢 ```public static link(string $value, string $message): void```

PHP Docs will appear here

<br>

#### 🟢 ```public static notLink(string $value, string $message): void```

PHP Docs will appear here

<br>

#### 🟢 ```public static uploadedFile(string $value, string $message): void```

PHP Docs will appear here

<br>

#### 🟢 ```public static notUploadedFile(string $value, string $message): void```

PHP Docs will appear here

<br>

#### 🟢 ```public static executableFile(string $value, string $message): void```

PHP Docs will appear here

<br>

#### 🟢 ```public static notExecutableFile(string $value, string $message): void```

PHP Docs will appear here

<br>

#### 🟢 ```public static writableFile(string $value, string $message): void```

PHP Docs will appear here

<br>

#### 🟢 ```public static notWritableFile(string $value, string $message): void```

PHP Docs will appear here

<br>

#### 🟢 ```public static readableFile(string $value, string $message): void```

PHP Docs will appear here

<br>

#### 🟢 ```public static notReadableFile(string $value, string $message): void```

PHP Docs will appear here

<br>

#### 🟢 ```public static exists(string $value, string $message): void```

PHP Docs will appear here

<br>

#### 🟢 ```public static notExists(string $value, string $message): void```

PHP Docs will appear here

<br>

#### 🟢 ```public static length(string $value, int $length, string $message): void```

PHP Docs will appear here

<br>

#### 🟢 ```public static count(Countable|array $value, int $count, string $message): void```

PHP Docs will appear here

<br>

#### 🟢 ```public static equals(mixed $value, mixed $expected, string $message): void```

PHP Docs will appear here

<br>

#### 🟢 ```public static notEquals(mixed $value, mixed $expected, string $message): void```

PHP Docs will appear here

<br>

#### 🟢 ```public static same(mixed $value, mixed $expected, string $message): void```

PHP Docs will appear here

<br>

#### 🟢 ```public static notSame(mixed $value, mixed $expected, string $message): void```

PHP Docs will appear here

<br>

#### 🟢 ```public static empty(mixed $value, string $message): void```

PHP Docs will appear here

<br>

#### 🟢 ```public static notEmpty(mixed $value, string $message): void```

PHP Docs will appear here

<br>

#### 🟢 ```public static null(mixed $value, string $message): void```

PHP Docs will appear here

<br>

#### 🟢 ```public static notNull(mixed $value, string $message): void```

PHP Docs will appear here

<br>

#### 🟢 ```public static numeric(mixed $value, string $message): void```

PHP Docs will appear here

<br>

#### 🟢 ```public static notNumeric(mixed $value, string $message): void```

PHP Docs will appear here

<br>

#### 🟢 ```public static finite(float $value, string $message): void```

PHP Docs will appear here

<br>

#### 🟢 ```public static infinite(float $value, string $message): void```

PHP Docs will appear here

<br>

#### 🟢 ```public static float(mixed $value, string $message): void```

PHP Docs will appear here

<br>

#### 🟢 ```public static notFloat(mixed $value, string $message): void```

PHP Docs will appear here

<br>

#### 🟢 ```public static int(mixed $value, string $message): void```

PHP Docs will appear here

<br>

#### 🟢 ```public static notInt(mixed $value, string $message): void```

PHP Docs will appear here

<br>

#### 🟢 ```public static greater(int $value, int $expected, string $message): void```

PHP Docs will appear here

<br>

#### 🟢 ```public static greaterOrEquals(int $value, int $expected, string $message): void```

PHP Docs will appear here

<br>

#### 🟢 ```public static lower(int $value, int $expected, string $message): void```

PHP Docs will appear here

<br>

#### 🟢 ```public static lowerOrEquals(int $value, int $expected, string $message): void```

PHP Docs will appear here

<br>

#### 🟢 ```public static object(mixed $value, string $message): void```

PHP Docs will appear here

<br>

#### 🟢 ```public static notObject(mixed $value, string $message): void```

PHP Docs will appear here

<br>

#### 🟢 ```public static instanceOf(mixed $value, string $class, string $message): void```

PHP Docs will appear here

<br>

#### 🟢 ```public static notInstanceOf(mixed $value, string $class, string $message): void```

PHP Docs will appear here

<br>

#### 🟢 ```public static resource(mixed $value, string $message): void```

PHP Docs will appear here

<br>

#### 🟢 ```public static notResource(mixed $value, string $message): void```

PHP Docs will appear here

<br>

#### 🟢 ```public static scalar(mixed $value, string $message): void```

PHP Docs will appear here

<br>

#### 🟢 ```public static notScalar(mixed $value, string $message): void```

PHP Docs will appear here

<br>

#### 🟢 ```public static string(mixed $value, string $message): void```

PHP Docs will appear here

<br>

#### 🟢 ```public static notString(mixed $value, string $message): void```

PHP Docs will appear here

<br>

#### 🟢 ```public static array(mixed $value, string $message): void```

PHP Docs will appear here

<br>

#### 🟢 ```public static notArray(mixed $value, string $message): void```

PHP Docs will appear here

<br>

#### 🟢 ```public static countable(mixed $value, string $message): void```

PHP Docs will appear here

<br>

#### 🟢 ```public static notCountable(mixed $value, string $message): void```

PHP Docs will appear here

<br>

#### 🟢 ```public static iterable(mixed $value, string $message): void```

PHP Docs will appear here

<br>

#### 🟢 ```public static notIterable(mixed $value, string $message): void```

PHP Docs will appear here

<br>

### 🟩 AssertionChain

#### How to use the Class: `$assertionChain = new AssertionChain(mixed $value);`

PHP Docs will appear here

<br>

#### 🟢 ```public __call(string $name, array $arguments)```

PHP Docs will appear here

<br>

---

## 📦 Sakoo\Framework\Core\Assert\Exception

### 🟥 LazyAssertionException

#### 🟢 ```public static init(array $exceptions): static```

PHP Docs will appear here

<br>

### 🟥 InvalidArgumentException

---

## 📦 Sakoo\Framework\Core\Regex

### 🟩 Regex

#### 🟢 ```public static make(): static```

PHP Docs will appear here

<br>

#### 🟢 ```public safeAdd(string $value): static```

PHP Docs will appear here

<br>

#### 🟢 ```public add(string $value): static```

PHP Docs will appear here

<br>

#### 🟢 ```public startOfLine(): static```

PHP Docs will appear here

<br>

#### 🟢 ```public endOfLine(): static```

PHP Docs will appear here

<br>

#### 🟢 ```public startsWith(callable|string $value): static```

PHP Docs will appear here

<br>

#### 🟢 ```public endsWith(callable|string $value): static```

PHP Docs will appear here

<br>

#### 🟢 ```public digit(int $length): static```

PHP Docs will appear here

<br>

#### 🟢 ```public oneOf(array $value): static```

PHP Docs will appear here

<br>

#### 🟢 ```public wrap(callable|string $value, bool $nonCapturing): static```

PHP Docs will appear here

<br>

#### 🟢 ```public bracket(callable|string $value): static```

PHP Docs will appear here

<br>

#### 🟢 ```public maybe(string $value): static```

PHP Docs will appear here

<br>

#### 🟢 ```public anything(): static```

PHP Docs will appear here

<br>

#### 🟢 ```public something(): static```

PHP Docs will appear here

<br>

#### 🟢 ```public unixLineBreak(): static```

PHP Docs will appear here

<br>

#### 🟢 ```public windowsLineBreak(): static```

PHP Docs will appear here

<br>

#### 🟢 ```public tab(): static```

PHP Docs will appear here

<br>

#### 🟢 ```public space(): static```

PHP Docs will appear here

<br>

#### 🟢 ```public word(): static```

PHP Docs will appear here

<br>

#### 🟢 ```public chars($values): static```

PHP Docs will appear here

<br>

#### 🟢 ```public anythingWithout(callable|string $value): static```

PHP Docs will appear here

<br>

#### 🟢 ```public somethingWithout(callable|string $value): static```

PHP Docs will appear here

<br>

#### 🟢 ```public anythingWith(callable|string $value): static```

PHP Docs will appear here

<br>

#### 🟢 ```public somethingWith(callable|string $value): static```

PHP Docs will appear here

<br>

#### 🟢 ```public escapeChars(string $value): string```

PHP Docs will appear here

<br>

#### 🟢 ```public lookahead(callable|string $value): static```

PHP Docs will appear here

<br>

#### 🟢 ```public lookbehind(callable|string $value): static```

PHP Docs will appear here

<br>

#### 🟢 ```public negativeLookahead(callable|string $value): static```

PHP Docs will appear here

<br>

#### 🟢 ```public negativeLookbehind(callable|string $value): static```

PHP Docs will appear here

<br>

#### 🟢 ```public match(string $value): array```

PHP Docs will appear here

<br>

#### 🟢 ```public matchAll(string $value): array```

PHP Docs will appear here

<br>

#### 🟢 ```public test(string $value): bool```

PHP Docs will appear here

<br>

#### 🟢 ```public replace(Stringable|string $string, string $replace): array|string|null```

PHP Docs will appear here

<br>

#### 🟢 ```public split(Stringable|string $subject): array|false```

PHP Docs will appear here

<br>

#### 🟢 ```public get(): string```

PHP Docs will appear here

<br>

#### 🟢 ```public __toString(): string```

PHP Docs will appear here

<br>

### 🟩 RegexHelper

#### 🟢 ```public static findCamelCase(): Regex```

PHP Docs will appear here

<br>

#### 🟢 ```public static getSpaceBetweenWords(): Regex```

PHP Docs will appear here

<br>

#### 🟢 ```public static getSpecialChars(): Regex```

PHP Docs will appear here

<br>

---

## 📦 Sakoo\Framework\Core\Env

### 🟩 Env

#### 🟢 ```public static get(string $key, mixed $default): mixed```

PHP Docs will appear here

<br>

#### 🟢 ```public static load(Storage $file): void```

PHP Docs will appear here

<br>

---

## 📦 Sakoo\Framework\Core

### 🟩 Constants

---

## 📦 Sakoo\Framework\Core\Utilities

### 🟩 Locker

#### 🟢 ```public lock(): void```

PHP Docs will appear here

<br>

#### 🟢 ```public unlock(): void```

PHP Docs will appear here

<br>

#### 🟢 ```public isLocked(): bool```

PHP Docs will appear here

<br>

---

## 📦 Sakoo\Framework\Core\Testing

### 🟩 ExceptionAssertion

#### How to use the Class: `$exceptionAssertion = new ExceptionAssertion($phpunit, $fn);`

PHP Docs will appear here

<br>

#### 🟢 ```public withCode(int $code): static```

PHP Docs will appear here

<br>

#### 🟢 ```public withType(string $type): static```

PHP Docs will appear here

<br>

#### 🟢 ```public withMessage(string $message): static```

PHP Docs will appear here

<br>

#### 🟢 ```public validate(): void```

PHP Docs will appear here

<br>

---

## 📦 Sakoo\Framework\Core\Container

### 🟩 Container

#### How to use the Class: `$container = new Container();`

PHP Docs will appear here

<br>

#### 🟢 ```public get(string $id): object```

PHP Docs will appear here

<br>

#### 🟢 ```public has(string $id): bool```

PHP Docs will appear here

<br>

#### 🟢 ```public bind(string $interface, $factory): void```

PHP Docs will appear here

<br>

#### 🟢 ```public singleton(string $interface, $factory): void```

PHP Docs will appear here

<br>

#### 🟢 ```public resolve(string $interface): object```

PHP Docs will appear here

<br>

#### 🟢 ```public new(string $class): object```

PHP Docs will appear here

<br>

---

## 📦 Sakoo\Framework\Core\Container\Exceptions

### 🟥 TypeMismatchException

### 🟥 ClassNotFoundException

### 🟥 ContainerNotFoundException

#### How to use the Class: `$containerNotFoundException = new ContainerNotFoundException();`

PHP Docs will appear here

<br>

### 🟥 ClassNotInstantiableException

---

## 📦 Sakoo\Framework\Core\Container\Parameter

### 🟩 ParameterSet

#### How to use the Class: `$parameterSet = new ParameterSet(Container $container);`

PHP Docs will appear here

<br>

#### 🟢 ```public resolve(array $parameters): array```

PHP Docs will appear here

<br>

### 🟩 Parameter

#### How to use the Class: `$parameter = new Parameter(Container $container);`

PHP Docs will appear here

<br>

#### 🟢 ```public resolve(ReflectionParameter $parameter): mixed```

PHP Docs will appear here

<br>

---

## 📦 Sakoo\Framework\Core\Doc

### 🟩 Doc

#### How to use the Class: `$doc = new Doc(Finder $finder, Formatter $formatter, Storage $docFile);`

PHP Docs will appear here

<br>

#### 🟢 ```public generate(): void```

PHP Docs will appear here

<br>

---

## 📦 Sakoo\Framework\Core\Doc\Formatters

### 🟩 ClassBasedFormatter

#### 🟢 ```public format(array $data): string```

PHP Docs will appear here

<br>

### 🟩 NamespaceBasedFormatter

#### 🟢 ```public format(array $data): string```

PHP Docs will appear here

<br>

### 🟩 TocFormatter

#### 🟢 ```public format(array $data): string```

PHP Docs will appear here

<br>

---

## 📦 Sakoo\Framework\Core\Profiler

### 🟩 Profiler

#### How to use the Class: `$profiler = new Profiler(ClockInterface $clock);`

PHP Docs will appear here

<br>

#### 🟢 ```public elapsedTime(): int```

PHP Docs will appear here

<br>

---

## 📦 Sakoo\Framework\Core\Set

### 🟩 Set

#### How to use the Class: `$set = new Set(array $items);`

PHP Docs will appear here

<br>

#### 🟢 ```public __get(string $name): mixed```

PHP Docs will appear here

<br>

#### 🟢 ```public __set(string $name, $value): void```

PHP Docs will appear here

<br>

#### 🟢 ```public exists($name): bool```

PHP Docs will appear here

<br>

#### 🟢 ```public count(): int```

PHP Docs will appear here

<br>

#### 🟢 ```public each($callback): void```

PHP Docs will appear here

<br>

#### 🟢 ```public map($callback): static```

PHP Docs will appear here

<br>

#### 🟢 ```public pluck($key): static```

PHP Docs will appear here

<br>

#### 🟢 ```public add($key, $value): static```

PHP Docs will appear here

<br>

#### 🟢 ```public remove($key): static```

PHP Docs will appear here

<br>

#### 🟢 ```public get($key, $default): mixed```

PHP Docs will appear here

<br>

#### 🟢 ```public toArray(): array```

PHP Docs will appear here

<br>

#### 🟢 ```public getIterator(): ArrayIterator```

PHP Docs will appear here

<br>

#### 🟢 ```public first(): mixed```

PHP Docs will appear here

<br>

#### 🟢 ```public second(): mixed```

PHP Docs will appear here

<br>

#### 🟢 ```public third(): mixed```

PHP Docs will appear here

<br>

#### 🟢 ```public fourth(): mixed```

PHP Docs will appear here

<br>

#### 🟢 ```public fifth(): mixed```

PHP Docs will appear here

<br>

#### 🟢 ```public sixth(): mixed```

PHP Docs will appear here

<br>

#### 🟢 ```public seventh(): mixed```

PHP Docs will appear here

<br>

#### 🟢 ```public eighth(): mixed```

PHP Docs will appear here

<br>

#### 🟢 ```public ninth(): mixed```

PHP Docs will appear here

<br>

#### 🟢 ```public tenth(): mixed```

PHP Docs will appear here

<br>

---

## 📦 Sakoo\Framework\Core\Exception

### 🟩 Exception

---

## 📦 Sakoo\Framework\Core\Str

### 🟩 Str

#### How to use the Class: `$str = new Str(string $value);`

PHP Docs will appear here

<br>

#### 🟢 ```public length(): int```

PHP Docs will appear here

<br>

#### 🟢 ```public uppercaseWords(): static```

PHP Docs will appear here

<br>

#### 🟢 ```public uppercase(): static```

PHP Docs will appear here

<br>

#### 🟢 ```public lowercase(): static```

PHP Docs will appear here

<br>

#### 🟢 ```public upperFirst(): static```

PHP Docs will appear here

<br>

#### 🟢 ```public lowerFirst(): static```

PHP Docs will appear here

<br>

#### 🟢 ```public reverse(): static```

PHP Docs will appear here

<br>

#### 🟢 ```public contains(string $substring): bool```

PHP Docs will appear here

<br>

#### 🟢 ```public replace(string $search, string $replace): static```

PHP Docs will appear here

<br>

#### 🟢 ```public trim(): static```

PHP Docs will appear here

<br>

#### 🟢 ```public slug(): static```

PHP Docs will appear here

<br>

#### 🟢 ```public camelCase(): static```

PHP Docs will appear here

<br>

#### 🟢 ```public get(): string```

PHP Docs will appear here

<br>

#### 🟢 ```public __toString(): string```

PHP Docs will appear here

<br>

---

## 📦 Sakoo\Framework\Core\Kernel

### 🟩 Mode

#### 🟢 ```public static cases(): array```

PHP Docs will appear here

<br>

#### 🟢 ```public static from(string|int $value): static```

PHP Docs will appear here

<br>

#### 🟢 ```public static tryFrom(string|int $value): static```

PHP Docs will appear here

<br>

### 🟩 Environment

#### 🟢 ```public static cases(): array```

PHP Docs will appear here

<br>

#### 🟢 ```public static from(string|int $value): static```

PHP Docs will appear here

<br>

#### 🟢 ```public static tryFrom(string|int $value): static```

PHP Docs will appear here

<br>

### 🟩 Kernel

#### 🟢 ```public static prepare(Mode $mode, Environment $environment): static```

PHP Docs will appear here

<br>

#### 🟢 ```public static getInstance(): static```

PHP Docs will appear here

<br>

#### 🟢 ```public run(): void```

PHP Docs will appear here

<br>

#### 🟢 ```public getMode(): Mode```

PHP Docs will appear here

<br>

#### 🟢 ```public getEnvironment(): Environment```

PHP Docs will appear here

<br>

#### 🟢 ```public getProfiler(): ProfilerInterface```

PHP Docs will appear here

<br>

#### 🟢 ```public getContainer(): ContainerInterface```

PHP Docs will appear here

<br>

#### 🟢 ```public setExceptionHandler(callable $handler): static```

PHP Docs will appear here

<br>

#### 🟢 ```public setErrorHandler(callable $handler): static```

PHP Docs will appear here

<br>

#### 🟢 ```public setServerTimezone(string $timezone): static```

PHP Docs will appear here

<br>

#### 🟢 ```public setServiceLoaders(array $serviceLoaders): static```

PHP Docs will appear here

<br>

#### 🟢 ```public isInTestMode(): bool```

PHP Docs will appear here

<br>

#### 🟢 ```public isInHttpMode(): bool```

PHP Docs will appear here

<br>

#### 🟢 ```public isInConsoleMode(): bool```

PHP Docs will appear here

<br>

#### 🟢 ```public isInDebugEnv(): bool```

PHP Docs will appear here

<br>

#### 🟢 ```public isInProductionEnv(): bool```

PHP Docs will appear here

<br>

---

## 📦 Sakoo\Framework\Core\Kernel\Exceptions

### 🟥 KernelTwiceCallException

---

## 📦 Sakoo\Framework\Core\Clock\Exceptions

### 🟥 ClockTestModeException

---

## 📦 Sakoo\Framework\Core\Clock

### 🟩 Clock

#### 🟢 ```public static setTestNow(string $datetime): void```

PHP Docs will appear here

<br>

#### 🟢 ```public now(): DateTimeImmutable```


	 * @throws \Exception
	 

<br>

---

## 📦 Sakoo\Framework\Core\ServiceLoader

### 🟩 MainServiceLoader

#### 🟢 ```public load(Container $container): void```

PHP Docs will appear here

<br>

### 🟩 WatcherServiceLoader

#### 🟢 ```public load(Container $container): void```

PHP Docs will appear here

<br>

---

## 📦 Sakoo\Framework\Core\Console

### 🟩 Assistant

#### How to use the Class: `$assistant = new Assistant(Application $console);`

PHP Docs will appear here

<br>

---

## 📦 Sakoo\Framework\Core\Console\WatcherActions

### 🟩 PhpBundler

#### How to use the Class: `$phpBundler = new PhpBundler(SymfonyStyle $style);`

PHP Docs will appear here

<br>

#### 🟢 ```public fileModified(Event $event)```

PHP Docs will appear here

<br>

#### 🟢 ```public fileMoved(Event $event)```

PHP Docs will appear here

<br>

#### 🟢 ```public fileDeleted(Event $event)```

PHP Docs will appear here

<br>

---

## 📦 Sakoo\Framework\Core\Console\Commands

### 🟩 ZenCommand

#### 🟢 ```public execute(InputInterface $input, OutputInterface $output): int```

PHP Docs will appear here

<br>

### 🟩 DocGenCommand

#### 🟢 ```protected execute(InputInterface $input, OutputInterface $output): int```

PHP Docs will appear here

<br>

### 🟩 WatchCommand

#### 🟢 ```public execute(InputInterface $input, OutputInterface $output): int```

PHP Docs will appear here

<br>

