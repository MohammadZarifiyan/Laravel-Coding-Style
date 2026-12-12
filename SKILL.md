---
name: laravel-coding-style
description: Apply project conventions when writing, refactoring, or reviewing Laravel PHP, Eloquent, migrations, APIs, Blade, localization, and frontend assets.
---

# Laravel Coding Style

- Omit comments that restate self-explanatory code. Use comments for non-obvious reasons or constraints. PHPDoc declaring variable types, such as @var, is exempt.
- Format every variable type annotation as a multiline PHPDoc block, regardless of type, variable name, or location. Put the opening delimiter, the annotation, and the closing delimiter on separate lines.

## PHP Style

- Follow applicable PHP-FIG PSR standards, including PSR-12. End every interface name with Interface.
- Prefer single-quoted strings. Use double quotes when required for interpolation or escape sequences.
- Use full, descriptive variable names without abbreviations, including $index for an index. Name variables holding objects after their class in camelCase, adding a descriptive qualifier when needed.
- Never use goto.
- Prefer readable calculated expressions such as 60 * 60 * 24. When a fixed value with the same meaning is reused, define one descriptively named constant and reference it at every use. Translation keys and route names follow their own rule below.
- For decimal numeric literals whose absolute value exceeds 1000, group integer digits in threes from the right with underscores. Fractional underscores are permitted only when there are at least five fractional digits.
- Limit nested function and method calls to two levels. When splitting nested calls, save each intermediate result in a descriptively named variable.
- Omit return type declarations on closures and arrow functions assigned to variables or passed as arguments. Use fn only for a single-line expression. Use a function closure for a multiline body with an explicit return and capture required outer variables with use (...).
- Prefer first-class callables over forwarding arrow functions and equivalent array callables. Use `$this->method(...)` over `[$this, 'method']`, and `ClassName::method(...)` over `[ClassName::class, 'method']`. Use a closure when it needs to adapt arguments or the result.
- Use at most one nullsafe operator per access chain. Use intermediate variables to split longer chains. Keep access chains of up to three properties on one line. Longer property chains may span lines.
- Save the result of a method call before accessing a property on it with -> or ?->. For example, assign Post::find($postId) to $post before reading $post?->title.
- Keep fluent chains focused on one operation. Name distinct intermediate results before continuing, such as assigning Http::get(...) to $response before collecting and mapping its items.
- Use type predicates such as is_null(), is_bool(), and is_string(). Avoid strict null comparisons and comparisons of gettype() with a type-name string.

## Eloquent and Migrations

- Keep application operations out of models. Place custom cast classes under app/Casts in App\Casts.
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

- Declare API routes only in routes/api.php. Put API controllers under App\Http\Controllers\Api.
- Declare a dedicated route with an explicit path for every distinct page. Do not use any route parameter to select which page to render, even when the allowed values are constrained. Parameterize a route when the values are inputs to the same page, including through model or enum binding. Related pages may share a route group and controller.
- A controller that declares `__invoke` must declare no other methods. If the controller needs another action, convert `__invoke` into a named action and update all routes that reference the controller as invokable to reference the named action explicitly.
- Do not define private or protected constants, properties, or methods for internal controller use through $this-> or static::.
- Return API data through Laravel API Resources. Use a resource for one item and a resource collection for lists or paginated results. Define response fields in the resource. Name it after the model or the contents it represents.
- Prefer a dedicated Form Request for validation. Reuse an existing one when it represents the same input contract. Prefer explicit request accessors such as input() or validated() over dynamic properties.
- Where retrying is safe, configure up to five total HTTP attempts with 100 ms between attempts. Retry network or connection failures only.
- Prefer configuring HTTP exceptions on the pending request, such as Http::throw()->get(...). Use $response->throw() when the decision requires the response.
- Prefer the Laravel HTTP client response accessor that returns the needed value or representation, such as `json()` for decoded JSON values or `collect()` for collections. When the accessor supports dot notation, pass the full path for a nested value directly, at any depth. For example, use `$response->json('data.result')` or `$response->collect('data.result')`.

