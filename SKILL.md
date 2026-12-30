---
name: laravel-coding-style
description: Apply project conventions when writing, refactoring, or reviewing Laravel PHP, Eloquent, migrations, APIs, Blade, localization, and frontend assets.
---

# Laravel Coding Style

- Omit comments that restate self-explanatory code. Use comments for non-obvious reasons or constraints. PHPDoc declaring variable types, such as @var, is exempt.
- Format every variable type annotation as a multiline PHPDoc block, regardless of type, variable name, or location. Put the opening delimiter, the annotation, and the closing delimiter on separate lines.

## General Code Style

- Outside HTML markup, write conditional branches and loop bodies as multiline blocks, even when the body contains only one statement. Put the body on its own indented line.
- Access object properties directly in PHP and JavaScript. Avoid local variables or constants that only shorten a property access. This applies to nested properties and closures. Capture `$event` and read `$event->user->client_id` and `$event->user->id` directly inside the closure when it needs their current values.
- Leave one blank line between a variable or constant declaration (or a group of consecutive declarations) and the next executable statement.
- Use explicit terminating semicolons on JavaScript statements and CSS declarations that take them.

## PHP Style

- When a PHP file references more than one distinct Spatie State class, use the fully qualified class name with a leading backslash at every reference to those classes. Do not import them with `use`, including aliased imports.
- Prefer `protected` over `private` for class constants, properties, and methods.
- Follow applicable PHP-FIG PSR standards, including PSR-12. End every interface name with Interface.
- Write empty function and method bodies, including empty constructors, across three lines. Put the opening brace on the line after the signature, an indented `//` on the next line, and the closing brace on its own line.
- Prefer positional arguments when no earlier parameter is skipped. For example, pass `false` instead of `skip: false`. Use named arguments to skip optional parameters.
- Prefer single-quoted strings. Use double quotes when required for interpolation or escape sequences.
- Use full, descriptive variable names without abbreviations. Use `$index` when a variable represents an index. Name variables holding objects after their class in camelCase, adding a descriptive qualifier when needed.
- Never use goto.
- Prefer readable expressions that show how a value is calculated from its constituent factors or units. When a fixed value with the same meaning is reused, define one descriptively named constant and reference it at every use. Translation keys and route names follow their own rule below.
- For decimal numeric literals whose absolute value exceeds 1000, group integer digits in threes from the right with underscores. Fractional underscores are permitted only when there are at least five fractional digits.
- Limit nested function and method calls to two levels. When splitting nested calls, save each intermediate result in a descriptively named variable.
- Omit return type declarations on closures and arrow functions assigned to variables or passed as arguments. Use fn only for a single-line expression. Use a function closure for a multiline body with an explicit return and capture required outer variables with use (...).
- Prefer first-class callables over forwarding arrow functions and equivalent array callables. Use `$this->method(...)` over `[$this, 'method']`, and `ClassName::method(...)` over `[ClassName::class, 'method']`. Use a closure when it needs to adapt arguments or the result.
- Use at most one nullsafe operator per access chain. Use intermediate variables to split longer chains. Keep access chains of up to three properties on one line. Longer property chains may span lines.
- Save the result of a method call before accessing a property on it with -> or ?->. Name the variable after the returned value or object, then use that variable for property access.
- Keep fluent chains focused on one operation. When the next operation has a different purpose, assign the current chain's result to a descriptive variable before starting the next operation.
- When a method chain contains more than two calls, including any initial static or instance method call, format it with one method call per line. Start each subsequent call on its own indented line.
- Use type predicates such as is_null(), is_bool(), and is_string(). Avoid strict null comparisons and comparisons of gettype() with a type-name string.
- Put a stable mapping on an enum when it describes an intrinsic attribute of its cases, has a defined result for every case, and is reused across call sites. Expose it through a descriptively named method and call that method wherever the mapping is needed. Keep one-off decisions, context-dependent values, and application workflows where they are used.

## Eloquent and Migrations

### Keep Eloquent models focused on persistence

Before adding a model method, ask whether it describes data or performs an application operation. Keep application operations outside the model.

#### Allowed in models

- Define relationships and local or global query scopes without executing queries.
- Configure the model and implement framework-required methods.
- Define attribute accessors, mutators, casts, and pure calculations based on already available attributes.

