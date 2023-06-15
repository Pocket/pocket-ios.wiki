## Code Style
We try to maintain a set style to ensure code readability across the Pocket code base.

You can read about or style guide [[here|Pocket Swift Style Guide]]

As mentioned in the above article, we use [[SwiftLint|https://github.com/realm/SwiftLint]] to help enforce our style guides. Do note that we are moving to a shared rule set with the Firefox iOS team, so we can't just make whatever changes we want without consulting Firefox to align.
Swiftlint issues are always build errors and should not be committed as the CI will fail.

You can run `swiftlint autocorrect` in Terminal if you are feeling lucky.

## Logging & Analytics
We can broadly differentiate Logging and Analytics based on how we intend to use the reports that they can generate.
* Logging is used to provide the developer with actionable information or context to support actionable information.
* Analytics are used to provide business data around how our users are interacting with the app, to highlight pain-points, adoption of features and justify spending time improving different areas of the app.

[[Logging in Pocket]] covers what, why and how we log issues.