## Localization and Named Routes

- Put all user-facing text in translation resources. Reference translation keys from code and templates.
- When methods supply localized UI text, give each method a distinct translation key in the relevant translation group, even when the displayed text is identical. Derive the key suffix from the method name and follow the group's naming convention. Apply this across localized methods, including page methods in Filament.
- Pass full translation keys and route names as literals at each call site, even when repeated. Do not extract keys, names, or prefixes to variables or constants or build them by concatenation, interpolation, or template literals. Apply this across PHP, Blade, JavaScript, and TypeScript.
- Give each displayed backed enum or Spatie state family a kebab-case file under lang/{locale}/enums/ or lang/{locale}/states/ for each supported locale. Define all labels with actual enum values or state names as keys, such as ProductType::Digital->value or Active::$name.
- For these Enum and State lookups, append the actual value directly to the literal group prefix, such as `trans('enums/product-type.' . ProductType::Digital->value)`. Keep the group prefix inline.
- For enums shown in Filament, prefer implementing HasLabel on the enum and returning the localized label from getLabel() using its existing translation file.

## Views and Assets

- Keep page views under resources/views/pages/ with pages.* view names. Keep component views in the relevant components directory with a distinct view-name prefix. Place custom Blade directive classes in app/BladeDirectives under App\BladeDirectives.
- Prefix custom component CSS classes with components_ and page classes with pages_. Build the class name by joining every segment from the components or pages directory through the filename stem with underscores. Preserve internal hyphens, as in components_personal-card_icon for components/personal-card/icon. Keep pages_ and components_ out of filenames.
- Align CSS, JavaScript, views, and locale paths by feature name and nesting. Align related controller names and route paths when they exist. Use kebab-case paths and PascalCase controller class names. For personal-card, use components/personal-card under the corresponding asset and translation roots, PersonalCardController, and /api/personal-card. Apply the same convention to pages.
- Prefix framework-owned CSS, JS, views, and translations with the framework name, after the locale for translations, as in lang/en/livewire/pages/. For Filament panel files, put the panel name immediately after filament in paths and namespaces, as in resources/views/filament/admin/pages/ and App\Filament\Admin\Pages.
- Configure @ for resources/js and ~ for resources/css. Pick distinct descriptive aliases for other asset roots as needed. Use aliases for local JS and CSS imports. Keep package imports addressed by package name.
- Put each CSS @apply directive on its own line. A base utility and variant overrides of the same property may share a line, as in `@apply gap-2 md:gap-3;`. Put different properties on separate lines.
- Apply font utilities directly to the element that needs them. Order utilities in markup and CSS by margin, padding, border, display, flex and grid layout, background and related visual utilities, font, text, then the remaining utilities.

## Container and Utilities

- Prefer resolving dependencies before calling a function or method. Inline container resolution is allowed for constructor arguments.
- Outside that exception, store each app(...) result with a service argument in a named variable and put a PHPDoc block with @var, resolved type, and variable name immediately above the assignment.
- Create a dedicated deferred provider when a service needs container bindings. Implement DeferrableProvider, bind in register(), and list exact service identifiers in provides().
- Check Laravel utilities such as Number and Str and the project's existing macros and mixins before implementing an operation. Create a mixin on the appropriate Laravel utility for general-purpose operations when no existing implementation fits.
- Place custom Faker providers in app/FakerProviders under App\FakerProviders.

## Events and Listeners

- Prefer an event and listener to an observer for model lifecycle operations. Map lifecycle events to event classes using the model's $dispatchesEvents and implement the operation in the listener.
- Put each listener in a subdirectory named exactly after its event class under app/Listeners and match its namespace.
- Send every notification from a listener through a dedicated Laravel Notification class that defines its content and channels.
- Apply afterCommit() to the dispatched item or its dispatch when it needs the committed data, such as $notification->afterCommit(). Queue or defer the entire listener only when it has an independent reason.

## Notifications

- When passing a Laravel Notification instance to any method, assign the instance to a descriptive camelCase variable named after its class before the call. Pass that variable to the method.

