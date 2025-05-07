# 📚 Documentation

## 📦 Sakoo\Framework\Core\Assert

### 🟢 Assert

---

##### Contract

```php
public static function that(mixed $value): AssertionChain
```

##### Usage

```php
Assert::that($value)
```

<sub><sup>PHP Docs will appear here for describing methods functionality and their signature</sup></sub>

<br>

---

##### Contract

```php
public static function lazy(): LazyAssertion
```

##### Usage

```php
Assert::lazy()
```

<sub><sup>PHP Docs will appear here for describing methods functionality and their signature</sup></sub>

<br>

---

##### Contract

```php
protected static function throwIf(bool $condition, string $message): void
```

##### Usage

```php
Assert::throwIf($condition, $message)
```

<sub><sup>
	 * @throws InvalidArgumentException
	 </sup></sub>

<br>

---

##### Contract

```php
protected static function throwUnless(bool $condition, string $message): void
```

##### Usage

```php
Assert::throwUnless($condition, $message)
```

<sub><sup>
	 * @throws InvalidArgumentException
	 </sup></sub>

<br>

---

##### Contract

```php
public static function true(mixed $value, string $message): void
```

##### Usage

```php
Assert::true($value, $message)
```

<sub><sup>PHP Docs will appear here for describing methods functionality and their signature</sup></sub>

<br>

---

##### Contract

```php
public static function false(mixed $value, string $message): void
```

##### Usage

```php
Assert::false($value, $message)
```

<sub><sup>PHP Docs will appear here for describing methods functionality and their signature</sup></sub>

<br>

---

##### Contract

```php
public static function bool(mixed $value, string $message): void
```

##### Usage

```php
Assert::bool($value, $message)
```

<sub><sup>PHP Docs will appear here for describing methods functionality and their signature</sup></sub>

<br>

---

##### Contract

```php
public static function notBool(mixed $value, string $message): void
```

##### Usage

```php
Assert::notBool($value, $message)
```

<sub><sup>PHP Docs will appear here for describing methods functionality and their signature</sup></sub>

<br>

---

##### Contract

```php
public static function callable(mixed $value, string $message): void
```

##### Usage

```php
Assert::callable($value, $message)
```

<sub><sup>PHP Docs will appear here for describing methods functionality and their signature</sup></sub>

<br>

---

##### Contract

```php
public static function notCallable(mixed $value, string $message): void
```

##### Usage

```php
Assert::notCallable($value, $message)
```

<sub><sup>PHP Docs will appear here for describing methods functionality and their signature</sup></sub>

<br>

---

##### Contract

```php
public static function dir(string $value, string $message): void
```

##### Usage

```php
Assert::dir($value, $message)
```

<sub><sup>PHP Docs will appear here for describing methods functionality and their signature</sup></sub>

<br>

---

##### Contract

```php
public static function notDir(string $value, string $message): void
```

##### Usage

```php
Assert::notDir($value, $message)
```

<sub><sup>PHP Docs will appear here for describing methods functionality and their signature</sup></sub>

<br>

---

##### Contract

```php
public static function file(string $value, string $message): void
```

##### Usage

```php
Assert::file($value, $message)
```

<sub><sup>PHP Docs will appear here for describing methods functionality and their signature</sup></sub>

<br>

---

##### Contract

```php
public static function notFile(string $value, string $message): void
```

##### Usage

```php
Assert::notFile($value, $message)
```

<sub><sup>PHP Docs will appear here for describing methods functionality and their signature</sup></sub>

<br>

---

##### Contract

```php
public static function link(string $value, string $message): void
```

##### Usage

```php
Assert::link($value, $message)
```

<sub><sup>PHP Docs will appear here for describing methods functionality and their signature</sup></sub>

<br>

---

##### Contract

```php
public static function notLink(string $value, string $message): void
```

##### Usage

```php
Assert::notLink($value, $message)
```

<sub><sup>PHP Docs will appear here for describing methods functionality and their signature</sup></sub>

<br>

---

##### Contract

```php
public static function uploadedFile(string $value, string $message): void
```

##### Usage

```php
Assert::uploadedFile($value, $message)
```

