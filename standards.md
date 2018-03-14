# eRequester Coding Standards

[Paraphrased from the published Microsoft Standards](https://docs.microsoft.com/en-us/dotnet/standard/design-guidelines/index)

## Capitalization Rules for Identifiers

To differentiate words in an identifier, capitalize the first letter of each word in the identifier. Do not use underscores to differentiate words, or for that matter, anywhere in identifiers. There are two appropriate ways to capitalize identifiers, depending on the use of the identifier:
- PascalCasing
- camelCasing

The PascalCasing convention, used for all identifiers except parameter names, capitalizes the first character of each word (including acronyms over two letters in length), as shown in the following examples:

`PropertyDescriptor`  
`HtmlTag`

A special case is made for two-letter acronyms in which both letters are capitalized, as shown in the following identifier:

`IOStream`

The camelCasing convention, used only for parameter names, capitalizes the first character of each word except the first word, as shown in the following examples. As the example also shows, two-letter acronyms that begin a camel-cased identifier are both lowercase.

`propertyDescriptor`  
`ioStream`  
`htmlTag`  

__✓ DO__ use PascalCasing for all public member, type, and namespace names consisting of multiple words.

__✓ DO__ use camelCasing for parameter names.

The following table describes the capitalization rules for different types of identifiers.

| Identifier | Casing | Example |
|---|---|---|
|Namespace|Pascal|`namespace System.Security { ... }`|
|Type|Pascal|`public class StreamReader { ... }`|
|Interface|Pascal|`public interface IEnumerable { ... }`|
|Method|Pascal|`public class Object {` </br> `public virtual string ToString();` </br> ` }`|
|Property|Pascal|`public class String { ` </br> `public int Length { get; } `</br>`}`|
|Event|Pascal|`public class Process {` </br> `public event EventHandler Exited;` </br> `}`|
|Field|Pascal|`public class MessageQueue {` </br> `public static readonly TimeSpan` </br> `InfiniteTimeout;` </br>`}`</br>`public struct UInt32 {` </br> `public const Min = 0;` </br> `}`|
|Enum value|Pascal|`public enum FileMode {` </br> `Append,` </br> `...`</br>`}`
|Parameter|Camel|`public class Convert {` </br>`public static int ToInt32(string value);` </br> `}`

## Capitalizing Compound Words and Common Terms

Most compound terms are treated as single words for purposes of capitalization.

__X DO NOT__ capitalize each word in so-called closed-form compound words.

|Pascal|Camel|Not|
|---|---|---|
|`BitFlag`|`bitFlag`|`Bitflag`|
|`Callback`|`callback`|`CallBack`|
|`Canceled`|`canceled`|`Cancelled`|
|`DoNot`|`doNot`|`Don't`|
|`Email`|`email`|`EMail`|
|`Endpoint`|`endpoint`|`EndPoint`|

## Naming Conventions

__✓ DO__ choose easily readable identifier names.

> For example, a property named `HorizontalAlignment` is more English-readable than `AlignmentHorizontal`.

__✓ DO__ favor readability over brevity

> The property name `CanScrollHorizontally` is better than `ScrollableX` (an obscure reference to the X-axis).

__X DO NOT__ use underscores, hyphens, or any other nonalphanumeric characters.

__X DO NOT__ use Hungarian notation.

__X AVOID__ using identifiers that conflict with keywords of widely used programming languages.

## Using Abbreviations and Acronyms
__X DO NOT__ use abbreviations or contractions as part of identifier names.
> For example, use `GetRequisition` rather than `GetReq`.

__X DO NOT__ use any acronyms that are not widely accepted, and even if they are, only when necessary.

## Avoiding Language-Specific Names

__✓ DO__ use semantically interesting names rather than language-specific keywords for type names.
> For example, `GetLength` is a better name than `GetInt`.

__✓ DO__ use a generic CLR type name, rather than a language-specific name, in the rare cases when an identifier has no semantic meaning beyond its type.

## Names of Classes, Structs, and Interfaces

The naming guidelines that follow apply to general type naming.

__✓ DO__ name classes and structs with nouns or noun phrases, using PascalCasing.

> This distinguishes type names from methods, which are named with verb phrases.

__✓ DO__ name interfaces with adjective phrases, or occasionally with nouns or noun phrases.

> Nouns and noun phrases should be used rarely and they might indicate that the type should be an abstract class, and not an interface.

__X DO NOT__ give class names a prefix (e.g., "C").

__✓ CONSIDER__ ending the name of derived classes with the name of the base class.
> This is very readable and explains the relationship clearly. Some examples of this in code are: `ArgumentOutOfRangeException`, which is a kind of `Exception`, and `SerializableAttribute`, which is a kind of `Attribute`. However, it is important to use reasonable judgment in applying this guideline; for example, the `Button` class is a kind of `Control` event, although `Control` doesn’t appear in its name.

__✓ DO__ prefix interface names with the letter I, to indicate that the type is an interface.

> For example, `IComponent` (descriptive noun), `ICustomAttributeProvider` (noun phrase), and `IPersistable` (adjective) are appropriate interface names. As with other type names, avoid abbreviations.

__✓ DO__ ensure that the names differ only by the "I" prefix on the interface name when you are defining a class–interface pair where the class is a standard implementation of the interface.

## Names of Common Types

__✓ DO__ follow the guidelines described in the following table when naming types derived from or implementing certain .NET Framework types.

|Base Type|Derived/Implementing Type Guideline|
|---|---|
|`System.Attribute`|__✓ DO__ add the suffix "Attribute" to names of custom attribute classes.|
|`System.Delegate`| __✓ DO__ add the suffix "EventHandler" to names of delegates that are used in events.</br>__✓ DO__ add the suffix "Callback" to names of delegates other than those used as event handlers. </br>__X DO NOT__ add the suffix "Delegate" to a delegate.|
|`System.EventArgs`|__✓ DO__ add the suffix "EventArgs."|
|`System.Enum`|X DO NOT derive from this class; use the keyword supported by your language instead; for example, in C#, use the enum keyword.</br>
__X DO NOT__ add the suffix "Enum" or "Flag."|
|`System.Exception`|__✓ DO__ add the suffix "Exception."|
|`IDictionary`</br>`IDictionary<TKey,TValue>`|__✓ DO__ add the suffix "Dictionary." Note that `IDictionary` is a specific type of collection, but this guideline takes precedence over the more general collections guideline that follows.|
|`IEnumerable` </br>`ICollection`</br>`IList`</br>`IEnumerable<T>`</br>`ICollection<T>`</br>`IList<T>`</br>|__✓ DO__ add the suffix "Collection."|
|`System.IO.Stream`|__✓ DO__ add the suffix "Stream."|
|`CodeAccessPermission`</br>`IPermission`|__✓ DO__ add the suffix "Permission."|

## Naming Enumerations

Names of enumeration types (also called enums) in general should follow the standard type-naming rules (PascalCasing, etc.). However, there are additional guidelines that apply specifically to enums.

__✓ DO__ use a singular type name for an enumeration unless its values are bit fields.

__✓ DO__ use a plural type name for an enumeration with bit fields as values, also called flags enum.

__X DO NOT__ use an "Enum" suffix in enum type names.

__X DO NOT__ use "Flag" or "Flags" suffixes in enum type names.

__X DO NOT__ use a prefix on enumeration value names (e.g., "ad" for ADO enums, "rtf" for rich text enums, etc.).

## Names of Methods

Because methods are the means of taking action, the design guidelines require that method names be verbs or verb phrases. Following this guideline also serves to distinguish method names from property and type names, which are noun or adjective phrases.

__✓ DO__ give methods names that are verbs or verb phrases.

```
public class String {  
    public int CompareTo(...);  
    public string[] Split(...);  
    public string Trim();  
} 
```

## Names of Properties

Unlike other members, properties should be given noun phrase or adjective names. That is because a property refers to data, and the name of the property reflects that. PascalCasing is always used for property names.

__✓ DO__ name properties using a noun, noun phrase, or adjective.

__X DO NOT__ have properties that match the name of "Get" methods as in the following example:

`public string TextWriter { get {...} set {...} }`

`public string GetTextWriter(int value) { ... }`

This pattern typically indicates that the property should really be a method.

__✓ DO__ name collection properties with a plural phrase describing the items in the collection instead of using a singular phrase followed by "List" or "Collection."

__✓ DO__ name Boolean properties with an affirmative phrase (`CanSeek` instead of `CantSeek`). Optionally, you can also prefix Boolean properties with "Is," "Can," or "Has," but only where it adds value.

__✓ CONSIDER__ giving a property the same name as its type.

For example, the following property correctly gets and sets an enum value named `Color`, so the property is named `Color`:

```
public enum Color {...}  
public class Control {  
    public Color Color { get {...} set {...} }  
} 
```

## Names of Events

Events always refer to some action, either one that is happening or one that has occurred. Therefore, as with methods, events are named with verbs, and verb tense is used to indicate the time when the event is raised.

__✓ DO__ name events with a verb or a verb phrase.

Examples include `Clicked`,`Painting`, `DroppedDown`, and so on.

__✓ DO__ give events names with a concept of before and after, using the present and past tenses.

For example, a close event that is raised before a window is closed would be called `Closing`, and one that is raised after the window is closed would be called `Closed`.

__X DO NOT__ use "Before" or "After" prefixes or postfixes to indicate pre- and post-events. Use present and past tenses as just described.

__✓ DO__ name event handlers (delegates used as types of events) with the "EventHandler" suffix, as shown in the following example:

`public delegate void ClickedEventHandler(object sender, ClickedEventArgs e);`

__✓ DO__ use two parameters named `sender` and `e` in event handlers.

> The sender parameter represents the object that raised the event. The sender parameter is typically of type `object`, even if it is possible to employ a more specific type.

__✓ DO__ name event argument classes with the "EventArgs" suffix.

## Names of Fields
The field-naming guidelines apply to static public and protected fields. Internal and private fields are not covered by guidelines, and public or protected instance fields are not allowed by the member design guidelines.

__✓ DO__ use PascalCasing in field names.

__✓ DO__ name fields using a noun, noun phrase, or adjective.

__X DO NOT__ use a prefix for field names.

> For example, do not use "g_" or "s_" to indicate static fields.

## Naming Parameters

Beyond the obvious reason of readability, it is important to follow the guidelines for parameter names because parameters are displayed in documentation and in the designer when visual design tools provide Intellisense and class browsing functionality.

__✓ DO__ use camelCasing in parameter names.

__✓ DO__ use descriptive parameter names.

__✓ CONSIDER__ using names based on a parameter’s meaning rather than the parameter’s type.

#### Naming Operator Overload Parameters

__✓ DO__ use `left` and `right` for binary operator overload parameter names if there is no meaning to the parameters.

__✓ DO__ use `value` for unary operator overload parameter names if there is no meaning to the parameters.

__✓ CONSIDER__ meaningful names for operator overload parameters if doing so adds significant value.

__X DO NOT__ use abbreviations or numeric indices for operator overload parameter names.

## Naming Resources

Because localizable resources can be referenced via certain objects as if they were properties, the naming guidelines for resources are similar to property guidelines.

__✓ DO__ use PascalCasing in resource keys.

__✓ DO__ provide descriptive rather than short identifiers.

__X DO NOT__ use language-specific keywords of the main CLR languages.

__✓ DO__ use only alphanumeric characters and underscores in naming resources.

__✓ DO__ use the following naming convention for exception message resources.

The resource identifier should be the exception type name plus a short identifier of the exception:
`ArgumentExceptionIllegalCharacters`  
`ArgumentExceptionInvalidName`  
`ArgumentExceptionFileNameIsMalformed`  