#### Forbidden in models

- Do not execute queries in model methods or accessors. This includes terminal calls such as `first()`, `get()`, `exists()`, `count()`, `find()`, and `pluck()` on query builders or relationships.
- Do not trigger lazy loading or traverse relationships to implement application logic.
- Do not read application configuration to determine business behavior, resolve services, or call external APIs or SDKs.
- Do not implement business decisions or coordinate application workflows in models. Do not move that logic into accessors, traits, or model observers to bypass these rules.

#### Where logic belongs

- Use relationships and scopes to describe queries. Use actions or services to retrieve data and make business decisions. For example, an action or service should read the Telegram API key, identify the manager account, and fetch its active block.
- Use policies for authorization decisions and controllers to coordinate HTTP requests and responses.

### Eloquent conventions and migrations

- Never declare return types on Eloquent model relationship methods.
- Place custom cast classes under app/Casts in App\Casts.
- Inside query builder callbacks, do not chain calls on `$builder`. Write each call as a separate statement on its own line, repeating `$builder->` each time. This applies even to two calls such as `where()` and `orWhere()`.
- Always group conditions joined by SQL `OR` inside a single `where()` closure. Put the first condition and all related `orWhere*` calls inside that closure. Keep unrelated filters outside the group.
- Build each Eloquent or query builder operation in its own chain. When storing results, use a distinct, descriptive variable for each. Share a base query only when independent chains would make the code excessively complex. Repeated filters alone do not justify sharing a base query.
- Start queries directly on the model. Use query() or newQuery() only when the immediately following method name matches a method or attribute on the model.
- Type-hint callback parameters with the type the receiving API supplies and choose descriptive parameter names that reflect those types. For regular closures and arrow functions that receive an Eloquent query builder, use the imported `Illuminate\Database\Eloquent\Builder` type and the parameter name `$builder` across all applicable query methods.
- Use the existing `role()` scope whenever filtering a model by role and the model provides that scope. Pass the applicable role value to the scope. Do not reproduce the scope by querying the roles relationship.
- Link models through associate() on the owning relationship. Save the owning model to persist the association.
- Use fill(), new Model([...]), or update() for attribute writes. Avoid direct property assignment. Use forceFill() only to persist security-sensitive data that must stay out of $fillable. Never use makeVisible().
- Keep foreign keys out of $fillable, $casts, $hidden, and similar attribute configuration. Get the column name from the relationship with getForeignKeyName().
- Use Eloquent when a model exists. Use DB only for operations Eloquent cannot perform.
- In migrations, declare id first if present, then type discriminator columns. Group related fields and put date and timestamp columns last. Order lifecycle timestamps by when the application first populates them.
- Prefer foreignIdFor() or the supported key-type helper, such as foreignUuid() or foreignUlid(), with constrained(). Use foreign()->references()->on() only when the helper cannot express the constraint.
- Define a transaction in the class executing the complete operation when several database changes must succeed as a unit. Apply afterCommit() to dependent queued notifications or jobs.
- Eager-load output relationships when fetching data. Use whenLoaded() to include optional relationships in API Resources only if already loaded.

## HTTP and Controllers