<sub><sup>PHP Docs will appear here for describing methods functionality and their signature</sup></sub>

<br>

---

##### Contract

```php
public static function notUploadedFile(string $value, string $message): void
```

##### Usage

```php
Assert::notUploadedFile($value, $message)
```

<sub><sup>PHP Docs will appear here for describing methods functionality and their signature</sup></sub>

<br>

---

##### Contract

```php
public static function executableFile(string $value, string $message): void
```

##### Usage

```php
Assert::executableFile($value, $message)
```

<sub><sup>PHP Docs will appear here for describing methods functionality and their signature</sup></sub>

<br>

---

##### Contract

```php
public static function notExecutableFile(string $value, string $message): void
```

##### Usage

```php
Assert::notExecutableFile($value, $message)
```

<sub><sup>PHP Docs will appear here for describing methods functionality and their signature</sup></sub>

<br>

---

##### Contract

```php
public static function writableFile(string $value, string $message): void
```

##### Usage

```php
Assert::writableFile($value, $message)
```

<sub><sup>PHP Docs will appear here for describing methods functionality and their signature</sup></sub>

<br>

---

##### Contract

```php
public static function notWritableFile(string $value, string $message): void
```

##### Usage

```php
Assert::notWritableFile($value, $message)
```

<sub><sup>PHP Docs will appear here for describing methods functionality and their signature</sup></sub>

<br>

---

##### Contract

```php
public static function readableFile(string $value, string $message): void
```

##### Usage

```php
Assert::readableFile($value, $message)
```

<sub><sup>PHP Docs will appear here for describing methods functionality and their signature</sup></sub>

<br>

---

##### Contract

```php
public static function notReadableFile(string $value, string $message): void
```

##### Usage

```php
Assert::notReadableFile($value, $message)
```

<sub><sup>PHP Docs will appear here for describing methods functionality and their signature</sup></sub>

<br>

---

##### Contract

```php
public static function exists(string $value, string $message): void
```

##### Usage

```php
Assert::exists($value, $message)
```

<sub><sup>PHP Docs will appear here for describing methods functionality and their signature</sup></sub>

<br>

---

##### Contract

```php
public static function notExists(string $value, string $message): void
```

##### Usage

```php
Assert::notExists($value, $message)
```

<sub><sup>PHP Docs will appear here for describing methods functionality and their signature</sup></sub>

<br>

---

##### Contract

```php
public static function length(string $value, int $length, string $message): void
```

##### Usage

```php
Assert::length($value, $length, $message)
```

<sub><sup>PHP Docs will appear here for describing methods functionality and their signature</sup></sub>

<br>

---

##### Contract

```php
public static function count(Countable|array $value, int $count, string $message): void
```

##### Usage

```php
Assert::count($value, $count, $message)
```

<sub><sup>PHP Docs will appear here for describing methods functionality and their signature</sup></sub>

<br>

---

##### Contract

```php
public static function equals(mixed $value, mixed $expected, string $message): void
```

##### Usage

```php
Assert::equals($value, $expected, $message)
```

<sub><sup>PHP Docs will appear here for describing methods functionality and their signature</sup></sub>

<br>

---

##### Contract

```php
public static function notEquals(mixed $value, mixed $expected, string $message): void
```

##### Usage

```php
Assert::notEquals($value, $expected, $message)
```

<sub><sup>PHP Docs will appear here for describing methods functionality and their signature</sup></sub>

<br>

---

##### Contract

```php
public static function same(mixed $value, mixed $expected, string $message): void
```

##### Usage

```php
Assert::same($value, $expected, $message)
```

<sub><sup>PHP Docs will appear here for describing methods functionality and their signature</sup></sub>

<br>

---

##### Contract

```php
public static function notSame(mixed $value, mixed $expected, string $message): void
```

##### Usage

```php
Assert::notSame($value, $expected, $message)
```

<sub><sup>PHP Docs will appear here for describing methods functionality and their signature</sup></sub>

<br>

---

##### Contract

```php
public static function empty(mixed $value, string $message): void
```

##### Usage

```php
Assert::empty($value, $message)
```

