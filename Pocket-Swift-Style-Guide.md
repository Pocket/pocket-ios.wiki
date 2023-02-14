Swift code should generally follow the conventions listed at https://github.com/raywenderlich/swift-style-guide.

Generally, we rely on `SwiftLint` to capture and ensure we follow certain Swift style and conventions. There are some rules that do not exist under the `SwiftLint` [Rule Directory](https://realm.github.io/SwiftLint/rule-directory.html) and we would to follow them for our codebase. 

## Internal By Default
If the access level is internal by default, then there is no need to mark it explicitly. In cases where this applies, please remove the `internal` keyword.

![image](https://user-images.githubusercontent.com/6743397/202227213-3d67fe87-05b0-4380-9cce-4201caac4342.png)


## Naming

### Enum
When it comes to enum types, we like to use `UpperCamelCase`.
When it comes to enum cases, we like to use `lowerCamelCase`.

```
enum ReadableEvent {
    case archive
    case delete
    case contentUpdated
}
```

### Keys
We should prefix keys with the function / action they're related to. For example, the key below is utilized for search in general, so we use `Search`.

```
class SearchViewModel: ObservableObject {
    static let recentSearchesKey = "Search.recentSearches"
```