- Never declare return types on controller methods.
- Declare API routes only in routes/api.php. Put API controllers under App\Http\Controllers\Api.
- Declare a dedicated route with an explicit path for every distinct page. Do not use any route parameter to select which page to render, even when the allowed values are constrained. Parameterize a route when the values are inputs to the same page, including through model or enum binding. Related pages may share a route group and controller.
- Declare a separate route for each operation and map each route to its own controller method. Name the method for the page or operation it handles. Do not send multiple routes to a shared controller method that chooses the page or operation from route defaults, route parameters, route names, or other request metadata. Route defaults and parameters may supply inputs to the dedicated action. Reuse shared implementation logic behind the dedicated actions.
- A controller that declares `__invoke` must declare no other methods. If the controller needs another action, convert `__invoke` into a named action and update all routes that reference the controller as invokable to reference the named action explicitly.
- Do not define private or protected constants, properties, or methods for internal controller use through $this-> or static::.
- Return API data through Laravel API Resources. Use a resource for one item and a resource collection for lists or paginated results. Define response fields in the resource. Name it after the model or the contents it represents.
- Prefer a dedicated Form Request for validation. Reuse an existing one when it represents the same input contract. Prefer explicit request accessors such as input() or validated() over dynamic properties.
- Start each HTTP request with its own `Http::` chain and assign the result directly to a distinct, descriptive variable ending in `Response`, such as `$purchaseResponse` or `$purchaseLookupResponse`. Keep request configuration and the sending method in the same chain. Never reuse a `PendingRequest` across requests or overwrite an earlier response, even for a fallback request with identical settings.
- When both the base URL and path are known, pass the full URL directly to the Laravel HTTP client request method. Do not call `baseUrl()`.
- Where retrying is safe, configure up to five total HTTP attempts with 100 ms between attempts. Retry network or connection failures only.
- Prefer `throw()` on the pending request only when HTTP errors need no special handling. When an error response can trigger an alternative action, omit the initial `throw()` and disable throwing on `retry()` if used. Pass `false` as the fourth argument when supplying the first three, or use `throw: false` when skipping an earlier optional parameter. Inspect the response directly and handle the expected error first. After that branch, call `$purchaseResponse->throw()` on the original response for any unhandled errors. Do not catch `RequestException` just to retrieve its response.
- Prefer the Laravel HTTP client response accessor that returns the needed value or representation, such as `json()` for decoded JSON values or `collect()` for collections. For individual JSON values, prefer `$response->json('key')` over `$response->json()['key']`. When the accessor supports dot notation, pass the full path for a nested value directly, at any depth.

## Localization and Named Routes

- Put all user-facing text in translation resources. Reference translation keys from code and templates.
- Within each translation file, group related keys under a descriptive name that identifies their shared feature, task, or purpose. Apply this rule to shared layout components such as headers and footers, grouping their related keys by purpose within each component. Keep text for the same purpose in that group even when it appears in different UI elements or is produced by different code paths. Use a group or subgroup only when it represents a meaningful set of related texts. Keep standalone text as a direct key in its existing scope. Repeated UI elements that reuse one translation, including elements generated in a loop, do not create a translation group by themselves. Add nesting only for meaningful relationships between texts, and name each leaf for the role of its text. Follow the translation file's naming convention and use kebab-case for new group and subgroup names where no convention exists.
- When methods supply localized UI text, give each method a distinct translation key in the relevant translation group, even when the displayed text is identical. Derive the key suffix from the method name and follow the group's naming convention. Apply this across localized methods, including page methods in Filament.
- Pass full translation keys and route names as literals at each call site, even when repeated. Do not extract keys, names, or prefixes to variables or constants or build them by concatenation, interpolation, or template literals. Apply this across PHP, Blade, JavaScript, and TypeScript.
- Give each displayed backed enum or Spatie state family a kebab-case file under lang/{locale}/enums/ or lang/{locale}/states/ for each supported locale. In each enum translation file, use the enum case expression itself as the PHP array key, in the form `EnumClass::CaseName->value`. Do not duplicate the backing value as a literal key. In state translation files, use the state class's static name property directly as the PHP array key, in the form `StateClass::$name`.
- For these enum and state lookups, append the enum case's backed value or the state's name directly to the literal translation group prefix, including its trailing dot. Keep that prefix inline in the translation call.
- For enums shown in Filament, prefer implementing HasLabel on the enum and returning the localized label from getLabel() using its existing translation file.

## Views and Assets