<sub><sup>PHP Docs will appear here for describing methods functionality and their signature</sup></sub>

<br>

---

##### Contract

```php
public static function notEmpty(mixed $value, string $message): void
```

##### Usage

```php
Assert::notEmpty($value, $message)
```

<sub><sup>PHP Docs will appear here for describing methods functionality and their signature</sup></sub>

<br>

---

##### Contract

```php
public static function null(mixed $value, string $message): void
```

##### Usage

```php
Assert::null($value, $message)
```

<sub><sup>PHP Docs will appear here for describing methods functionality and their signature</sup></sub>

<br>

---

##### Contract

```php
public static function notNull(mixed $value, string $message): void
```

##### Usage

```php
Assert::notNull($value, $message)
```

<sub><sup>PHP Docs will appear here for describing methods functionality and their signature</sup></sub>

<br>

---

##### Contract

```php
public static function numeric(mixed $value, string $message): void
```

##### Usage

```php
Assert::numeric($value, $message)
```

<sub><sup>PHP Docs will appear here for describing methods functionality and their signature</sup></sub>

<br>

---

##### Contract

```php
public static function notNumeric(mixed $value, string $message): void
```

##### Usage

```php
Assert::notNumeric($value, $message)
```

<sub><sup>PHP Docs will appear here for describing methods functionality and their signature</sup></sub>

<br>

---

##### Contract

```php
public static function finite(float $value, string $message): void
```

##### Usage

```php
Assert::finite($value, $message)
```

<sub><sup>PHP Docs will appear here for describing methods functionality and their signature</sup></sub>

<br>

---

##### Contract

```php
public static function infinite(float $value, string $message): void
```

##### Usage

```php
Assert::infinite($value, $message)
```

<sub><sup>PHP Docs will appear here for describing methods functionality and their signature</sup></sub>

<br>

---

##### Contract

```php
public static function float(mixed $value, string $message): void
```

##### Usage

```php
Assert::float($value, $message)
```

<sub><sup>PHP Docs will appear here for describing methods functionality and their signature</sup></sub>

<br>

---

##### Contract

```php
public static function notFloat(mixed $value, string $message): void
```

##### Usage

```php
Assert::notFloat($value, $message)
```

<sub><sup>PHP Docs will appear here for describing methods functionality and their signature</sup></sub>

<br>

---

##### Contract

```php
public static function int(mixed $value, string $message): void
```

##### Usage

```php
Assert::int($value, $message)
```

<sub><sup>PHP Docs will appear here for describing methods functionality and their signature</sup></sub>

<br>

---

##### Contract

```php
public static function notInt(mixed $value, string $message): void
```

##### Usage

```php
Assert::notInt($value, $message)
```

<sub><sup>PHP Docs will appear here for describing methods functionality and their signature</sup></sub>

<br>

---

##### Contract

```php
public static function greater(int $value, int $expected, string $message): void
```

##### Usage

```php
Assert::greater($value, $expected, $message)
```

<sub><sup>PHP Docs will appear here for describing methods functionality and their signature</sup></sub>

<br>

---

##### Contract

```php
public static function greaterOrEquals(int $value, int $expected, string $message): void
```

##### Usage

```php
Assert::greaterOrEquals($value, $expected, $message)
```

<sub><sup>PHP Docs will appear here for describing methods functionality and their signature</sup></sub>

<br>

---

##### Contract

```php
public static function lower(int $value, int $expected, string $message): void
```

##### Usage

```php
Assert::lower($value, $expected, $message)
```

<sub><sup>PHP Docs will appear here for describing methods functionality and their signature</sup></sub>

<br>

---

##### Contract

```php
public static function lowerOrEquals(int $value, int $expected, string $message): void
```

##### Usage

```php
Assert::lowerOrEquals($value, $expected, $message)
```

<sub><sup>PHP Docs will appear here for describing methods functionality and their signature</sup></sub>

<br>

---

##### Contract

```php
public static function object(mixed $value, string $message): void
```

##### Usage

```php
Assert::object($value, $message)
```

<sub><sup>PHP Docs will appear here for describing methods functionality and their signature</sup></sub>

<br>

---

##### Contract

