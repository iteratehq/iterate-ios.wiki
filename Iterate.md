# Iterate

The Iterate class is the primary class of the SDK, the main entry point is the shared singleton property

``` swift
public final class Iterate
```

## Properties

### `shared`

The shared singleton instance is the primary entrypoint into the Iterate iOS SDK.
Unless you have uncommon needs you should use this singleton to call methods
on the Iterate class.

``` swift
let shared
```

### `PreviewParameter`

Query parameter used to set the preview mode

``` swift
let PreviewParameter
```

### `DefaultAPIHost`

Default API host

``` swift
let DefaultAPIHost
```

## Methods

### `sendEvent(name:complete:)`

Send event to determine if a survey should be shown

``` swift
public func sendEvent(name: String, complete: ((Survey?, Error?) -> Void)? = nil)
```

#### Parameters

  - name: - name: Event name
  - complete: - complete: optional callback with the results of the request

### `configure(apiKey:apiHost:)`

Configure sets the necessary configuration properties. This should be called before any other methods.

``` swift
public func configure(apiKey: String, apiHost: String? = Iterate.DefaultAPIHost)
```

#### Parameters

  - apiKey: - apiKey: Your Iterate API Key, you can find this on your settings page

### `preview(url:)`

Preview processes the custom scheme url that was used to open the app and sets
the preview mode to the surveyId passed in

``` swift
public func preview(url: URL)
```

#### Parameters

  - url: - url: The URL that opened the application

### `preview(surveyId:)`

Preview a specific survey using it's id

``` swift
public func preview(surveyId: String)
```

#### Parameters

  - surveyId: - surveyId: The id of the survey to preview

### `identify(userProperties:)`

``` swift
public func identify(userProperties: UserProperties?)
```

### `identify(responseProperties:)`

``` swift
public func identify(responseProperties: ResponseProperties?)
```
