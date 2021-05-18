## Introduction
## Reference
### `attr(string $name): mixed`
WIP

### `bufferedBody(): Promise<string>``
WIP

### `bufferedForm(): Promise`
WIP

### `contentType(string $contentType): Context`
WIP

### `cookie(string $name): ?RequestCookie`
WIP

### `cookies(): array`
WIP

### `getHttpServerRequest(): Request`
WIP

### `getHttpServerResponse(): Response`
WIP

### `halt(int $status = Status::OK, InputStream|string|null $stringOrStream = null, array $headers = []): void`
WIP

### `hasAttr(string $name): bool`
WIP

### `header(string $name, mixed $value): Context`
WIP

### `host(): string`
WIP

### `html(InputStream|string $stringOrStream): Context`
WIP

### `json(mixed $data): Context`
WIP

### `method(): string`
WIP

### `port(): ?int`
WIP

### `queryArray(): array`
WIP

### `queryString(): string`
WIP

### `redirect(string $uri, int $status = Status::FOUND): Context`
WIP

### `removeCookie(string $name): Context`
WIP

### `removeHeader(string $name): Context`
WIP

### `requestBody(): RequestBody`
WIP

### `requestHeader(string $name): ?string`
WIP

### `response(InputStream|string $stringOrStream): Context`
WIP

### `responseBody(): InputStream|string`
WIP

### `responseCookie(string $name, string $value = '', CookieAttributes $attributes = null): Context`
WIP

### `session(): Session`
WIP

### `status(int $status, ?string $reason = null): Context`
WIP

### `streamedForm(): Iterator`
WIP

### `userAgent(): ?string`
WIP

### `validatedBody(): Promise<ValidationContext>`
Note: in the future the signature will look like:
```php
validatedBody(string $validatorName): Promise<WrappedValue>`
```

WIP

### `validatedForm(): Promise<ValidationContext>`
Note: in the future the signature will look like:
```php
validatedForm(): Promise<WrappedForm>`
```

WIP

### `wildcards(): array`
WIP
