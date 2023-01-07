## Enablement

When deployed, the extension will be automatically enabled for any source file which includes an import starting with **org.mockito**.

## JUnit support

Since mockito is commonly used together with [JUnit](https://junit.org/junit5/), the extension anticipates this and will automatically add the `@RunWith(MockitoJUnitRunner.class)` annotation which is commonly added to a JUnit test class.  
It is not able to verify whether this annotation is really needed, but even if not it shouldn't hurt and can be easily removed.

## Mocks, Spies and Captors

The extension should translate process most of the language elements related to mocks, spies and captors.  
This includes adding, modifying and removing elements as needed.  
Some missing types can also beinferred automatically.
Examples:  

| Scala | Java | Comment |
| ----- | ---- | ------- |
| `import org.mockito.MockitoSugar.mock` | `import org.mockito.Mockito.mock` ||
| `class MyTest extends MockitoSugar` | `public class MyTest` ||
| `val foo = mock[Foo]` | `@Mock`<br>`Foo foo;` | class member only |
| `val foo = mock[Foo]` | `var foo = mock(Foo.class);` ||
| `def createFooSpy() = spy[Foo]` | `Foo createFooSpy() { return spy(Foo.class); }` ||
| `val fooCaptor = ArgCaptor[Foo]` | `@Captor`<br>`ArgumentCaptor<Foo> foo;` | class member only |
| `val fooCaptor = ArgCaptor[Foo]` | `var fooCaptor = ArgumentCaptor.forClass(Foo.class);` | |
