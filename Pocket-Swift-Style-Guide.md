Swift code should generally follow the conventions listed at https://github.com/raywenderlich/swift-style-guide.

Generally, we rely on `SwiftLint` to capture and ensure we follow certain Swift style and conventions. There are some rules that do not exist under the `SwiftLint` [Rule Directory](https://realm.github.io/SwiftLint/rule-directory.html) and we would to follow them for our codebase. 

## Internal By Default
If the access level is internal by default, then there is no need to explicitly mark it as such. In cases where this applies, please remove the `internal` keyword.
