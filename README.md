# Spring Boot Setter Injection

A simple Spring Boot application demonstrating setter injection using `@Component` and `@Autowired` annotations.

## Overview

This project shows how to implement Dependency Injection (DI) in Spring Boot using setter-based injection, which provides flexibility for optional dependencies and allows for dependency reconfiguration during the object's lifecycle.

## Key Concepts

### Inversion of Control (IoC)

Inversion of Control is a design principle where the control of object creation and dependency management is transferred from the application code to a framework or container. Instead of objects creating their own dependencies, the IoC container creates and injects dependencies where needed. This leads to:

- **Loose coupling**: Components don't create their own dependencies
- **Better testability**: Dependencies can be easily mocked
- **Improved maintainability**: Configuration is centralized
- **Easier configuration changes**: Dependencies can be swapped without modifying component code

Spring Framework implements IoC through its ApplicationContext, which acts as the IoC container.

### Dependency Injection (DI)

Dependency Injection is the mechanism through which IoC is achieved. It's a pattern where dependencies are "injected" into objects rather than objects creating them directly.

### Setter Injection

Setter injection is a DI method where dependencies are provided through setter methods. This approach allows for:

- **Optional dependencies**: Dependencies that might not be required immediately
- **Reconfigurability**: Dependencies can be changed after object creation
- **Flexibility**: Suitable for dependencies that might need to be swapped at runtime

### Annotations Explained

#### @Component

- Marks a class as a Spring bean
- Spring automatically detects and registers these classes during component scanning
- Can be used at the class level
- Specialized stereotypes available: `@Service`, `@Repository`, `@Controller`

#### @Autowired

- Informs Spring to inject the dependency automatically
- When used on setter methods, Spring injects the required dependencies through the setter
- Can be combined with `@Qualifier` for resolving multiple beans of the same type

### How Setter Injection Works

1. Spring creates the bean instance using the default constructor
2. After construction, Spring calls the annotated setter methods
3. Dependencies are injected through these setter calls
4. The bean is ready for use with all dependencies set

### Benefits of Setter Injection

- **Flexibility**: Dependencies can be changed or reconfigured after object creation
- **Optional dependencies**: Perfect for dependencies that might not always be required
- **Circular dependency resolution**: Can help resolve certain circular dependency scenarios
- **Readable configuration**: Clear indication of what dependencies are being set

### When to Use Setter Injection

- For optional dependencies that have reasonable defaults
- When dependencies might need to be changed during the object's lifecycle
- In scenarios where circular dependencies exist (though redesign is often better)
- For configuration properties that might change at runtime

### Comparison with Constructor Injection

| Aspect | Constructor Injection | Setter Injection |
|--------|---------------------|------------------|
| **Mandatory Dependencies** | ✅ Recommended | ⚠️ Possible but not ideal |
| **Optional Dependencies** | ⚠️ Requires null checks | ✅ Recommended |
| **Immutability** | ✅ Supported | ❌ Not supported |
| **Flexibility** | ❌ Fixed after creation | ✅ Reconfigurable |
| **Testability** | ✅ Excellent | ✅ Good |
| **Circular Dependencies** | ❌ Problematic | ✅ Can help resolve |

### Best Practices

- Use setter injection for optional dependencies
- Provide reasonable defaults for optional dependencies
- Use constructor injection for mandatory dependencies
- Consider using Java configuration for complex dependency scenarios
- Avoid overusing setter injection when constructor injection is sufficient
- Document which dependencies are optional vs required