```php
public static function notObject(mixed $value, string $message): void
```

##### Usage

```php
Assert::notObject($value, $message)
```

<sub><sup>PHP Docs will appear here for describing methods functionality and their signature</sup></sub>

<br>

---

##### Contract

```php
public static function instanceOf(mixed $value, string $class, string $message): void
```

##### Usage

```php
Assert::instanceOf($value, $class, $message)
```

<sub><sup>PHP Docs will appear here for describing methods functionality and their signature</sup></sub>

<br>

---

##### Contract

```php
public static function notInstanceOf(mixed $value, string $class, string $message): void
```

##### Usage

```php
Assert::notInstanceOf($value, $class, $message)
```

<sub><sup>PHP Docs will appear here for describing methods functionality and their signature</sup></sub>

<br>

---

##### Contract

```php
public static function resource(mixed $value, string $message): void
```

##### Usage

```php
Assert::resource($value, $message)
```

<sub><sup>PHP Docs will appear here for describing methods functionality and their signature</sup></sub>

<br>

---

##### Contract

```php
public static function notResource(mixed $value, string $message): void
```

##### Usage

```php
Assert::notResource($value, $message)
```

<sub><sup>PHP Docs will appear here for describing methods functionality and their signature</sup></sub>

<br>

---

##### Contract

```php
public static function scalar(mixed $value, string $message): void
```

##### Usage

```php
Assert::scalar($value, $message)
```

<sub><sup>PHP Docs will appear here for describing methods functionality and their signature</sup></sub>

<br>

---

##### Contract

```php
public static function notScalar(mixed $value, string $message): void
```

##### Usage

```php
Assert::notScalar($value, $message)
```

<sub><sup>PHP Docs will appear here for describing methods functionality and their signature</sup></sub>

<br>

---

##### Contract

```php
public static function string(mixed $value, string $message): void
```

##### Usage

```php
Assert::string($value, $message)
```

<sub><sup>PHP Docs will appear here for describing methods functionality and their signature</sup></sub>

<br>

---

##### Contract

```php
public static function notString(mixed $value, string $message): void
```

##### Usage

```php
Assert::notString($value, $message)
```

<sub><sup>PHP Docs will appear here for describing methods functionality and their signature</sup></sub>

<br>

---

##### Contract

```php
public static function array(mixed $value, string $message): void
```

##### Usage

```php
Assert::array($value, $message)
```

<sub><sup>PHP Docs will appear here for describing methods functionality and their signature</sup></sub>

<br>

---

##### Contract

```php
public static function notArray(mixed $value, string $message): void
```

##### Usage

```php
Assert::notArray($value, $message)
```

<sub><sup>PHP Docs will appear here for describing methods functionality and their signature</sup></sub>

<br>

---

##### Contract

```php
public static function countable(mixed $value, string $message): void
```

##### Usage

```php
Assert::countable($value, $message)
```

<sub><sup>PHP Docs will appear here for describing methods functionality and their signature</sup></sub>

<br>

---

##### Contract

```php
public static function notCountable(mixed $value, string $message): void
```

##### Usage

```php
Assert::notCountable($value, $message)
```

<sub><sup>PHP Docs will appear here for describing methods functionality and their signature</sup></sub>

<br>

---

##### Contract

```php
public static function iterable(mixed $value, string $message): void
```

##### Usage

```php
Assert::iterable($value, $message)
```

<sub><sup>PHP Docs will appear here for describing methods functionality and their signature</sup></sub>

<br>

---

##### Contract

```php
public static function notIterable(mixed $value, string $message): void
```

##### Usage

```php
Assert::notIterable($value, $message)
```

<sub><sup>PHP Docs will appear here for describing methods functionality and their signature</sup></sub>

<br>

## 📦 Sakoo\Framework\Core\Assert\Exception

### 🟥 InvalidArgumentException

### 🟥 LazyAssertionException

---

##### Contract

```php
public static function init(array $exceptions): self
```

##### Usage

```php
LazyAssertionException::init($exceptions)
```

<sub><sup>
	 * @phpstan-param array<string,array<int,InvalidArgumentException>> $exceptions
	 </sup></sub>

<br>