- When building a Filament page, use built-in Filament components unless a suitable custom component already exists in the project.
- Format Blade `@props` and `@aware` directives across multiple lines when they declare three or more entries, or when they declare two entries and at least one has a default value. Put `@props([` or `@aware([` on its own line, each entry on a separate indented line with a trailing comma, and `])` on its own line.
- When a Blade PHP block only defines one variable, prefer an inline directive such as `@php($total = $price * $quantity)` over a `@php` ... `@endphp` block.
- When a tag without a separate closing tag has three or more attributes, put the tag name on the first line and each attribute on its own indented line. Put `/>` on a separate line aligned with the opening tag. For a tag without a separate closing tag that has fewer than three attributes, keep the entire tag on one line and end that line with `/>`.
- For an element with opening and closing tags and no child elements, keep the opening tag, its content, and the closing tag on one line. If it contains child elements, put the parent opening and closing tags on separate lines and start each child element on its own indented line. Apply these rules recursively.
- Keep `<` on the same line as the tag name. For a multiline opening tag of an element with a separate closing tag, put `>` at the end of the last attribute line.
- In markup class attributes, keep related Tailwind utilities together. List the unprefixed base utility first, followed by its variant-prefixed utilities in a consistent order. List responsive variants from the smallest breakpoint to the largest. Apply the same grouping to stacked variants.
- Keep page views under resources/views/pages/ with pages.* view names. Keep component views in the relevant components directory with a distinct view-name prefix. Place custom Blade directive classes in app/BladeDirectives under App\BladeDirectives.
- Prefix custom component CSS classes with components_ and page classes with pages_. Build the class name by joining every segment from the components or pages directory through the filename stem with underscores. Preserve hyphens within each segment. Keep pages_ and components_ out of filenames.
- Align CSS, JavaScript, views, and locale paths by feature name and nesting. Align related controller names and route paths when they exist. Use kebab-case paths and PascalCase controller class names. For both components and pages, derive each path from the same feature segments under its corresponding root or route prefix. Derive controller class names from the corresponding feature name.
- Place the framework segment before the feature segments in framework-owned CSS, JavaScript, view, and translation paths. For translations, put it immediately after the locale. For Filament panel files, put the panel segment immediately after the Filament segment in both paths and namespaces.
- Configure @ for resources/js and ~ for resources/css. In Vite configuration, resolve local alias targets with `path.resolve(__dirname, ...)`, passing the path relative to the config directory. For the JavaScript root, use `path.resolve(__dirname, './resources/js')`. Pick distinct descriptive aliases for other asset roots as needed. Use aliases for local JS and CSS imports. Keep package imports addressed by package name.
- Put each CSS @apply directive on its own line. A base utility may share its directive with variant utilities that override the same CSS property. Put different properties on separate lines.
- Apply font utilities directly to the element that needs them. Order utilities in markup and CSS by margin, padding, border, display, flex and grid layout, background and related visual utilities, font, text, then the remaining utilities.

## Container and Utilities

- When only one method in a class uses a service, prefer resolving it with `app(Service::class)` inside that method, even if the method uses it repeatedly. Prefer constructor injection when multiple methods in the class use the service.
- Prefer resolving dependencies before calling a function or method. Inline container resolution is allowed for constructor arguments.
- Outside that exception, store each app(...) result with a service argument in a named variable and put a PHPDoc block with @var, resolved type, and variable name immediately above the assignment.
- Create a dedicated deferred provider when a service needs container bindings. Implement DeferrableProvider, bind in register(), and list exact service identifiers in provides().
- Check Laravel utilities such as Number and Str and the project's existing macros and mixins before implementing an operation. Create a mixin on the appropriate Laravel utility for general-purpose operations when no existing implementation fits.
- Place custom Faker providers in app/FakerProviders under App\FakerProviders.

## Events and Listeners

- Limit event properties to the primary subject and data specific to what happened in that event. Do not add properties solely for the convenience of a listener. For example, `UserCreated` must contain only `$user`. `PasswordUpdated` may also contain `$rawPassword` and `$oldPassword` because both are specific to the password change.
- Avoid `DB::afterCommit()` inside listeners whenever possible. When a listener needs committed data, implement `ShouldHandleEventsAfterCommit` for synchronous listeners or `ShouldQueueAfterCommit` for queued listeners. Queue a listener only when it has an independent reason to run asynchronously.
- Prefer an event and listener to an observer for model lifecycle operations. Map lifecycle events to event classes using the model's $dispatchesEvents and implement the operation in the listener.
- Put each listener in a subdirectory named exactly after its event class under app/Listeners and match its namespace.
- Send every notification from a listener through a dedicated Laravel Notification class that defines its content and channels.
- Apply afterCommit() to the dispatched item or its dispatch when the dispatched work depends on committed data.

## Notifications

- When passing a Laravel Notification instance to any method, assign the instance to a descriptive camelCase variable named after its class before the call. Pass that variable to the method.

