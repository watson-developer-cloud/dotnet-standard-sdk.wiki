# [2.15.0](https://github.com/watson-developer-cloud/dotnet-standard-sdk/compare/v2.14.0...v2.15.0) (2019-02-02)


### Bug Fixes

* Manually bumpped version ([e9d1952](https://github.com/watson-developer-cloud/dotnet-standard-sdk/commit/e9d1952))


### Features

* **build:** Testing semantic release and bumpversion ([69a198e](https://github.com/watson-developer-cloud/dotnet-standard-sdk/commit/69a198e))





# [2.14.0](https://github.com/watson-developer-cloud/dotnet-standard-sdk/compare/v2.13.0...v2.14.0) (2019-02-01)


### Features

* **All Services:** Added feature to automatically authenticate using ibm-credentials.env file ([e8f473e](https://github.com/watson-developer-cloud/dotnet-standard-sdk/commit/e8f473e))





# [2.13.0](https://github.com/watson-developer-cloud/dotnet-standard-sdk/compare/v2.12.0...v2.13.0) (2019-01-17)


### Bug Fixes

* **Assistant V1:** Moved disabled property from CreateDialogNode to DialogNode ([b7bb582](https://github.com/watson-developer-cloud/dotnet-standard-sdk/commit/b7bb582))
* **discovery v1:** Apply manual changes ([084a30c](https://github.com/watson-developer-cloud/dotnet-standard-sdk/commit/084a30c))
* **discovery v1:** Fixed misspelling in search status enum ([e1c2c02](https://github.com/watson-developer-cloud/dotnet-standard-sdk/commit/e1c2c02))
* **Speech to Text:** Fixed sending language model in Recognize ([449ff33](https://github.com/watson-developer-cloud/dotnet-standard-sdk/commit/449ff33))


### Features

* **Errors:** Logging better error response on error ([3899862](https://github.com/watson-developer-cloud/dotnet-standard-sdk/commit/3899862))
* Regenerated SDK based on the latest API definitions ([adb54c2](https://github.com/watson-developer-cloud/dotnet-standard-sdk/commit/adb54c2))
* **Assistant V1:** Added missing `disabled` field to `CreateDialogNode` ([830daab](https://github.com/watson-developer-cloud/dotnet-standard-sdk/commit/830daab))
* **Assistant V2:** Added missing `UserDefined` field to `MessageOutput` ([41f8292](https://github.com/watson-developer-cloud/dotnet-standard-sdk/commit/41f8292))





# [2.12.0](https://github.com/watson-developer-cloud/dotnet-standard-sdk/compare/v2.11.0...v2.12.0) (2018-12-07)


### Features

* Regenerate using latest api defs including Compare and Comply support and Discovery and Natural Language Understanding features ([11694c6](https://github.com/watson-developer-cloud/dotnet-standard-sdk/commit/11694c6))
* **Compare and Comply:** Generated Compare and Comply service and write integration tests ([60bea7e](https://github.com/watson-developer-cloud/dotnet-standard-sdk/commit/60bea7e))
* **Language Translator V2:** Removed Language Translator V2 ([6266b4f](https://github.com/watson-developer-cloud/dotnet-standard-sdk/commit/6266b4f))
* **Speech to Text:** Refactor customizationId to languageCustomizationId, move customizationId to the end of the params ([57483bd](https://github.com/watson-developer-cloud/dotnet-standard-sdk/commit/57483bd))





# [2.11.0](https://github.com/watson-developer-cloud/dotnet-standard-sdk/compare/v2.10.0...v2.11.0) (2018-11-01)


### Features

* **ErrorFilter:** `x-global-transaction-id` and `X-DP-Watson-Tran-ID` are now included in the error message ([5fe2aa1](https://github.com/watson-developer-cloud/dotnet-standard-sdk/commit/5fe2aa1))
* Regenerated the sdk based on the latest api definitions ([ef029ce](https://github.com/watson-developer-cloud/dotnet-standard-sdk/commit/ef029ce))

# [2.10.0](https://github.com/watson-developer-cloud/dotnet-standard-sdk/compare/v2.9.0...v2.10.0) (2018-10-10)


### Features

* Regenerate SDK including new Discovery features ([f6d55f5](https://github.com/watson-developer-cloud/dotnet-standard-sdk/commit/f6d55f5))

# [2.9.0](https://github.com/watson-developer-cloud/dotnet-standard-sdk/compare/v2.8.0...v2.9.0) (2018-09-22)


### Features

* **Assistant V2:** Added support for Assistant V2 ([19741e0](https://github.com/watson-developer-cloud/dotnet-standard-sdk/commit/19741e0))
* **SSL:** Allow self signed certificates ([8b79c44](https://github.com/watson-developer-cloud/dotnet-standard-sdk/commit/8b79c44))


# [2.8.0](https://github.com/watson-developer-cloud/dotnet-standard-sdk/compare/v2.7.0...v2.8.0) (2018-09-13)


### Features

* Regenerated SDK ([b5e5bcb](https://github.com/watson-developer-cloud/dotnet-standard-sdk/commit/b5e5bcb))
* **credentials:** If the password begins with 'icp-' authenticate using basicauth instead of doing token exchange ([0386527](https://github.com/watson-developer-cloud/dotnet-standard-sdk/commit/0386527))
* **ICP:** Authenticate using basicauth if using TokenOptions with an icp-apikey ([2700590](https://github.com/watson-developer-cloud/dotnet-standard-sdk/commit/2700590))
* **sessions:** Removed sessions operations ([1864798](https://github.com/watson-developer-cloud/dotnet-standard-sdk/commit/1864798))

# [2.7.0](https://github.com/watson-developer-cloud/dotnet-standard-sdk/compare/v2.6.0...v2.7.0) (2018-08-15)


### Features

* **semantic-release:** Install semantic release and bumpversion in appveyor ([5ea2d64](https://github.com/watson-developer-cloud/dotnet-standard-sdk/commit/5ea2d64))
* Regenerate SDK ([07234ee](https://github.com/watson-developer-cloud/dotnet-standard-sdk/commit/07234ee))

## Version 2.6.0
_2018-08-07_
* New: Support for `disambiguation` and `mentions` in Assistant.

## Version 2.5.0
_2018-07-12_
* New: Added support for Credentials endpoints in Discovery.

## Version 2.4.2
_2018-06-28_
* Fixed: Removed SetCredential(apikey) from base service and added to Visual Recognition handwritten extension ([#255](https://github.com/watson-developer-cloud/dotnet-standard-sdk/pull/255)).
* Fixed: Updated README authentication instructions for clarity ([#254](https://github.com/watson-developer-cloud/dotnet-standard-sdk/pull/254)).
* New: Added Language Translator V2 deprecation notice ([#253](https://github.com/watson-developer-cloud/dotnet-standard-sdk/pull/253)).

## Version 2.4.1
_2018-06-20_
* Regenerated SDK based on the latest API definition.
* Added IAM authentication support for Natural Language Classifier.

## Version 2.4.0
_2018-06-12_
* Regenerated SDK based on the latest API definition.
* New: Support for Language Translator v3.
* Fixed: Added a null header check in ErrorFilter.cs.

## Version 2.3.0
_2018-05-29_
* Regenerated SDK based on the latest API definition. All services except for Natural Language Classifier support IAM authentication.
* Service endpoint is set to the `gateway-a` endpoint if the user authenticates using apikey rather than TokenOptions.
* Where a file is required we now use `FileStream` rather than `Stream` to preserve the filename.
* New: Add `SetEndpoint()` method to the service base class. This sets a flag so we can keep track if the user manually changed the service endpoint and if so will not automatically change the endpoint.
* Fixed: Disambiguate `IamUrl` and `ServiceUrl`. The `IamUrl` is now user configurable.

## Version 2.2.2
_2018-05-18_
* Regenerated SDK based on latest API definition.
* Fixed: Added in hand written sessions methods for Speech to Text ([#204](https://github.com/watson-developer-cloud/dotnet-standard-sdk/issues/204), [#205](https://github.com/watson-developer-cloud/dotnet-standard-sdk/pull/205)).
* Fixed: Revised type of `Timestamps` and `WordConfidence` in `SpeechRecognitionAlternative.cs` from `List<string>` to `string[][]` ([#198](https://github.com/watson-developer-cloud/dotnet-standard-sdk/issues/198), [#205](https://github.com/watson-developer-cloud/dotnet-standard-sdk/pull/205)).
* New: Revised tests to get credentials from our internal credential github repo([#4456](https://github.ibm.com/Watson/developer-experience/issues/4456), [#215](https://github.com/watson-developer-cloud/dotnet-standard-sdk/pull/215)).
* New: Support for IAM authentication ([#4288](https://zenhub.innovate.ibm.com/app/workspace/o/watson/developer-experience/issues/4288), [#210](https://github.com/watson-developer-cloud/dotnet-standard-sdk/pull/210)).

## Version 2.2.1
_2018-04-21_
* New: Support for custom request and response headers ([#4311](https://github.ibm.com/Watson/developer-experience/issues/4311), [#206](https://github.com/watson-developer-cloud/dotnet-standard-sdk/pull/206)).

## Version 2.2.0
_2018-04-09_
* New: Updated Visual Recognition with Core ML support ([4181](https://zenhub.innovate.ibm.com/app/workspace/o/watson/developer-experience/issues/4181), [201](https://github.com/watson-developer-cloud/dotnet-standard-sdk/pull/201)).
* New: Added Classify Collection to the Natural Language Classifier ([4224](https://zenhub.innovate.ibm.com/app/workspace/o/watson/developer-experience/issues/4224), [199](https://github.com/watson-developer-cloud/dotnet-standard-sdk/pull/199)).
* Fixed: Added Readme for Assistant, revised service readme files to add VersionDate when instantiating and revise service readme to use .csproj instead of project.json. ([194](https://github.com/watson-developer-cloud/dotnet-standard-sdk/issues/194), [195](https://github.com/watson-developer-cloud/dotnet-standard-sdk/pull/195)).

## Version 2.1.0
_2018-03-16_
* New: Generate Watson Assistant service.
* Fixed: Text to Speech Synthesize method sends `accept` via query parameter instead of header.

## Version 2.0.0
_2018-03-09_
* Breaking Change: Migrate to Visual Studio 2017.
* Breaking Change: Regenerate all services using latest code generator & templates.
* New: Generate Natural Language Classifier service.
* New: Revised integration tests.
* New: Added documentation about publishing a release.
* New: Generate Speech to Text service.
* New: Generate Text to Speech service.
* New: Generate Visual Recognition service.

## Version 1.3.1
_2018-01-09_
* Fix: Change `Context` in `MessageRequest` to `dynamic`.

## Version 1.3.0
_2018-01-07_
* New: Generate Language Translator service.
* Fix: Update Visual Recognition service to reflect API changes.
* New: Use credential service for testing credentials.

## Version 1.2.0
_2017-07-18_
* Fix: Update input and context in MessageRequest and MessageResponse for `Conversation` to be dynamic.
* Fix: Changes in error handling to check if return error is a string or json object.
* New: Conversation example showing messaging with conversation context.

## Version 1.1.0
_2017-06-30_
* Fix: Include support for Xamarin Android, Xamarin iOS and .NET Core App (4.6>).

## Version 1.0.0
_2017-06_19_
* Breaking Change: Refactor SDK to integrate generated services including adding service version to the package namespace.
* New: Generate services for `Personality Insights`, `Tone Analyzer`, `Conversation`, `Natural Language Understanding` and `Discovery` via Swagger Codegen.
* Integration and unit test for all generated services.

## Version 0.2.0
_2017-04-25_

* New: Abstracted `Visual Recognition` service.
* New: Completed `Speech to Text` abstraction.
* New: Completed `Conversation` abstraction.
* New: Integration and Unit tests.
* New: Example service calls.
* Fix: Enabled fail build on failed test in AppVeyor.
* Fix: Fixed all integration and unit tests.

## Version 0.1.0-alpha
_2017-02-12_

Initial alpha release of .NET Standard SDK. Service supported include:
* Conversation
* Speech to Text
* Text to Speech
* Language Translator
* Personality Insights
* Tone Analyzer